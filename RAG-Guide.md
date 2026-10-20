# RAG Guide

**Applies to:** SOLA v6.9.5+ (the per-message `rag_latency_ms` column shipped in v5.4.6, the per-call failover decorator in v5.5.0, and the v6.9.5 retrieval-performance, spend-cap and cost-visibility work described below).

Retrieval-Augmented Generation in SOLA is an opt-in feature that pulls the most relevant course-content chunks into the system prompt for each chat turn, instead of (or in addition to) the full current-page text. This page covers when to turn it on, when not to, what it costs, and how to monitor it.

For the architecture and migration-cost analysis, see `.drafts/sola-vector-db-evaluation.md`.

## Summary

- RAG is **on by default** (`settings.php` ships `rag_enabled` as 1). Earlier revisions of this page said the opposite, which mattered: a site that has never touched the setting is indexing content and incurring embedding spend, and from v6.9.5 that spend is visible in the RAG line of the cost panel. The lighter path it sits on top of (current-page injection plus course-structure summary) still handles roughly 80% of tutoring questions on its own, so turning RAG off is a legitimate choice rather than a downgrade.
- Turn RAG on when a course has more than ~500 pages of content OR when you expect students to ask cross-page questions ("where in the course did we cover X?").
- Leave RAG off when courses are small, when learners stay on one page at a time, or when you have not yet provisioned an embedding API key.
- Per-course chunk count under 1,000 is fine on the current MySQL storage with cosine computed in PHP. Between 1,000 and 3,000 chunks per course is the watch zone. Past 3,000 chunks per course, plan a pgvector or MySQL VECTOR migration before the next semester.
- Monitor with the `rag_latency_ms` column (v5.4.6+) and the chunk-count query at the end of this page.

### What changed in v6.9.5

- **Reranking is now gated on ambiguity.** It runs only when the top-1 / top-3 cosine margin is below `rerank_margin_threshold` (default 0.086), which skips about 30% of queries with no measurable recall loss. See [Rerank (two-stage retrieval)](#rerank-two-stage-retrieval).
- **The rerank candidate pool default dropped from 50 to 20.** Same recall, a third less cost than 30 and 2.5x less than 50.
- **Vectors are also stored packed (float32) in a new `embedding_bin` column**, which retrieval prefers. The upgrade is safe with no extra step; run the backfill CLI when convenient for the speed-up. See [Packed float32 vectors and the backfill CLI](#packed-float32-vectors-and-the-backfill-cli).
- **A stale in-process vector cache is fixed.** It mattered most in long-running CLI processes (reindex, benchmark harnesses, scheduled tasks). See [The in-process vector cache](#the-in-process-vector-cache).
- **The `rag` spend cap now actually enforces**, and RAG spend is finally visible in cost reporting. See [Spend caps and cost visibility](#spend-caps-and-cost-visibility).

## What RAG actually does in SOLA

A chat turn without RAG looks like:

1. Student types a message.
2. SOLA builds the system prompt with: identity, course structure summary, current-page text (capped by `current_page_content_maxchars`), recent chat history.
3. SOLA sends the prompt and the new user message to the LLM.

A chat turn with RAG looks like the above PLUS:

1. SOLA embeds the user's message using the configured embedding model (default `text-embedding-3-small`).
2. SOLA fetches all chunks belonging to the active course from `local_ai_course_assistant_chunks`, decodes the stored embeddings (packed float32 from `embedding_bin` where present, JSON from `embedding` otherwise), computes cosine similarity to the query embedding, sorts, and returns the top K (`rag_topk`, default 3 since v6.9.6; 5 before that).
3. The top K chunks get injected into the system prompt under a "Relevant Course Content (RAG)" section, ahead of the current-page text.
4. The system prompt is sent to the LLM as usual.

The wall-clock cost of step 2 is recorded per assistant message in the `rag_latency_ms` column (v5.4.6+). The dollar cost is the embedding-API call for the query (~$0.00001 per turn) plus a one-time indexing cost per course.

## Supplemental courses (v7.5.0)

Step 2 above says "all chunks belonging to the active course". That scope is the
reason a real question went unanswered: a learner in MBA603 asks how exams work,
the answer is in the Student Resource Center, and the Resource Center is a
different course. It was indexed, it was visible, and it was unreachable.

`supplemental_courses` (site-wide) and the per-course override name courses whose
chunks retrieval may also score. It is one `IN` clause, not a second query, and
nothing extra is embedded -- a supplemental course is an ordinary course that
`content_indexer` has already chunked, so pointing ninety courses at the same
orientation course costs nothing and stays in step automatically when that course
is reindexed.

Five things about it are deliberate:

- **A per-course value replaces the site list, it does not add to it.** Additive
  would make "this course must NOT see the orientation material" inexpressible,
  and opting one course out is the likelier need. Enter the full set.
- **Hidden courses are dropped, and a course you list is shared on purpose.**
  `visible = 1` means "listed in the catalogue", not "this learner may read it",
  and a supplemental course needs no enrolment: naming it shares its visible
  content with the learners of the course it supplements. So **only list courses
  whose visible content suits the audience**, and the per-course field is gated on
  `moodle/site:config` so a course-level actor cannot point retrieval at a course
  they have not curated. (The course-level filter is still live rather than
  theoretical: Learn's obvious orientation candidate, "MBA Student Resource
  Center" id 506, is hidden today, so naming it would do nothing.)
- **Retrieval is filtered for the learner who asks (7.12.2).** Activities are
  indexed as the administrator who ran the reindex saw them, so the index holds
  hidden and restricted pages too. Before 7.12.2 a hidden page inside a listed
  course could be quoted back. Now each retrieved passage is checked against what
  THAT learner can see (`cm_info::uservisible`: hidden activities, hidden
  sections, dates, groups, grades and restrictions, with teachers keeping their
  drafts), passages of activities that no longer exist are dropped, and a learner
  who can't access the course they are chatting in gets only the site FAQ. The
  check runs before the reranker, so hidden text is never sent to the rerank
  vendor, on twice as many candidates as a turn needs, so a few hidden best
  matches don't leave it short (a course whose best matches are nearly all
  hidden can still give fewer than five passages). Hidden and restricted
  sections' titles and summaries are also left out of the course-level passage,
  and upgrade 2026101903 deleted the old course-level passages and queued one
  rebuild task per affected course.
- **SITEID is dropped.** The FAQ clause already reaches those chunks; listing it
  would score them twice.
- **Capped at five.** Every listed course is loaded and scored on every
  retrieval, so the cap bounds both memory and the dilution of the course's own
  material.
- **The list is part of the packed-index cache key.** Without that, changing the
  setting would keep serving an index built under the old scope until the
  generation counter happened to bump.

Ids are per site. Learn and Degrees are separate Moodle instances, so the same
orientation course has a different id on each -- 16 on Degrees ("Student Resource
Center", visible, 6 chunks), 506 on Learn (hidden). Check the id on the site you
are configuring; there is no global constant that could be right for both.

A citation into a supplemental course links to that course's activity, because
`sse.php` adds the retrieved cmids to its modules map. Only the cmids this turn
actually retrieved are added, not the whole module list: `uservisible` is not an
enrolment check (for page, url, book, folder and resource its `:view` capability
carries the `user` archetype and resolves true for any logged-in user), so
emitting the full map would publish another course's activity names and URLs to
learners who are not in it.


## When to enable RAG

| Signal | Reason |
|---|---|
| Course has more than ~500 pages of content | Beyond this size, current-page-only injection misses cross-page concepts the student is asking about. RAG fills that gap. |
| Students routinely ask cross-page questions | "Where did we cover X?" / "Show me the formula from chapter 4 while I'm on chapter 7." Without RAG, SOLA says "that's not in this page." |
| Course has long resources (PDFs, SCORM packages, embedded transcripts) | RAG indexing extracts and chunks these so SOLA can quote them. Without RAG those resources are invisible to chat. |
| You have an embedding API key configured | OpenAI `text-embedding-3-small` is the default; cheap (~$0.02 per million tokens) and high-quality. No embedding key means RAG can't run. |
| You can spare 30 to 90 minutes for the initial index build | One-time cost when you first enable RAG on a course. |

## When NOT to enable RAG

| Signal | Reason |
|---|---|
| Course is small (< 200 pages) | Current-page injection + the course-structure summary already covers everything. RAG adds latency without improving answers. |
| Learners use SOLA almost exclusively from one page at a time | The current-page text is the right primary source. RAG would add a retrieval call per turn for no quality gain. |
| No embedding API key provisioned | RAG can't function without one. Don't toggle it on hoping it will work. |
| Course content is in a state of constant flux | RAG indexes are stale until the auto-reindex cron picks up the change (daily by default). Heavy edits create temporary mismatches between what SOLA cites and what's on the page. Wait for the content to stabilize. |
| You are operating under a strict spend cap and have not yet measured the indexing cost | A 1,000-page course at default chunk size produces on the order of a few thousand chunks at ~530 tokens each; e.g. ~2,500 chunks ≈ 1.3M embedding tokens ≈ $0.026 one-time. Tiny but worth knowing before flipping on for 30 courses at once. |

## How to enable RAG (admin walkthrough)

1. **Site Admin → Plugins → Local plugins → AI Course Assistant → Content & RAG.**
2. **Enable RAG (rag_enabled):** check the box.
3. **Embedding provider, model, API key:** these default to OpenAI + `text-embedding-3-small` + the key in Providers and keys on the Models and keys page. Override only if you want a different embedding provider.
4. **Dimensions:** leave at 1536 (matches `text-embedding-3-small`). Change only if you switch to a model with a different embedding dimension and re-index everything.
5. **Top K Chunks (rag_topk):** default 5. Lower to 3 if you want shorter prompts and lower cost; raise to 8 if courses have many narrowly-scoped chunks and the top-5 keeps missing the right one.
6. **Chunk Size (rag_chunksize):** default 400 words (about 530 tokens), with a 50-word overlap; chunking is paragraph-aware. Lower (200 to 300) for tightly-scoped quizzy content; raise (500 to 800) for narrative content where you want each chunk to carry more context.
7. **Save changes.** SOLA does not auto-index on save; the first index runs on the next cron tick or you can trigger it manually.
8. **Trigger an initial index:** Site Admin → SOLA → RAG Index → click "Reindex all courses" (one-time, ~30 to 90 minutes depending on course count).
9. **Per-course toggle:** if you want RAG on only for specific courses, leave the site-wide toggle on and use the per-course override (config key `rag_enabled_course_<id>`, accessible via the per-course settings page).
10. **(Optional, later) Turn on advanced retrieval:** once RAG is indexed and working, consider `rerank_enabled` and `rag_return_scope=window` for a quality lift on conversational questions. Both are off by default; see [Advanced retrieval tuning](#advanced-retrieval-tuning-rerank-and-parent-document) for the benchmark, costs, and when it is worth it. Demo tip: ask the same multi-part question with `rag_return_scope=chunk` then `window` and compare how complete the answer reads.

## Cost characteristics

### One-time indexing

For each new or re-indexed course:

- Each chunk ≈ 530 tokens of input to the embedding API (400-word target plus a 50-word overlap).
- A content page of ~800 words / 400-word chunk size ≈ 2 chunks per page.
- A typical course of 500 pages → ~1,000 chunks → ~530k embedding tokens → ~$0.011 with OpenAI `text-embedding-3-small`.
- A heavy ESL course of 5,000 pages → ~10,000 chunks → ~5.3M tokens → ~$0.11.

### Per-chat-turn retrieval

- Embed the query: ~50 input tokens → ~$0.000001 per turn (negligible).
- Pull all course chunks from DB, decode the stored vectors, compute cosine in PHP, sort: 5 to 250 ms per turn depending on chunk count (see the latency table below). The decode half of that is roughly halved once vectors are backfilled into `embedding_bin`.
- Inject top K chunks into the system prompt: increases prompt size by roughly `rag_topk` × 530 tokens, about 2,600 to 3,000 extra tokens (~12,000 characters) at defaults. At gpt-4o-mini's $0.15/MTok input this is about +$0.0004 per chat turn.

### Drift sweep

A daily cron task (`task/auto_reindex_rag_drifted`) re-embeds only the chunks whose source page changed since the last sweep. Typical drift sweep handles 0-50 chunks per course per day, embedding cost negligible.

## Latency table (MySQL + PHP cosine, cold cache, JSON vectors)

| Per-course chunk count | Cold-query RAG latency added per chat turn |
|---|---|
| 200 | ~10ms |
| 500 | ~25ms |
| 1,000 | ~50ms |
| 3,000 | ~150ms |
| 5,000 | ~250ms |
| 10,000 | ~500ms |
| 30,000 | ~1.5s |

These are cold numbers, which is what a learner actually experiences: the vector cache lives inside one PHP process, and each chat turn is its own web request, so every turn pays the decode. The cache only avoids repeat work within a single request, or across a long-running CLI run. Backfilling `embedding_bin` is the lever that moves these numbers (see [Packed float32 vectors and the backfill CLI](#packed-float32-vectors-and-the-backfill-cli)).

### The in-process vector cache

`rag_retriever` caches decoded chunk vectors for the life of the PHP process. Before v6.9.5 nothing invalidated that cache, so retrieval could keep scoring against vectors for chunks that had since been reindexed or deleted. In a web request the exposure was one page load. It was materially worse in long-running processes: the reindex CLI, the benchmark harnesses and scheduled tasks hold a single PHP process across many operations, so a reindex mid-run left every subsequent retrieval scoring the pre-reindex index. Any benchmark that reindexed and then measured was silently measuring the old vectors.

v6.9.5 adds `rag_retriever::flush_cache()` and calls it from every indexer path that inserts or deletes chunks. Nothing to configure; the note matters if you are reading benchmark numbers produced before v6.9.5, which may have been measured against a stale index.

Relatedly, `hydrate_content()` now drops rows whose chunk vanished between the scoring query and the text-fetch query (a concurrent reindex) rather than returning them with empty text. An empty passage reaching the prompt is worse than one fewer passage.

## Advanced retrieval tuning: rerank and parent-document

Two optional refinements sit on top of the base cosine search. Both are **off by default**; enable them once RAG is working and you want better answer quality.

### Rerank (two-stage retrieval)

`rerank_enabled` adds a second stage: cosine returns the top `rerank_candidates` (default 20), then a cross-encoder (Voyage rerank-2.5) re-scores each (query, chunk) pair for a relevance-ordered top-k. It needs a rerank API key (`rerank_apikey`, or it reuses the Voyage embedding key). In the 2026-07-21 judge benchmark this was the single biggest quality gain (nDCG@10 0.906 to 0.935 on terse queries; also positive on conversational). Cost is usage-based (about $0.05 per million tokens reranked). If the key is missing or the call fails, retrieval falls back to plain cosine automatically, so turning it on is low-risk.

#### The ambiguity gate (`rerank_margin_threshold`, v6.9.5)

Reranking no longer runs on every query. It runs only when the cosine margin between the top-1 and the top-3 candidate is below `rerank_margin_threshold` (default 0.086), which is the case where the embedding stage is genuinely unsure which passage wins.

Measured over all 1,008 fixtures through the real retrieval path, the gate at its default:

- skips about 30% of queries with no measurable recall loss, and
- avoids the cases where reranking displaced an already-correct top result.

So the gate is both a cost saving and a small quality safeguard. Set `rerank_margin_threshold` to 0 to disable the gate and rerank every query, which is the pre-v6.9.5 behaviour. The gate needs a third candidate to compute a margin; when fewer than three candidates survive the relevance floor, the signal is unmeasurable rather than confident, so reranking runs.

#### Candidate pool size (`rerank_candidates`, default 20 as of v6.9.5)

The default was 50; it is now 20. Measured over the same 1,008 queries:

| `rerank_candidates` | Recall@3 | Cost relative to 20 |
|---|---|---|
| 20 (default) | 89.0% | 1x |
| 30 | 89.3% | ~1.5x |
| 50 | no measurable gain over 30 | 2.5x |

Rerank cost scales linearly with this value, so 20 buys the same recall as 30 for a third less spend, and 50 buys nothing. Below 10 recall starts to degrade, so do not trim further.

### Parent-document retrieval (`rag_return_scope`)

By default RAG injects the single matched ~400-word chunk (`chunk`). Parent-document retrieval keeps that precise selection but, as a final step, expands each hit back to its surrounding context using the chunk's page (`cmid`) and position (`chunkindex`):

- `window` (with `rag_window_size`, default 1): the matched chunk plus N neighbouring chunks on each side.
- `page`: the whole module page the match belongs to.

Expanded passages are deduplicated by page and capped at `rag_parent_max_chars` (default 6000), falling back window then single-chunk if a page is too large. The model then receives coherent, complete passages instead of fragments, which matters most when an answer spans a page.

When it helps: the benchmark found `window` neutral on terse keyword questions but the top-ranked arm on conversational, multi-part questions (nDCG@10 0.954 vs 0.928 baseline) - the kind real learners actually ask. `window` and `page` tie on ranking, so `window` is the lighter choice. Reproduce with `admin/cli/run_rag_fixture_benchmark.php --judge --questions=tests/golden/rag_fixtures_conversational_bus101_pol101.json`.

### Recommended defaults

Leave both **off** (`rag_return_scope=chunk`, `rerank_enabled=0`) unless you have measured a reason to change - which is why the plugin ships this way. window/page raise per-query token cost and rerank needs an extra API key; neither should surprise a fresh install. Turn them on deliberately for conversational-heavy courses once RAG is indexed and you have watched the token and latency impact. (Saylor runs rerank + window on its dev fleet, enabled via the signed policy bundle after measuring the lift.)

When you do turn rerank on, leave `rerank_candidates` and `rerank_margin_threshold` at their v6.9.5 defaults (20 and 0.086). Both were measured at the same recall as the wider pre-v6.9.5 settings, and they compound: a 20-wide pool costs 40% of a 50-wide one, and the ambiguity gate then skips about 30% of queries entirely. There is no reason to widen either before you have a measurement of your own.

## Packed float32 vectors and the backfill CLI

`json_decode` on the stored vectors was 40 to 46% of every cold `retrieve()` call, which on a large course is the single biggest cost in the retrieval path. v6.9.5 also stores each vector as packed little-endian float32 in a new `embedding_bin` column, and retrieval prefers it. Measured on dev, decoding 793 chunks took 262 ms from JSON versus 65 ms from packed binary, and the stored size fell from 22.3 MB to 4.6 MB. In practice that roughly halves the load phase of a cold retrieval.

There is no precision cost. Provider embeddings are already float32, so the round trip reproduces every element exactly. Verified on dev by backfilling all 10,897 chunks and re-decoding every one against its JSON original: 0 mismatches, and a max cosine-score delta of 0.0 over 500 real chunks. Ranking and recall are unaffected.

### Why the JSON column is still there

The JSON `embedding` column is retained and still written on every index. Two reasons:

1. **Rollback.** Because both forms are written, this release can be rolled back to the previous one without a reindex.
2. **Partial backfill.** Retrieval falls back to JSON per row, so a half-converted index works correctly: converted rows take the fast path, the rest behave exactly as before.

A later release will drop the JSON column once every deployment has converted.

### Running the backfill

Conversion is a separate, resumable CLI rather than an upgrade-time loop, deliberately: converting a large catalogue inside the upgrade step would block the site. It makes no embedding API calls, so it costs nothing; it is a pure re-encoding of vectors already stored.

```bash
# What is outstanding? Changes nothing.
php admin/cli/backfill_embedding_bin.php --dry-run

# Convert everything (resumable: re-run it after an interruption).
php admin/cli/backfill_embedding_bin.php

# One course at a time, larger batches.
php admin/cli/backfill_embedding_bin.php --courseid=11 --batch=500

# Re-decode every converted row and confirm it matches the JSON original.
php admin/cli/backfill_embedding_bin.php --verify
```

**Operational recommendation:** the upgrade is safe without running the backfill at all, so it does not belong on the upgrade critical path. Run it when convenient (out of hours if the catalogue is large) to collect the speed-up, then `--verify` once.

## Monitoring

### Per-message RAG latency (v5.4.6+)

Every assistant message records `rag_latency_ms`. Query weekly:

```sql
SELECT c.courseid,
       COUNT(*)                          AS samples,
       ROUND(AVG(m.rag_latency_ms), 0)  AS avg_ms,
       MAX(m.rag_latency_ms)             AS max_ms
  FROM mdl_local_ai_course_assistant_msgs m
  JOIN mdl_local_ai_course_assistant_convs c ON c.id = m.conversationid
 WHERE m.role = 'assistant'
   AND m.rag_latency_ms IS NOT NULL
   AND m.timecreated >= UNIX_TIMESTAMP() - 86400*7
 GROUP BY c.courseid
 ORDER BY avg_ms DESC
 LIMIT 20;
```

Thresholds:

- Under 100ms average: fine.
- 100 to 250ms average: watch (correlates with chunk count climbing).
- Over 250ms average OR any course showing max > 1,000ms: migrate that course's retrieval path or trim its corpus.

### Per-course chunk count

```sql
SELECT c.courseid,
       COUNT(*)                                              AS chunk_count,
       ROUND(SUM(LENGTH(c.embedding)) / 1024 / 1024, 2)     AS embedding_mb,
       ROUND(AVG(LENGTH(c.content)), 0)                     AS avg_content_chars
  FROM mdl_local_ai_course_assistant_chunks c
 GROUP BY c.courseid
 ORDER BY chunk_count DESC
 LIMIT 20;
```

Thresholds:

- Under 1,000 chunks per course: fine.
- 1,000 to 3,000: watch.
- Over 3,000: plan a pgvector or MySQL VECTOR migration before next semester. See `.drafts/sola-vector-db-evaluation.md`.

`embedding_mb` above measures the JSON column only. Add `SUM(LENGTH(c.embedding_bin))` if you also want the packed size, or a `COUNT(c.embedding_bin)` to see how far the backfill has got (the CLI's `--dry-run` reports the same thing more directly).

## Spend caps and cost visibility

### The `rag` spend cap now enforces (v6.9.5)

The `rag` capability cap was previously impossible to satisfy, so it never fired. It now stops both sides of RAG:

- **Retrieval.** Once the cap is exceeded, `retrieve()` returns before embedding the query, so there is no query-embedding call and no rerank call. Retrieval returns no context, which is the identical path taken when the index is empty or the embedding call fails: chat still answers, it just loses its citations.
- **Indexing.** The indexer refuses to start a run that is already over the cap (`rag_admin` shows the reason), and re-checks per chunk as the run proceeds, so a long reindex stops when it crosses the cap rather than only being refused up front.

One detail worth knowing, because it is what makes a cap-stopped run safe: **a run stopped by the cap does not prune stale chunks.** Pruning keys off "hashes not seen during this run", so pruning after a partial run would have read every chunk the run never reached as stale and deleted it, taking out the existing index. Cap-blocked runs therefore leave the index exactly as it was, same as runs that hit embedding errors.

All of this is inert unless an admin has actually configured a `rag` cap: an unset cap reads as 0, which the spend guard treats as unlimited.

### RAG spend is now visible in cost reporting (v6.9.5)

Embedding and rerank spend is written to the msgs table with `role='system'`. Every surface that summed spend previously filtered on `role='assistant'`, so RAG spend was excluded everywhere: the "RAG" line in the admin spend panel read $0.00 no matter how much indexing had run, and the `rag` cap could never be reached. Spend totals now share one predicate (`analytics::spend_rows_predicate()`), which matches assistant rows plus `embedding` and `rerank` interaction types.

Voyage AI rates are also in the rate card now, so RAG spend reports dollars instead of "unknown" against correct token counts.

**Read per-course cost figures with this in mind:** embedding and rerank rows are booked against `SITEID`, not the course whose content was indexed. RAG spend therefore appears in whole-site totals and not in any per-course figure. That is why the site total legitimately exceeds the sum of the per-course totals, and the difference is the RAG bill.

## Common problems and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| RAG enabled but answers still say "not in course materials" | Index has not run yet. Check `mdl_local_ai_course_assistant_chunks` for rows. | Site Admin → SOLA → RAG Index → "Reindex all courses." |
| Some pages indexed, others not | Page is `format=FORMAT_HTML` but contains only an embed or iframe with no text | Add explanatory text to the page OR enable the SCORM/transcript indexers if applicable |
| PDF resources not indexed | `pdftotext` binary not installed on the Moodle host | `apt install poppler-utils` (Debian/Ubuntu) or `brew install poppler` (macOS). Then re-trigger indexing for the affected courses. |
| RAG latency spiking on one course | Course has accumulated >3,000 chunks | Run the chunk-count query above. If over threshold, either trim chunks (raise `rag_chunksize`) or plan migration. |
| RAG returns irrelevant chunks | Query is too short ("explain this") to embed well | This is a known limitation of bag-of-words-style retrieval; expand prompt-template guidance to nudge students toward fuller questions. Or raise `rag_topk` so the right chunk lands in the top-K window. |
| Embedding cost surprising | Daily drift sweep re-embedding more than expected | Check `mdl_local_ai_course_assistant_chunks.timemodified`. If a content-rewrite cron is touching every page nightly, the drift sweep re-embeds everything. Throttle the upstream cron. |
| `rag_latency_ms` column always null on assistant rows | Per-course `rag_enabled_course_<id>` is 0 even though site-wide is 1 | Check the per-course override in the per-course settings page. |
| Reindex reports "Indexing did not run: the RAG spend cap for this period has been reached" | A `rag` capability cap is configured and this period's spend is over it | Raise the cap or wait for the next period. The existing index is untouched, and a partially completed run did not prune anything. |
| Answers lost their citations sitewide, chat otherwise fine | The `rag` cap is exceeded, so query embedding is skipped and retrieval returns nothing | Check the RAG line in the admin spend panel against the cap. Same symptom as an empty index, so confirm which one it is before reindexing. |
| Rerank spend lower than expected after upgrading to v6.9.5 | Expected. `rerank_candidates` dropped 50 to 20 and the ambiguity gate skips about 30% of queries | Nothing to fix. Recall was measured unchanged. Set `rerank_margin_threshold=0` to restore always-rerank if you need to compare. |
| Site-wide spend total exceeds the sum of per-course totals | Expected. Embedding and rerank rows are booked against `SITEID` | The difference is the RAG bill. See [Spend caps and cost visibility](#spend-caps-and-cost-visibility). |
| Debug log says "unreadable embedding_bin, falling back to JSON" | A packed vector blob is corrupt or truncated. Retrieval is still correct via the JSON fallback, just slower for those rows | `php admin/cli/backfill_embedding_bin.php --verify` to find the affected chunks, then reindex that course. |

## When to migrate off MySQL + PHP cosine

The current storage pattern (chunks table holding the vectors, cosine computed in PHP) works fine at pilot scale. It degrades past ~3,000 chunks per course (per the latency table above) and is genuinely broken past ~10,000 chunks per course. The v6.9.5 packed-vector column pushes those thresholds out somewhat by halving the decode, but it does not change the shape of the problem: every retrieval still scores every chunk in the course.

Migration options, in order of least disruption:

1. **MySQL 8.0 VECTOR type:** if your Moodle DB is MySQL 8.0+. One-day refactor. Latency drops to single-digit ms.
2. **pgvector:** if Saylor ever moves Moodle to Postgres. Native vector indexes; same one-day refactor pattern.
3. **External vector DB (Pinecone, Qdrant):** new ops surface; adds GDPR Article 17 erasure complexity across two storage systems. Skip unless you have a specific reason.

See `.drafts/sola-vector-db-evaluation.md` for the full decision matrix.

## Security note: chunk sanitization at index time

Every chunk passes through `classes/security.php::sanitize_rag_chunk()` before insert into the chunks table. Prompt-injection markers (role delimiters, section markers, "ignore previous instructions"-style phrases) are replaced with `[redacted]`. The number of replacements is surfaced in the RAG Index stats per indexing run. This means a malicious or attacker-controlled course page cannot inject instructions into the system prompt via RAG retrieval. The current-page injection path runs the same sanitizer on its own input.

If you see unusually high redaction counts on a particular course, investigate the source content; legitimate course material rarely trips these markers.

## Self-hosted backends: why RAG is mandatory, not optional

On a small self-hosted backend (for example a single GPU running vLLM), the context window is the binding constraint, and a large uploaded document (a 250-page PDF is roughly 160,000 tokens) cannot fit in the prompt at all. RAG is what makes those documents usable: it keeps each prompt small and bounded regardless of source size, which also keeps the backend in its high-concurrency band. See [Deployment Sizing](Deployment-Sizing) for the context-window-versus-concurrency math, the lever list, and how `rag_topk` and `rag_chunksize` interact with the backend window.

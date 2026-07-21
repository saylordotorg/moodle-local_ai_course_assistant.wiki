# RAG Guide

**Applies to:** SOLA v5.5.5+ (the per-message `rag_latency_ms` column shipped in v5.4.6, the per-call failover decorator in v5.5.0, and the rest of the patches through v5.5.5).

Retrieval-Augmented Generation in SOLA is an opt-in feature that pulls the most relevant course-content chunks into the system prompt for each chat turn, instead of (or in addition to) the full current-page text. This page covers when to turn it on, when not to, what it costs, and how to monitor it.

For the architecture and migration-cost analysis, see `.drafts/sola-vector-db-evaluation.md`.

## Summary

- RAG is off by default. The default-on path (current-page injection + course-structure summary) handles 80% of tutoring questions correctly without it.
- Turn RAG on when a course has more than ~500 pages of content OR when you expect students to ask cross-page questions ("where in the course did we cover X?").
- Leave RAG off when courses are small, when learners stay on one page at a time, or when you have not yet provisioned an embedding API key.
- Per-course chunk count under 1,000 is fine on the current MySQL + JSON embedding storage. Between 1,000 and 3,000 chunks per course is the watch zone. Past 3,000 chunks per course, plan a pgvector or MySQL VECTOR migration before the next semester.
- Monitor with the `rag_latency_ms` column (v5.4.6+) and the chunk-count query at the end of this page.

## What RAG actually does in SOLA

A chat turn without RAG looks like:

1. Student types a message.
2. SOLA builds the system prompt with: identity, course structure summary, current-page text (capped by `current_page_content_maxchars`), recent chat history.
3. SOLA sends the prompt and the new user message to the LLM.

A chat turn with RAG looks like the above PLUS:

1. SOLA embeds the user's message using the configured embedding model (default `text-embedding-3-small`).
2. SOLA fetches all chunks belonging to the active course from `local_ai_course_assistant_chunks`, decodes the JSON-stored embeddings, computes cosine similarity to the query embedding, sorts, and returns the top K (`rag_topk`, default 5).
3. The top K chunks get injected into the system prompt under a "Relevant Course Content (RAG)" section, ahead of the current-page text.
4. The system prompt is sent to the LLM as usual.

The wall-clock cost of step 2 is recorded per assistant message in the `rag_latency_ms` column (v5.4.6+). The dollar cost is the embedding-API call for the query (~$0.00001 per turn) plus a one-time indexing cost per course.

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
3. **Embedding provider, model, API key:** these default to OpenAI + `text-embedding-3-small` + the API key configured in the AI Provider & Models page. Override only if you want a different embedding provider.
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
- Pull all course chunks from DB, decode JSON, compute cosine in PHP, sort: 5 to 250 ms per turn depending on chunk count (see the latency table below).
- Inject top K chunks into the system prompt: increases prompt size by roughly `rag_topk` × 530 tokens, about 2,600 to 3,000 extra tokens (~12,000 characters) at defaults. At gpt-4o-mini's $0.15/MTok input this is about +$0.0004 per chat turn.

### Drift sweep

A daily cron task (`task/auto_reindex_rag_drifted`) re-embeds only the chunks whose source page changed since the last sweep. Typical drift sweep handles 0-50 chunks per course per day, embedding cost negligible.

## Latency table (current MySQL + JSON storage, cold cache)

| Per-course chunk count | Cold-query RAG latency added per chat turn |
|---|---|
| 200 | ~10ms |
| 500 | ~25ms |
| 1,000 | ~50ms |
| 3,000 | ~150ms |
| 5,000 | ~250ms |
| 10,000 | ~500ms |
| 30,000 | ~1.5s |

The static in-request cache helps once a learner is mid-conversation (second and subsequent turns skip the JSON decode). The numbers above are first-message-of-session.

## Advanced retrieval tuning: rerank and parent-document

Two optional refinements sit on top of the base cosine search. Both are **off by default**; enable them once RAG is working and you want better answer quality.

### Rerank (two-stage retrieval)

`rerank_enabled` adds a second stage: cosine returns the top `rerank_candidates` (default 50), then a cross-encoder (Voyage rerank-2.5) re-scores each (query, chunk) pair for a relevance-ordered top-k. It needs a rerank API key (`rerank_apikey`, or it reuses the Voyage embedding key). In the 2026-07-21 judge benchmark this was the single biggest quality gain (nDCG@10 0.906 to 0.935 on terse queries; also positive on conversational). Cost is usage-based (about $0.05 per million tokens reranked). If the key is missing or the call fails, retrieval falls back to plain cosine automatically, so turning it on is low-risk.

### Parent-document retrieval (`rag_return_scope`)

By default RAG injects the single matched ~400-word chunk (`chunk`). Parent-document retrieval keeps that precise selection but, as a final step, expands each hit back to its surrounding context using the chunk's page (`cmid`) and position (`chunkindex`):

- `window` (with `rag_window_size`, default 1): the matched chunk plus N neighbouring chunks on each side.
- `page`: the whole module page the match belongs to.

Expanded passages are deduplicated by page and capped at `rag_parent_max_chars` (default 6000), falling back window then single-chunk if a page is too large. The model then receives coherent, complete passages instead of fragments, which matters most when an answer spans a page.

When it helps: the benchmark found `window` neutral on terse keyword questions but the top-ranked arm on conversational, multi-part questions (nDCG@10 0.954 vs 0.928 baseline) - the kind real learners actually ask. `window` and `page` tie on ranking, so `window` is the lighter choice. Reproduce with `admin/cli/run_rag_fixture_benchmark.php --judge --questions=tests/golden/rag_fixtures_conversational_bus101_pol101.json`.

### Recommended defaults

Leave both **off** (`rag_return_scope=chunk`, `rerank_enabled=0`) unless you have measured a reason to change - which is why the plugin ships this way. window/page raise per-query token cost and rerank needs an extra API key; neither should surprise a fresh install. Turn them on deliberately for conversational-heavy courses once RAG is indexed and you have watched the token and latency impact. (Saylor runs rerank + window on its dev fleet, enabled via the signed policy bundle after measuring the lift.)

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

## When to migrate off MySQL + JSON

The current storage pattern (chunks table with JSON-encoded embeddings, cosine computed in PHP) works fine at pilot scale. It degrades past ~3,000 chunks per course (per the latency table above) and is genuinely broken past ~10,000 chunks per course.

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

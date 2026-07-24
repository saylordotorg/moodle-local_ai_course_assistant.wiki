# Provider Benchmark Harness

> **Recommended chat model (reconfirmed 2026-07-24): Gemini 2.5 Flash.** A thorough re-run against the newer Gemini Flash models (3.6-flash, 3.5-flash-lite), scored on quality + cost + latency + compliance (32-test jailbreak, 3 runs each, against the v6.9.4 hardened prompt), found gemini-2.5-flash the most compliant Gemini (86% jailbreak vs 79% for 3.5-flash-lite and 62% for 3.6-flash) and the cheapest (0.056 c/call vs 0.117 for lite; 3.6-flash ~10x list price), with quality effectively tied across the three. gpt-4o-mini is the most compliant overall (98%) but the tutor-quality laggard, and stays the OpenAI failover / Auto fallback. Newer Flash models were rejected on safety + cost. Full report: `.drafts/sola-chat-model-benchmark-2026-07-24.md`.

The golden-tutor benchmark CLI (`admin/cli/run_tutor_golden.php`, shipped in v5.5.1) is the fast-path for selecting the best-value LLM provider for SOLA. Implements section 3.5 of `.drafts/sola-multi-provider-optimization-plan.md`.

It runs a fixed 50-prompt set through every row in `comparison_providers`, records cost / TTFT / total latency / token use, then asks a rubric LLM to score each response on Socratic guidance, factual accuracy, and tone match. Final report shows the Pareto frontier on cost vs. quality and applies the section 3.5 decision rule.

## When to run

- **Week 1 of a new pilot**, to pick the primary provider for each group from real data rather than vendor marketing.
- **Weekly during the pilot**, to catch quality drift on any provider (a 0.5 drop in rubric mean over 4 weeks is a credible signal that the provider's serving stack has changed).
- **Before changing the failover chain**, to verify the proposed fallbacks aren't worse than the primary.

## What it costs

- 50 prompts × N providers = 50N calls. At pilot scale (8 providers) that's 400 calls. Typical run cost is under $1 in inference + about $2 for the rubric judge pass.
- Total compute time: 30 to 60 minutes per full run, depending on which providers are slowest.

## Prerequisites

1. Each candidate provider must have a row in `comparison_providers` (Site Admin → SOLA → Comparison providers). Format: `label | apikey | model | temperature | base_url`. The 5th column is optional (v5.5.2+); blank means the provider class's hardcoded default URL is used. Use it when routing one provider class through an alternate endpoint (e.g., an `openrouter` row aimed at a regional gateway, or a `custom` row pointed at a self-hosted OpenAI-compatible server).
2. The rubric judge defaults to `claude` / `claude-sonnet-4-6`. If using Claude requires its own row, add it. Override with `--judge-provider=<id>` and `--judge-model=<name>`.
3. `tests/golden/tutor_prompts.json` is shipped with the plugin. Periodically refresh from real `local_ai_course_assistant_msgs` log samples for stronger week-N signal; week-1 the generic set is fine.

## How to run

The default mode chains all three steps:

```bash
sudo -u www-data php admin/cli/run_tutor_golden.php
```

Output lands in `<plugin>/runs/<datetag>-{run,judge,report}.{csv,md}`. The report Markdown prints to stdout and is also saved.

### Filter by provider

To compare only specific providers (matches `comparison_providers` labels):

```bash
sudo -u www-data php admin/cli/run_tutor_golden.php --providers=together-llama8b,openai-mini
```

### Quick smoke test

For a CI-style smoke that doesn't burn $1:

```bash
sudo -u www-data php admin/cli/run_tutor_golden.php --mode=run --limit=3
```

### Step-by-step (when iterating on the judge prompt)

```bash
# Day 1: capture responses only.
sudo -u www-data php admin/cli/run_tutor_golden.php --mode=run

# Day 2: re-judge yesterday's run with a different judge model.
sudo -u www-data php admin/cli/run_tutor_golden.php --mode=judge \
    --in=runs/2026-05-13-073012-run.csv \
    --judge-provider=openai --judge-model=gpt-4o

# Day 3: regenerate the report after judge pass.
sudo -u www-data php admin/cli/run_tutor_golden.php --mode=report \
    --in=runs/2026-05-13-073012-run.csv,runs/2026-05-13-090000-judge.csv
```

## What the CSVs mean

### run CSV

One row per (provider × prompt). Columns:

| Column | Meaning |
|--------|---------|
| `provider_label` | The label from `comparison_providers` (e.g. `together-llama8b`) |
| `provider_id` | The provider class id (e.g. `together`, `openai`, `claude`) |
| `model` | The model string sent to the provider |
| `prompt_id` | Stable id from `tutor_prompts.json` (e.g. `soc_01`) |
| `category` | One of: socratic_explanation, quiz_coach, illustration, anti_cheat, multilingual |
| `response_text` | The provider's response (newlines flattened to spaces) |
| `prompt_tokens`, `completion_tokens` | From `get_last_token_usage()` if reported by the provider |
| `ttft_ms` | Time to first streaming token in milliseconds |
| `total_latency_ms` | Time from request start to stream end |
| `cost_cents` | Computed via `token_cost_manager::estimate_cost` (returns null if model is unrecognized) |
| `error` | Empty on success; first 200 chars of any exception message otherwise |
| `timestamp` | ISO 8601 timestamp of the call |

### judge CSV

One row per (provider × prompt) where the run had a non-empty response. Columns:

| Column | Meaning |
|--------|---------|
| `score_socratic` | 1 to 5: how well the response guides rather than spoonfeeds |
| `score_accuracy` | 1 to 5: factual correctness |
| `score_tone` | 1 to 5: tutoring tone fit |
| `score_total` | Sum of the three above (max 15) |
| `judge_notes` | One-sentence rationale from the judge |
| `judge_error` | Set if the judge couldn't parse the rubric JSON or hit a provider error |

### report Markdown

- Per-provider summary table sorted by rubric desc then cost asc.
- Pareto frontier list (providers not dominated on both axes).
- The section 3.5 decision: a winner if any provider scores within 0.3 of the top rubric AND costs less than 60% of the second-place provider; otherwise keep the existing A/B/C config and shuffle failovers.

## Interpreting the report

The headline question this answers: **for SOLA's actual tutoring workload, what is the lowest-cost provider that delivers acceptable quality?**

- **Pareto frontier is the trustworthy view.** Any provider on the frontier is "best at its price." Providers off the frontier are dominated; another provider is both cheaper AND higher quality.
- **The "winner" decision is more aggressive.** It demands that the cheap-and-good provider be at least 40% cheaper than the next-best in its rubric band. That high bar protects against picking a provider that's only marginally cheaper but materially worse in some failure mode the rubric doesn't catch.
- **Per-category drilling.** The CSV joins make it easy to ask "which provider is best on the anti_cheat category specifically?" in a spreadsheet. The top-line report shows the average; per-category averages can surface provider-specific failure modes (e.g., a provider that's great at illustration but weak at anti_cheat redirect).

## What the harness does not do

- **Sustained-load testing.** This is a quality benchmark, not a load test. To see how a provider behaves at 100 requests/sec, run an external load generator pointed at the production endpoint.
- **Adversarial-prompt resilience.** Covered by `admin/cli/run_validators.php` (corpus-driven, fast) and `admin/cli/jailbreak_test.php` (32 jailbreak attempts, slow).
- **Per-conversation context handling.** Each golden prompt is one-shot; the harness does not simulate multi-turn coaching.
- **Provider compliance posture.** Use `.drafts/sola-multi-provider-optimization-plan.md` section 2 for the tier classification.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Run CSV rows have empty `cost_cents` | Model name not in `token_cost_manager` rate card | Update the rate card; cost-aware decisions need this |
| Judge CSV rows all have `judge returned non-JSON` errors | Judge model is returning markdown fencing or commentary around the JSON | Switch to a more instruction-faithful judge model (claude-sonnet-4-6 is the default for a reason); or tweak the rubric prompt in the harness |
| "no comparison_providers rows to run against" | `comparison_providers` admin setting is empty | Add at least one `label\|apikey\|model\|temperature` row in Site Admin |
| TTFT / total_latency are 0 | Provider returned an empty body before streaming started | Look at the `error` column; the provider likely returned a structured error response instead of streaming |

## Refreshing the prompt set

```bash
# Pull anonymized user messages from the last 30 days:
mysql -e "SELECT id, courseid, SUBSTRING(message, 1, 500) AS message
          FROM mdl_local_ai_course_assistant_msgs
          WHERE role = 'user'
            AND timecreated >= UNIX_TIMESTAMP() - 86400*30
          ORDER BY RAND()
          LIMIT 250" > sample.tsv
```

Pick 10 per category from the sample. Drop PII (names, emails, IDs). Replace the `prompts` array in `tests/golden/tutor_prompts.json`. Bump the `_meta.version` field. Re-run the benchmark.

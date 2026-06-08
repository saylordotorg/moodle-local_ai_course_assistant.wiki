# Deployment Sizing (self-hosted backends)

This page explains how to size a self-hosted AI backend (for example a single GPU running vLLM) for SOLA, and how the SOLA settings map onto the backend's limits. If you use a hosted provider (OpenAI, Anthropic, Google) with a large context window, none of this applies: leave **Backend context window** at 0 and skip to the cost notes at the end.

## The one relationship that matters

On a fixed GPU, the context window and the number of simultaneous users trade directly against each other:

```
simultaneous requests = total KV cache tokens / max_model_len per request
```

After the model weights load, the rest of the card's memory becomes the KV cache, and that cache is shared across every request running at the same time. vLLM prints both numbers at startup:

```
INFO kv_cache_utils.py: GPU KV cache size: 20,384 tokens
INFO kv_cache_utils.py: Maximum concurrency for 8,192 tokens per request: 2.49x
```

That second line is just the division: 20,384 / 8,192 = 2.49. In plain terms, on this card with an 8K window the backend serves about 2 students at once.

## Worked example: NVIDIA A30 24GB

The numbers above are from a real A30 24GB running a quantized vision model (weights ~9 GiB, leaving 20,384 KV cache tokens). The context window you choose sets how many learners the card serves:

| Context per request (max_model_len) | Simultaneous requests (approx) |
|---|---|
| 2,048 tokens | 9 to 10 |
| 4,096 tokens | 5 |
| 8,192 tokens | 2 |
| 16,384 tokens | 1 |
| 32,768 tokens | does not fit even one request |

Halving the window roughly doubles the number of concurrent learners, and vice versa.

## Why document size forces RAG

A page of text is very roughly 600 to 800 tokens (token-dense languages such as Hungarian run toward the higher end). So:

- 3 pages: about 2,000 tokens (fits easily)
- 10 pages: about 7,000 tokens (already fills an 8K window)
- 50 pages: about 35,000 tokens (larger than the whole A30 KV cache)
- 250 pages: about 160,000 tokens (eight times the whole card)

A large document cannot go into the prompt at all, and even at the top end, stuffing raw material into context maxes out around 10 pages while dropping you back to ~2 concurrent learners.

RAG (enabled by default in SOLA) solves this by decoupling document size from prompt size. The whole document is indexed once into embeddings; for each question SOLA retrieves only the handful of relevant passages (by default `rag_topk` = 5 chunks of `rag_chunksize` = 400 words) and puts those in the prompt. The prompt stays small and bounded (roughly 3K to 4K tokens) whether the source is a leaflet or a textbook, which keeps every request in the cheap high-concurrency band and makes answers more specific. See [RAG Guide](RAG-Guide).

## Getting more headroom on the same card

Four levers raise capacity without new hardware, roughly in order of effort:

1. **Lower `max_model_len`.** If RAG keeps prompts under 4K, set the backend window to 4,096 and concurrency roughly doubles.
2. **Enable fp8 KV cache** (`kv_cache_dtype=fp8` in vLLM). Roughly doubles how many tokens fit in the KV cache, so either double the users or double the context.
3. **Quantize the weights** (AWQ or GPTQ 4-bit). Every GiB freed from weights becomes KV cache.
4. **Cap the maximum response length.** A request holds its KV slot for the whole generation, so shorter answers free the slot sooner and raise effective throughput.

## How SOLA settings map to the backend

| SOLA setting | What it controls | Self-hosted guidance |
|---|---|---|
| **Backend context window (`backend_context_tokens`)** | The backend's `max_model_len`. 0 = hosted/unlimited (no clamping). | Set it to your real window (e.g. 8192). SOLA then shrinks the system-prompt character budget so the prompt plus reserved output and history fit, even in token-dense languages. |
| **Max Response Length (`max_tokens`)** | Reserved output tokens. | Lower it (e.g. 768) to free window for the prompt and raise concurrency. |
| **System prompt character budget (`prompt_budget_chars`)** | Upper bound on the assembled system prompt. | The window clamp caps this automatically; you rarely need to touch it. |
| **Backend retry attempts (`backend_retry_attempts`)** | Bounded retry on a transient 429/503 before any text streams. | Keep at 2 so a momentary capacity spike does not surface an error to the learner. |

Two shortcuts:

- **Deployment presets page** (`deployment_profile.php`): one click applies a recommended bundle for a self-hosted small-context backend (8192 window, 768 output, 6 history pairs, RAG top-k 4, and so on) or restores hosted defaults. The values are written into the normal settings and stay editable.
- **Backend self-test page** (`backend_selftest.php`): runs a live check that round-trips a tiny completion, auto-detects the backend window (`max_model_len` via `/v1/models` where the server exposes it), compares it to your configured value, confirms the prompt budget floor fits, and checks embeddings. Run it right after configuring a self-hosted backend.

## Scaling out to many learners

When one card cannot serve your peak concurrency, add cards. A rough fleet estimate:

```
cards needed = peak concurrent learners / (KV cache tokens / max_model_len per request)
```

For example, 50 learners hitting an A30 8K setup at the same instant need about `50 / 2.49 = 21` cards at that moment. Peak concurrency is far below total enrolled learners: most learners are reading, not mid-request. A practical planning factor is to size for the busiest minute, not the headcount. Putting the backend behind a queue or a load balancer that spreads requests across cards lets a small fleet absorb bursts that exceed steady-state capacity, with SOLA's bounded retry smoothing the brief overflows.

## When hosted is cheaper

At Saylor's projected scale, hosted providers undercut a self-hosted GPU fleet because you pay only for tokens used, not idle GPU time. The text-only hosted baseline is about $1.4k/month at 100k Saylor MAU (see `.drafts/sola-pilot-to-scale-vendor-recommendations-2026-06-01.md`). Self-hosting earns its place when data residency, air-gapping, or an already-owned GPU drives the decision rather than marginal cost. SOLA supports either: set **Backend context window** to your card's limit for self-hosted, or leave it at 0 for a hosted large-context model.

## See also

- [Admin Settings](Admin-Settings)
- [RAG Guide](RAG-Guide)

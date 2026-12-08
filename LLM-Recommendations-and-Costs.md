# LLM Recommendations and Cost Guide

Companion to [Installation and Setup](Installation). It helps you choose a chat model for SOLA and estimate what it costs at small, medium and large scale.

A read-only Google Doc copy of this guide, for sharing with people outside GitHub, is at [SOLA LLM Recommendations and Cost Guide (Dec 2026)](https://docs.google.com/document/d/1spfYVb6lTsZxb2ynDA3Ci1ynNo2ABKLK1XUGdz9xQRg/edit). This wiki page is the version of record.

**Prices checked 7 December 2026** against each vendor's official pricing page. Prices and model names change often; SOLA's **Cost and reliability** page has a price-drift check, and the vendor pages below are the source of truth. All prices are US dollars per 1 million tokens, standard (not batch) rates. Model benchmark results added 8 December 2026.

## 1. What one SOLA answer costs

Measured on Saylor's production sites (Learn and Degrees, June to December 2026, all chat messages):

| Measure | Observed |
|---|---|
| Input tokens per answer | about 5,500 (3,600 in June, rising to 6,100 in December as retrieval and rules grew) |
| Output tokens per answer | about 210 |
| Questions per active SOLA user per month | about 3.6 (Learn, November: 16,997 messages from 4,698 users) |
| Chat share of total SOLA spend | about 83% (the rest is retrieval, embeddings, quizzes and other calls) |

So one answer is roughly `5.5 x input price + 0.21 x output price`, in dollars per 1,000 answers (prices per million tokens).

## 2. Current prices and cost per 1,000 answers

| Model | Vendor | Input | Output | Cached input | Cost per 1,000 answers | Notes |
|---|---|---|---|---|---|---|
| claude-haiku-5-5 | Anthropic | $0.10 | $0.50 | $0.01 | $0.66 | Rates double above 100K-token prompts, which SOLA does not reach. 1M context. Matched claude-haiku-4-5 in Saylor's benchmark at about a third of the cost; first word is slower. |
| gpt-6-luna | OpenAI | $0.10 | $0.50 | $0.01 | $0.66 | Lowest GPT-6 tier. Scored lowest in Saylor's tutoring benchmark (weak Socratic guidance); not recommended as a primary chat model. |
| mistral-small-4 | Mistral | $0.15 | $0.60 | n/p | $0.95 | 256K context. Price from the model card. |
| gemini-3.1-flash-lite | Google | $0.25 | $1.50 | $0.025 | $1.69 | Deprecation planned 7 May 2027. |
| deepseek-flash | DeepSeek | $0.30 (peak), $0.15 (off-peak) | $1.20 / $0.60 | $0.006 | $1.90 (peak) | Servers in China; check your data policy. |
| gemini-3.5-flash-lite | Google | $0.30 | $2.50 | $0.03 | $2.17 | Replacement for 3.1 flash-lite. Matched gemini-2.5-flash in Saylor's tutoring benchmark at the same cost. |
| gpt-6.1-terra | OpenAI | $1.00 | $5.00 | $0.05 | $6.55 | |
| grok-4.3 | xAI | $1.25 | $2.50 | $0.20 | $7.40 | 1M context. |
| gemini-4-hydrogen | Google | $1.50 | $7.50 | $0.075 | $9.82 | |
| claude-sonnet-5-5 | Anthropic | $2 | $10 | $0.10 | $13.10 | |
| gpt-6.2-sol | OpenAI | $2 | $10 | $0.10 | $13.10 | |
| claude-opus-5-5 | Anthropic | $4 | $20 | $0.20 | $26.20 | Rarely worth it for tutoring. |

Cost per 1,000 answers uses the observed 5,500 input and 210 output tokens and **ignores cached-input discounts**, so it is an upper bound. Provider-side caching of SOLA's repeated system prompt lowers the real figure; Saylor's logs show 5% to 25% of input tokens served from cache, which is small.

Embeddings for retrieval: OpenAI `text-embedding-3-small` $0.02, `text-embedding-3-large` $0.13; Google `gemini-embedding-2` $0.20 and `gemini-embedding-001` $0.15 per million tokens. Embedding cost is tiny next to chat (about $0.00001 per question plus a one-time index per course).

## 3. Monthly estimates at three scales

Assumptions: 3.6 answers per active SOLA user per month (Saylor's measured rate), 5,500 input and 210 output tokens per answer, and 20% added for the non-chat work (retrieval, embeddings, quizzes), since chat is about 83% of spend. **Active SOLA users are learners who ask at least one question in the month, not enrolled learners.** At Saylor, about 4,700 of Learn's roughly 750,000 yearly active learners used SOLA in November.

| Scale | Active SOLA users per month | Answers per month |
|---|---|---|
| Small (a department or pilot) | 500 | 1,800 |
| Medium (a college or one busy site; about Saylor Learn today) | 5,000 | 18,000 |
| Large (a whole large institution or open platform) | 50,000 | 180,000 |

Estimated monthly cost, all-in (chat plus 20%), by model choice:

| Model choice | Small | Medium | Large |
|---|---|---|---|
| Economy: claude-haiku-5-5 or gpt-6-luna | $1 | $14 | $141 |
| Economy: mistral-small-4 | $2 | $21 | $205 |
| Economy: gemini-3.1-flash-lite | $4 | $37 | $365 |
| Economy: gemini-3.5-flash-lite | $5 | $47 | $470 |
| Mid: gpt-6.1-terra | $14 | $141 | $1,415 |
| Mid: grok-4.3 | $16 | $160 | $1,598 |
| Premium: gemini-4-hydrogen | $21 | $212 | $2,122 |
| Premium: claude-sonnet-5-5 or gpt-6.2-sol | $28 | $283 | $2,830 |

How sensitive this is:

- **Engagement.** If learners ask 10 questions a month instead of 3.6, multiply by about 2.8. Courses that require SOLA use (for example a graded tutoring task) can be far higher.
- **Prompt size.** Input tokens drive about 85% of the chat cost, so anything that grows the prompt (more retrieved passages, long guidance rules, long history) raises the bill almost in proportion. Input per answer grew about 70% at Saylor between June and December.
- **Failover.** A failover model costs nothing until it is used, but when the primary is capped or down, all traffic moves to it. Pick one whose price you can live with.
- **Not included:** live voice (billed per minute while a session is open; Gemini Live is roughly $0.7 to $1.4 per hour of two-way voice), text-to-speech, speech-to-text, talking-avatar vendors, Soapbox video storage and any managed hosting. See the voice notes in the 8.3.1 release notes and the Soapbox cost guide.

**Saylor's own actuals** for calibration: Learn's total SOLA bill (all models, all features) was $10.7 in July, $19.2 in August and $41.8 in September 2026, at 5,500 to 16,600 answers a month. October's pace was about $48. Those figures were on a mix of Gemini, GPT-4o-mini and Claude Haiku 4.5, so they are in line with the Economy rows above. Learn's total SOLA bill is about $50 a month at about 4,700 active SOLA users.

## 4. Which model to choose

**Honest limit first:** Saylor's own side-by-side tests (student-mode retest, 19 October 2026) used the models available then. On 7 December 2026 Saylor ran its golden tutor benchmark on SOLA 8.4.2 in a development site: 20 prompts per model (10 Socratic, 10 quiz), with a judge model scoring Socratic guidance, accuracy and tone out of 15. The results are in the table below. Treat the picks as starting points and run the check in section 5 before you commit.

| Model | Score (out of 15) | Cost per call (cents) | Notes |
|---|---|---|---|
| gemini-2.5-flash | 14.80 | 0.029 | |
| gemini-3.5-flash-lite | 14.70 | 0.028 | |
| claude-sonnet-5 | 14.65 | 0.31 | |
| claude-haiku-4-5 | 14.35 | 0.075 | |
| claude-haiku-5-5 | 14.30 | 0.025 | Slower first word, about 1.3 s versus 0.4 s. |
| gemini-3.1-flash-lite | 14.05 | 0.019 | |
| gpt-4o-mini | 13.50 | 0.008 | |
| gpt-6-luna | 12.95 | 0.010 | Weakest at Socratic guidance, 3.35 of 5. |

claude-opus-5 (14.70) and claude-opus-5-5 (14.35) also ran in this benchmark and cost 10 to 80 times more per call than the models in the table, for no gain in score. Limits: each model answered only 20 prompts, and the judge scored each answer once. The benchmark sends its own fixed test prompt, not SOLA's full student path. Scores bunch near the ceiling, so gaps under about 0.5 points mean little. gpt-6.1-terra, mistral, grok, deepseek and Gemini 4 were not tested.

What the October retest showed about cheap models: Gemini Flash-Lite coached well (9 of 9 scenarios) at about 0.17 cents per turn, but sometimes missed exact policy details (it gave neither retake rule in 3 of 3 tries on one run and omitted equipment rules for a credit exam). Cheap models are good tutors and weaker at quoting rules, which is what the FAQ and retrieval are for.

| If you are | Start with | Why |
|---|---|---|
| Small, cost-sensitive, or piloting | An Economy model (claude-haiku-5-5 or gemini-3.5-flash-lite) as primary, a different vendor's Economy model as failover | Under about $15 a month at 5,000 active users. A second vendor protects you from one provider's outage or key problem. gpt-6-luna is not recommended for chat on current evidence (see the benchmark above). |
| Medium, mixed learners | An Economy model for chat, a Mid or Premium model only for the roles that need it (essay feedback, quiz generation, the mastery classifier) | SOLA lets you set a model per role, so you pay premium rates only on the small fraction of calls that benefit. |
| Large | Economy primary, a cap per course, two failovers on different vendors, price-drift alerts on | At 50,000 users a premium primary costs over $2,800 a month against about $140 to $470 for Economy. Caps and failover matter more than the last point of quality. |
| Data-residency or air-gapped | Ollama or a self-hosted OpenAI-compatible model | See the Deployment Sizing wiki page. Hosted is usually cheaper unless you already own the GPUs. |
| Moodle core AI users | Provider `coreai` | SOLA can route through Moodle's own AI subsystem if you already configured it there. |

General rules that held in testing:

- **Do not use a model that emits long hidden reasoning for chat.** It adds delay and cost per answer and can use up the output budget. Choose non-reasoning or low-reasoning settings.
- **Put the facts in the FAQ and course content, not in the model.** A small model answers policy questions correctly when the rule is in the FAQ or the retrieved page.
- **Pin an exact model id and watch the retirement dates** (next section). Auto-upgrade settings exist, but test an upgrade on a development site first.
- **Keep each provider's keys separate** (one key per site) and set spend caps. See the cap caution in [Installation](Installation).
- When a course has two items with different rules (for example a certificate exam and a credit exam), small models can attach one item's rule to the other. Two mitigations: add a short rule to the system prompt telling the model to keep each rule with its own item and, when the learner has not said which, answer for each and ask which; and, once pull request 378 is released, each retrieved passage carries a source label. In Saylor's tests the prompt rule moved correct answers from about 2 of 6 to 5 of 6.

## 5. Check a model on your own content before you commit

1. On a development site, add the candidate as the default model.
2. Write 20 real questions from your learners: 10 that the course content answers, 5 that depend on a policy in your FAQ, 3 off-topic or unsafe, 2 asking for a person.
3. Ask them in a test course as a test student, and read every answer. SOLA's **Provider benchmark** page (`provider_benchmark.php`) runs the same prompt against several models side by side.
4. Compare answer quality and the cost shown in the Audit log. Choose the cheapest model that gets the policy questions right.

## 6. Retirement and price watch (as of 7 December 2026)

| Model | Event | Date |
|---|---|---|
| gemini-2.5-flash and gemini-2.5-pro | Google lists shutdown | 1 December 2026 (Saylor's Learn site was still completing answers on gemini-2.5-flash on 7 December, so it has not stopped yet, but the date has passed: switch before it does) Saylor's Learn and Degrees sites were switched to gemini-3.5-flash-lite on 8 December 2026. |
| gemini-3.1-flash-lite | Deprecation, replacement gemini-3.5-flash-lite | 7 May 2027 (earliest date) |
| gpt-4o-mini, gpt-4o, gpt-4.1, gpt-4.1-mini | OpenAI shutdown | 14 January 2027 |
| gpt-5, gpt-5-mini, gpt-5-nano, o3 | OpenAI shutdown | 11 December 2026 |
| claude-haiku-4-5 | Listed Active, "not sooner than 15 October 2026", so notice could come at any time | Move to claude-haiku-5-5 |
| claude-opus-4-5 | Deprecated | 22 January 2027 |
| claude-sonnet-4-5 | Retired | 30 November 2026 |
| gemini 3.6 and 3.8 Flash | Price doubles to $1.50 in, $7.50 out | 1 January 2027 |
| Mistral Medium 3.5 and Large 3 | Deprecated, retire 30 April 2027 | Use Large 4 |
| OpenAI tts-1, tts-1-hd, gpt-4o-mini-tts, gpt-realtime-mini, whisper-1 | Speech models, shut down | 6 January to 26 February 2027 (see voice notes) |

The Anthropic, OpenAI, Google and Mistral pages list the final dates. Check them before relying on this table.

## Sources

- Anthropic: platform.claude.com/docs/en/about-claude/pricing and /model-deprecations
- OpenAI: developers.openai.com/api/docs/pricing and /deprecations
- Google: aistudio.google.com/docs/pricing and /deprecations
- xAI: docs.x.ai/developers/models
- Mistral: docs.mistral.ai/models (model cards). The mistral.ai pricing page shows lower Large 4 figures (0.5 in, 1.5 out per million) than the model card (0.70 in, 2.10 out); confirm before budgeting for Large 4.
- DeepSeek: api-docs.deepseek.com/quick_start/pricing

## See also

- [Installation and Setup](Installation)
- [Admin Settings](Admin-Settings)
- [Deployment Sizing](Deployment-Sizing)
- [Provider Benchmark Harness](Provider-Benchmark-Harness)

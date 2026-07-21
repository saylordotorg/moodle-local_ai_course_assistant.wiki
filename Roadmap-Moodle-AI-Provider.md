# Moodle `\core_ai` Provider Integration

**Status:** Implemented (dual mode) &nbsp;|&nbsp; **Shipped:** `coreai` provider + `auto` default &nbsp;|&nbsp; **Ongoing:** track `\core_ai` upstream

## Current status: implemented and shipping

SOLA supports **both** its own multi-provider layer and Moodle `\core_ai`, chosen per site (and per course):

- **`coreai` is a selectable chat provider** ("Moodle AI (core_ai subsystem)"): `classes/provider/coreai_provider.php` routes chat through `\core_ai\manager::process_action(generate_text)` using the site's centrally-configured provider and key. Non-streamed (buffered to one chunk), history flattened to a single prompt, token usage captured for SOLA analytics.
- **`auto` is the shipped default chat provider.** It resolves at call time: a configured SOLA chat key routes to a direct provider; otherwise, if `\core_ai` is available with a configured provider, it routes to `coreai`; otherwise a direct provider (surfacing the usual "add a key" prompt). So a fresh install works out of the box either on a site that already set up Moodle AI (no SOLA key needed) or with a SOLA-managed key. An explicit provider choice always overrides.
- **Availability detection** (`coreai_provider::is_available()`) is version-defensive: it checks for the `\core_ai` classes plus a configured provider via the `{ai_providers}` table (Moodle 5.0+) or enabled `aiprovider` plugins (4.5). The backend self-test reports what `auto` currently resolves to.
- **Version-defensive response parsing.** `\core_ai`'s response-data key names shifted across 4.5 to 5.3; the adapter tries the known variants (`generatedcontent`/`content`/`response`/...) and guards accessor methods. Covered by `tests/coreai_provider_test.php`.

### Why native providers still exist (note for plugin-directory reviewers)

SOLA keeps its direct providers because `\core_ai` today lacks capabilities SOLA depends on: **SSE streaming**, **embeddings** (RAG), **reranking**, **realtime voice** (WebSocket), and provider-specific features (structured outputs, prompt caching). `\core_ai` is offered as an optional, first-class chat provider for institutions using centralized AI key management; it is not a bypass. As `\core_ai` gains these capabilities upstream, SOLA will progressively delegate more (see the deprecation path below).

### Open questions, resolved

- **Cost tracking:** works. `coreai_provider` reads prompt/completion tokens (with key fallbacks) from the response and feeds SOLA's analytics.
- **Per-course override:** works for selecting `coreai` vs a direct provider per course; steering `\core_ai` to a specific site provider remains a `\core_ai` site-level decision.

---

*The original design analysis below is retained as historical rationale and the forward-looking deprecation path.*

## Background

Moodle 4.5 introduced the `\core_ai` subsystem: a unified provider framework for AI integrations. Admins configure LLM connections once at **Site admin → AI**, and any AI plugin can call into those providers instead of managing its own keys and endpoints.

A community request (see [GitHub issue thread](https://github.com/saylordotorg/moodle-local_ai_course_assistant/issues)) asked whether SOLA should move to `\core_ai` to reduce administrative burden as institutions add more AI plugins.

## Assessment

`\core_ai` is the right long term direction. It is not a drop in switch for SOLA today. A dual mode path gets us there cleanly without regressing the student experience.

### What `\core_ai` gets right

- Centralized configuration: one place to set up OpenAI, Claude, Azure, etc. per site
- Centralized permissions and audit log
- Built in user consent UI
- Easier upgrade path for institutions running multiple AI plugins
- Reduces duplication as the Moodle AI plugin ecosystem grows

### Why SOLA cannot fully switch today

| Blocker | Detail |
|---|---|
| **No SSE streaming** | `\core_ai` is action based (`summarise_text`, `generate_text`, `explain_text`). Returns a single response object. SOLA's chat UX depends on token by token SSE streaming. |
| **No WebSocket / Realtime** | `\core_ai` has no concept of WebSocket sessions. OpenAI Realtime voice mode would stay direct regardless. |
| **Lost capabilities from v3.4.5** | Structured outputs (tool_use for Claude, response_format for OpenAI), prompt caching headers, adaptive thinking: all provider specific. The action abstraction does not expose them. |
| **No per course override pattern** | SOLA lets admins pick a different provider per course. Central to the LLM comparison pilot (DeepSeek vs Ollama vs Gemini). `\core_ai` is site scoped. |
| **Limited provider coverage** | Ships with OpenAI and Azure AI only. DeepSeek, Gemini, Ollama, Groq, Mistral, xAI, MiniMax, OpenRouter would each need a new `aiprovider_*` subplugin. That is 8 of our 11 providers. |

## The dual mode plan

Add `\core_ai` as a 12th provider option inside SOLA's existing provider abstraction. Do not remove any of the direct providers.

### Behaviour

- A new admin option **"Moodle AI Provider"** appears in the provider dropdown on the AI Provider & Models settings page.
- When selected, SOLA routes its action based calls (quiz generation, non streamed chat fallback, insights generation) through `\core_ai`.
- When the student opens the chat drawer, SOLA detects that streaming is not available through `\core_ai` and falls back gracefully: either a non streamed response, or a prompt to administrators asking them to select a direct provider for this course.
- Courses that need streaming, tool use, caching, or voice can stay on the direct providers by setting a per course override.

### Implementation sketch

```
classes/provider/
  base_provider.php
  claude_provider.php
  openai_provider.php
  gemini_provider.php
  deepseek_provider.php
  ollama_provider.php
  ...
  coreai_provider.php        <-- new in v3.5
```

The new `coreai_provider.php` extends `base_provider` and implements:

- `chat_completion()`: calls `\core_ai\manager::process_action()` with a `generate_text` action
- `chat_completion_stream()`: fallback to non streamed, emits the full response as a single chunk
- `supports_streaming()`: returns false (new method on base, defaults to true)
- No `thinking`, `response_schema`, or cache control options supported (silently ignored)

In `base_provider::create_from_config()`, add `'coreai' => coreai_provider::class` to the provider map.

In `settings.php`, add `'coreai' => 'Moodle AI Provider (core_ai subsystem)'` to the provider dropdown options.

In the UI, when a course is on the core_ai provider, the voice tab hides itself and the streaming typing animation swaps for a single spinner.

### Deprecation path

We do not deprecate the direct providers. They stay the primary path until `\core_ai` gains:

1. SSE streaming support
2. Provider specific feature extensibility (structured outputs, cache control, thinking budgets)
3. Broader provider coverage (at minimum DeepSeek and Gemini, since those drive our LLM pilot)
4. Per course or per context scoping

When all four land upstream, we can make `\core_ai` the default and treat direct providers as a legacy fallback. Realistic timeline: Moodle 5.1 to 5.3.

## Open questions

1. **Admin UX when core_ai is selected but streaming is needed.** Show a warning at config time? Auto fall back per request? Currently leaning: warn on save, auto fall back per request with an audit log entry.

2. **Quiz generation parity.** `\core_ai` may or may not support the `json_schema` response format that v3.4.5 now uses for quiz structured output. If it does not, we fall back to the old `<quiz>` regex parse, which works fine but loses the schema validation guarantee.

3. **Per course override semantics.** Can a course override "use core_ai with a specific provider selection" even though `\core_ai` itself is site scoped? The answer depends on whether `\core_ai\manager::process_action()` accepts a provider hint. If yes, our per course override just maps to that hint. If no, per course override only selects between "core_ai" vs "direct provider X".

4. **Cost tracking.** SOLA's analytics dashboard tracks token usage per provider, per model. `\core_ai` may or may not expose the same data. Need to investigate.

## Effort and schedule

- ~1 week development: new provider class, admin wiring, UI gracefully degrading for non streaming mode, tests against a Moodle 5.0 install with the OpenAI core provider configured
- Ongoing: track `\core_ai` upstream changes, pick up new capabilities as they land, re evaluate deprecation timeline annually

No hard delivery date. This sits behind the LLM comparison pilot and the talking avatar feature.

## Related

- [Moodle 4.5 AI subsystem announcement](https://docs.moodle.org/405/en/AI)
- SOLA provider abstraction: `classes/provider/base_provider.php`
- Current per course override: `classes/course_config_manager.php`

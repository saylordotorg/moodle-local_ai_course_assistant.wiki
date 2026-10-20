# Architecture

## Overview

The AI Course Assistant is a Moodle local plugin (`local_ai_course_assistant`) that injects a chat widget into course pages via Moodle's hook system. The frontend is built with Moodle's AMD module system (RequireJS), and the backend uses Moodle's web services framework plus a custom SSE endpoint.

### CDN Mode (Optional)

When a CDN URL is configured, the plugin serves its frontend from an external CDN instead of Moodle's filesystem. This splits the plugin into:

- **Shell** (in Moodle, changes rarely): PHP backend, DB schema, settings, templates, lang files
- **Frontend** (on CDN, updates instantly): bundled JS (`sola.min.js`) + CSS (`sola.min.css`)

The CDN bundle includes a mini AMD loader that resolves all internal module dependencies and provides shims for `core/ajax` (replaced with `fetch()` to `/lib/ajax/service.php`) and `core/str` (replaced with pre-loaded i18n strings injected as `window.SOLA_I18N` in the template).

## Request Flow

```
Browser → chat.js → sse_client.js → sse.php → AI Provider API
                                         ↓
                                   context_builder.php (system prompt)
                                   course_config_manager.php (per course config)
                                   RAG chunks (if enabled)
```

## Key Files

### PHP Backend

| File | Purpose |
|------|---------|
| `classes/hook_callbacks.php` | Injects widget into course pages; builds template data |
| `classes/context_builder.php` | Builds AI system prompt with personalization, multilingual instructions, SOLA_NEXT tags, prereq-gap injection |
| `classes/course_config_manager.php` | Per course AI configuration (overrides global settings) |
| `classes/analytics.php` | Usage analytics and provider comparison |
| `classes/instructor_analytics.php` | Per-course aggregate metrics for the instructor dashboard and weekly digest |
| `classes/objective_manager.php` | Mastery objectives + prerequisites + attempt rollups |
| `classes/flashcard_manager.php` | SM-2 lite spaced-repetition scheduler |
| `classes/spend_guard.php` | Period-aligned cost caps with failover chain |
| `classes/llm_optimizer.php` | Composite cost-and-quality provider ranking |
| `classes/branding.php` | White-label runtime values (display name, short name, institution) |
| `classes/security.php` | CSP + hardened response headers; SSRF validator |
| `classes/audit_logger.php` | SOC2 action audit trail |
| `classes/anonymizer.php` | Real-name redaction for analytics surfaces |
| `classes/plugin_updater.php` | Self update mechanism (GitHub releases) |
| `classes/integrity_checker.php` | 10 automated health checks |
| `classes/survey_manager.php` | Survey CRUD, frequency checking, results aggregation |
| `sse.php` | SSE streaming endpoint; connects to AI provider |
| `tts.php` | OpenAI TTS proxy endpoint |
| `settings.php` | Global admin settings page |
| `course_settings.php` | Per course settings page |
| `starter_settings.php` | Conversation starter configuration |
| `update_admin.php` | Plugin update admin page |
| `integrity_admin.php` | Integrity monitoring admin page |
| `rag_admin.php` | RAG index admin page |
| `survey_admin.php` | Survey question editor page |
| `objectives_admin.php` | Per-course objectives + prerequisites editor |
| `instructor_dashboard.php` | Per-course aggregate metrics for instructors |
| `flashcards.php` | Learner-facing spaced-repetition review |
| `essay_feedback.php` | Learner-facing essay scoring against a rubric |
| `sandbox.php` | Learner-facing in-browser Python runtime (Pyodide) |
| `consent.php` | First-run consent banner endpoint |
| `privacy.php` | Canonical learner-facing privacy notice |
| `admin_user_data.php` | Admin learner-data export and purge |
| `vendor_dpa.php` | Provider DPA status table |

### JavaScript (AMD Modules)

| File | Purpose |
|------|---------|
| `amd/src/chat.js` | Main chat controller; event binding; quiz/STT/voice routing; SOLA_NEXT parsing |
| `amd/src/ui.js` | DOM manipulation; widget state; drag; expand; SVG avatar; settings panel; suggestions |
| `amd/src/quiz.js` | Quiz setup panel + interactive question cards + summary |
| `amd/src/speech.js` | STT/TTS; voice quality scoring; language detection; 46 language starter labels |
| `amd/src/realtime.js` | OpenAI Realtime WebSocket; mic capture; PCM16 playback; ELL mode |
| `amd/src/repository.js` | Moodle web service calls |
| `amd/src/sse_client.js` | SSE streaming client |
| `amd/src/markdown.js` | Markdown rendering for AI responses |
| `amd/src/audio_player.js` | Audio playback utilities |

### Web Service Endpoints

See [Web Services API](Web-Services-API) for the complete list.

### Templates

| File | Purpose |
|------|---------|
| `templates/chat_widget.mustache` | Main widget HTML |
| `templates/chat_message.mustache` | Individual message component |
| `templates/user_settings.mustache` | In drawer settings panel |
| `templates/analytics_dashboard.mustache` | Usage analytics UI |
| `templates/token_analytics.mustache` | Token cost breakdown |
| `templates/mobile_chat.mustache` | Moodle mobile app interface |

### Scheduled Tasks

| Task | Schedule | Purpose |
|------|----------|---------|
| `send_reminders` | Daily 08:00 | Study plan reminder delivery (email, WhatsApp) |
| `send_inactivity_reminders` | Daily 09:00 | Nudge inactive students |
| `index_course_content` | Daily 02:00 | RAG content indexing |
| `run_integrity_checks` | Daily 03:00 | 10 automated health checks |
| `audit_cleanup` | Daily 04:30 | Purge `audit` rows older than `audit_retention_days` (default 365). 0 disables. |
| `conversation_retention` | Daily 04:45 | Purge conversation + message rows older than `conversation_retention_days` (default 730). 0 disables. |
| `run_meta_ai_query` | Daily 06:00 | Cron-scheduled Learning Radar queries. |
| `instructor_weekly_digest` | Mondays 09:00 | Per-course 7-day aggregate email to anyone with `viewanalytics` (per-course opt-in). |
| `learner_weekly_digest` | Mondays 09:15 | Per-learner mastery digest. Iterates `(userid, courseid)` pairs where the learner has the digest opt-in preference set; sends personalized weakest-objectives email. v3.9.34. |

## External dependencies

- **`cdn/shims/config.js`** (v3.9.29) — re-exports `window.M.cfg.sesskey` and `window.M.cfg.wwwroot` under the same default-export shape as Moodle core's `core/config` module. Required by the CDN mini-AMD loader because `repository.js` does `define(['core/ajax', 'core/config'], …)` to build the file-upload URL.
- **`course_settings.php` form structure** (rewritten in v3.9.31) — single outer `<form>` containing every per-course setting (provider, API key, Bootstrap switches, all six v3.9.20+ pedagogy toggles). Saving is one Save Changes submission. Earlier versions used six inner `<form>` blocks for the pedagogy toggles, which auto-closed the outer form by HTML parsing rules and orphaned the bottom Save Changes button. A small inline script binds a `pointerdown` listener to every toggle to suppress the native click event entirely — works around `block_smartedu`'s capture-phase document click handler that intercepts label clicks. v3.9.33 migrated the four older Bootstrap switches (`sola_course_enabled`, `enabled`, `rag_course_enabled`, `english_lock`) to the same `aica-toggle` pattern so they share the smartedu-bypass and look consistent.
- **`classes/task/learner_weekly_digest.php`** (v3.9.34) — opt-in-only weekly mastery digest task. Reads user_preferences with `name LIKE 'local_ai_course_assistant_digest_optin_%' AND value = '1'` to enumerate opted-in (learner, course) pairs in one query, then per-pair verifies mastery is still enabled, computes `objective_manager::get_weak_objectives(userid, courseid, 3)`, and calls `email_to_user` with a text + HTML body. Empty-state silent skip — never spam.
- **`classes/external/set_digest_optin.php`** (v3.9.34) — records the per-course digest opt-in user preference. Capability-gated on `local/ai_course_assistant:use`.
- **`classes/hook_callbacks.php::digest_optin_state`** (v3.9.34) — tri-state helper returning `'unset'` / `'opted_in'` / `'declined'` / `''` for whether to render the soft opt-in chip in the chat starters area.
- **Adaptive quiz mode** (`classes/external/generate_quiz.php`, v3.9.33) — new `__adaptive__` topic value that pulls the learner's three weakest objectives and biases the LLM prompt to focus questions on them. Falls back to AI-guided silently when mastery is off or no weak data exists.
- **`focus-next` builtin starter** (`classes/starter_manager.php`, v3.9.33) — conditional flag `'mastery'` so it only renders when mastery is enabled AND at least one objective exists on the course. `get_global_starters()` merges new builtin defaults into previously-saved global configs so installs that customized starters before v3.9.33 still pick up `focus-next` automatically.
- **Cloudflare Worker xAI Realtime proxy** (optional, only if Grok voice is enabled). Source: `services/xai_rt_proxy/worker.js`. Moodle mints a short-lived HS256 JWT per voice / nonce (no learner or course id since 7.12.2); the Worker validates the JWT and opens the upstream WebSocket to `api.x.ai` with the master xAI key from its own secret store. Master key never reaches the browser. Deployed via `wrangler deploy`. OpenAI Realtime voice does not use the Worker — it uses ephemeral client secrets directly from OpenAI.

## Analytics Dashboard (AJAX Pattern)

The analytics dashboard uses a tabbed interface where each tab loads its data on demand via Moodle web service AJAX calls. This avoids loading all analytics data upfront, keeping page load fast even for large deployments. Chart.js renders all visualizations (line, bar, doughnut, pie, grouped bar charts). Each tab has a CSV export button that fetches the same web service data and triggers a client-side download. The 9 analytics web service endpoints are listed in [Web Services API](Web-Services-API).

## SOLA_NEXT Chips

The AI system prompt instructs the model to emit suggestion chips in a special tag format:

```
[SOLA_NEXT]chip1||chip2||chip3||chip4[/SOLA_NEXT]
```

`chat.js` strips this tag from the displayed response and passes the chips to `UI.showSuggestions()`. The tags are never visible to students.

## Widget Injection

`hook_callbacks.php` hooks into Moodle's page rendering. When a user with the `local/ai_course_assistant:use` capability views a course page, it:

1. Checks if the plugin is enabled (globally and for this course)
2. Builds template data (user info, course context, capabilities, config)
3. Renders `chat_widget.mustache` and injects it into the page footer
4. Loads the `chat.js` AMD module

## Capabilities

| Capability | Type | Default Roles |
|------------|------|---------------|
| `local/ai_course_assistant:use` | Read | Student, Teacher, Manager |
| `local/ai_course_assistant:viewanalytics` | Read | Teacher, Manager |
| `local/ai_course_assistant:manage` | Write | Teacher, Manager |

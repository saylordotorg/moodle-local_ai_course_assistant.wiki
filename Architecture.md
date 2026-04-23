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
| `classes/context_builder.php` | Builds AI system prompt with personalization, multilingual instructions, SOLA_NEXT tags |
| `classes/course_config_manager.php` | Per course AI configuration (overrides global settings) |
| `classes/analytics.php` | Usage analytics and provider comparison |
| `classes/plugin_updater.php` | Self update mechanism (GitHub releases) |
| `classes/integrity_checker.php` | 10 automated health checks |
| `sse.php` | SSE streaming endpoint; connects to AI provider |
| `tts.php` | OpenAI TTS proxy endpoint |
| `settings.php` | Global admin settings page |
| `course_settings.php` | Per course settings page |
| `starter_settings.php` | Conversation starter configuration |
| `update_admin.php` | Plugin update admin page |
| `integrity_admin.php` | Integrity monitoring admin page |
| `rag_admin.php` | RAG index admin page |
| `survey_admin.php` | Survey question editor page |
| `classes/survey_manager.php` | Survey CRUD, frequency checking, results aggregation |

### JavaScript (AMD Modules)

| File | Purpose |
|------|---------|
| `amd/src/chat.js` | Main chat controller; event binding; quiz/STT/voice routing; SOLA_NEXT parsing |
| `amd/src/ui.js` | DOM manipulation; widget state; drag; expand; SVG avatar; settings panel; suggestions |
| `amd/src/quiz.js` | Quiz setup panel + interactive question cards + summary |
| `amd/src/speech.js` | STT/TTS; voice quality scoring; language detection; 43 language starter labels |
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
| `send_reminders` | Every 15 minutes | Study plan reminder delivery (email, WhatsApp) |
| `send_inactivity_reminders` | Daily | Nudge inactive students |
| `index_course_content` | Daily | RAG content indexing |
| `run_integrity_checks` | Daily 3 AM | Automated health checks |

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

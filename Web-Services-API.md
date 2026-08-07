# Web Services API

The plugin exposes 30 external web service functions through Moodle's web services framework. All are defined in `classes/external/` and registered in `db/services.php`.

## Endpoints

### Chat

| Function | Description |
|----------|-------------|
| `send_message` | Send a chat message and receive an AI response (non streaming, used by mobile app) |
| `get_history` | Retrieve conversation history for a user in a course |
| `clear_history` | Clear conversation history |
| `dismiss_intro` | Dismiss the introductory/onboarding screen |

### Quiz

| Function | Description |
|----------|-------------|
| `generate_quiz` | Generate practice quiz questions (AI guided topic selection or manual topic entry) |

### Study Planning

| Function | Description |
|----------|-------------|
| `get_study_plan` | Fetch a student's study plan for a course |
| `update_study_plan` | Create or update a study plan |
| `get_reminder_preferences` | Get email/WhatsApp reminder settings |
| `update_reminder_preferences` | Update reminder delivery preferences |
| `email_study_notes` | Email session notes/summary to the student |

### Configuration

| Function | Description |
|----------|-------------|
| `get_config` | Fetch plugin configuration for a specific course |

### User Preferences

| Function | Description |
|----------|-------------|
| `save_avatar_preference` | Save selected avatar to Moodle user preferences |
| `submit_feedback` | Submit user feedback (1 to 5 stars, comment, device info) |

### Survey

| Function | Description |
|----------|-------------|
| `get_survey` | Fetch the active survey definition for a course (questions, types, options) |
| `submit_survey_response` | Submit a student's answers to a survey |

### Usability Testing

| Function | Description |
|----------|-------------|
| `get_usertesting` | Fetch the active usability testing task set for a course |
| `submit_usertesting_response` | Submit a tester's response to a task (rating, choice, or text) |

### Analytics (Admin)

| Function | Description |
|----------|-------------|
| `generate_insights` | Send aggregated feedback, survey, and usability testing data to AI for analysis (admin only) |

### Analytics Dashboard

| Function | Description |
|----------|-------------|
| `get_analytics_overall` | Fetch overall usage data (messages, sessions, active users over time) for the Overall Usage tab |
| `get_analytics_by_course` | Fetch per-course usage breakdown with totals and trends |
| `get_analytics_comparison` | Compare completion rates, grades, and time to completion between AI users and non-users |
| `get_analytics_by_unit` | Fetch usage data broken down by course section/unit with progression tracking |
| `get_analytics_usage_types` | Fetch interaction type distribution (chat, voice, quiz, practice) |
| `get_analytics_themes` | Fetch extracted keywords/concepts with category tags and frequency data |
| `get_analytics_feedback` | Fetch per-message ratings, hallucination flags, and messages-to-resolution metrics |
| `rate_message` | Submit a thumbs up/down rating for a specific AI message, with optional hallucination flag |
| `export_analytics_csv` | Generate and return CSV data for any analytics tab (accepts tab identifier parameter) |

### Voice

| Function | Description |
|----------|-------------|
| `get_realtime_token` | Fetch an OpenAI Realtime ephemeral token for WebSocket voice mode |

## Mobile App Services

Four functions are flagged for `MOODLE_OFFICIAL_MOBILE_SERVICE`, making them available to the Moodle mobile app:

- `send_message`
- `get_history`
- `clear_history`
- `get_config`

## Non Web Service Endpoints

These endpoints use direct HTTP rather than Moodle's web services framework:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `sse.php` | GET | SSE streaming chat endpoint (main text chat) |
| `tts.php` | POST | OpenAI TTS proxy (returns audio) |
| `redash_export.php` | GET | Redash analytics export, JSON, API key auth (see below) |

## Redash Analytics Export

`GET /local/ai_course_assistant/redash_export.php`

JSON export of usage analytics, feedback, survey responses, token costs, and Learning Radar data for external analytics platforms such as Redash. This endpoint is server to server and is not meant to be read from a browser: an `Access-Control-Allow-Origin` header is emitted only when an admin has configured `redash_allowed_origin`, and never as a wildcard. Only `GET` is served (an `OPTIONS` preflight returns 204, any other method returns 405).

### Authentication

A shared API key held in the `redash_api_key` plugin setting. Prefer the header form, which web servers do not log by default:

```
Authorization: Bearer <key>
```

The `?apikey=<key>` query parameter is still accepted for backward compatibility with existing Redash data sources. The header takes precedence when both are supplied.

| Condition | Status |
|-----------|--------|
| `redash_api_key` not set (endpoint disabled) | 403 |
| Key missing or not matching | 401 |
| `sections` names only unknown sections | 400 |
| `anonymize=0` without `redash_allow_deanonymized` | 403 |
| Method other than `GET` or `OPTIONS` | 405 |

The unset-setting check runs before the key comparison, so an unconfigured site returns 403 regardless of what key the caller sends.

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `courseid` | `0` | A single course id, or `0` for all courses |
| `since` | configured lookback window | Unix timestamp lower bound. Absent means the window set in `redash_export_window_days` (default 90 days). An explicit `since=0` means all time, so a deliberate backfill is still possible |
| `sections` | all sections | Comma separated allow-list of sections to build. Absent, or the literal `all`, returns everything |
| `anonymize` | `1` | `1` pseudonymizes learners. `0` requires the `redash_allow_deanonymized` setting and is audit logged |

### Breaking changes in 6.9.5

Two defaults changed, so an existing Redash data source can return less than it used to:

- An absent `since` no longer means all time. It now means the configured lookback window (`redash_export_window_days`, default 90 days). Setting that value to `0` restores the old all-time default site wide, and passing `since=0` restores it per request.
- `anonymize=0` now returns 403 unless an admin has enabled `redash_allow_deanonymized`. The endpoint authenticates by shared key rather than by a logged-in admin, so the key alone must not be enough to de-anonymize a payload. Permitted de-anonymized requests are audit logged with the requesting IP.

### Sections

| Section | Contents |
|---------|----------|
| `courses` | One row per course: `courseid`, `coursename`, `overview`, `daily_usage`, `common_prompts`, `provider_comparison` |
| `student_usage` | Per learner rows (message count, last active), nested inside each course row |
| `hotspots` | Per activity hotspot rows, nested inside each course row |
| `feedback` | Star rating plus free text comment rows |
| `token_costs` | Token and cost totals aggregated by model and category |
| `survey_responses` | One row per answered survey question |
| `meta_ai` | Learning Radar stats summary plus a raw transcript excerpt |
| `learning_radar_queries` | Learning Radar query and response pairs with provider, model, and token counts |

Unselected sections are not merely omitted from the output: they are never queried, so the database work is skipped as well.

A `sections` value naming only unrecognised names returns 400 with the offending names under `unknown_sections` and the full list under `valid_sections`. This is deliberate rather than a fallback to the full payload, so a typo such as `tokencosts` cannot silently widen what is exported. Unknown names mixed in with at least one valid name are ignored.

Two further behaviours are worth knowing before composing a `sections` value:

- `student_usage` and `hotspots` are nested inside each course row and have no top-level key. They are also built during the course walk, so they only appear when `courses` is requested as well (for example `sections=courses,student_usage`).
- `learning_radar_queries` is site wide and ignores `courseid`. It honours `since` only.
- `daily_usage` inside a course row is always the last 30 days, independent of `since`.

### Response envelope

Every response carries the following fields, followed by one key per requested top-level section:

| Field | Description |
|-------|-------------|
| `generated_at` | ISO 8601 generation time |
| `plugin_version` | Plugin release string, for example `6.9.5` |
| `anonymized` | Boolean, whether learners are pseudonymized |
| `sections` | The allow-list as applied, in canonical order |
| `since` | The `since` timestamp as applied, after the window default was resolved |

The echoed `sections` and `since` exist so a consumer can assert that the endpoint honoured its request. A site still running a pre-6.9.5 build ignores the `sections` parameter and returns everything, and comparing the echoed values against what was asked for is how that is detected, rather than silently receiving raw transcript text the caller did not ask for.

### Identity fields

As of 6.9.5 one helper defines learner identity for every section, so the key name alone tells you what you have: `user_ref` always means a pseudonym, and `userid` always means a real Moodle id.

| Section | Before 6.9.5 | 6.9.5 |
|---------|--------------|-------|
| `student_usage` | Real `userid` emitted alongside the pseudonym even when anonymized, which defeats the pseudonym | `user_ref` only when anonymized |
| `learning_radar_queries` | Raw `userid` emitted unconditionally, whatever the `anonymize` flag said | `user_ref` when anonymized |
| `survey_responses` | Raw id placed under the key `user_ref` when not anonymizing | Raw id under `userid`, pseudonym under `user_ref` |
| `feedback` | Already gated | Unchanged: pseudonym plus rating and comment; the fingerprinting fields (`browser`, `os`, `device`, `screen_size`, `user_agent`, `page_url`) appear only when not anonymizing |

Under `anonymize=0`, `student_usage` additionally carries `firstname` and `lastname`.

### token_costs

Rows are grouped by model and by a new `category` column, whose value is `chat`, `embedding`, or `rerank`.

- Background RAG spend (embedding and rerank rows) is booked against the site course, so it appears in a whole-site export (`courseid=0`) and not in a per-course one. A per-course total is therefore legitimately smaller than the site total for the same window.
- `estimated_cost_usd` is `null` for any model absent from the rate card. Null means the cost is unknown, not zero.

### Sensitive sections

Two sections carry raw learner or admin text and should be requested only when they are actually needed:

- `meta_ai` includes a `transcript_excerpt` of up to 50,000 characters of raw learner conversation.
- `learning_radar_queries` includes the full `query` and `response` bodies of every Learning Radar run, ad hoc and scheduled.

Because an absent `sections` parameter returns everything, a dashboard that only needs usage, feedback, and cost should name what it wants:

```
sections=courses,feedback,token_costs
```

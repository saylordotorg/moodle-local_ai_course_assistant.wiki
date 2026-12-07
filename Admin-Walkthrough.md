# Admin Walkthrough

Step-by-step reference for a site admin standing up SOLA from a fresh install, configuring each subsystem, and verifying the end-to-end path. Assumes Moodle 4.5 or newer and a current SOLA release (reviewed against 8.4.2, December 2026). Start with [Installation](Installation); this page goes deeper on each subsystem.

Related wiki pages: [Installation](Installation), [Admin Settings](Admin-Settings), [Features](Features), [Architecture](Architecture), [Integrity Monitoring](Integrity-Monitoring).

---

## 1. Pre-flight

| Check | Where | Expected |
|---|---|---|
| Plugin installed | Site admin → Plugins → Plugins overview | `local_ai_course_assistant` listed, version matches `version.php` |
| DB upgrade complete | Site admin → Notifications | No pending upgrade steps |
| Capability `local/ai_course_assistant:use` defined | Site admin → Users → Permissions → Define roles | Present on Student, Teacher, Manager |
| Scheduled tasks registered | Site admin → Server → Scheduled tasks | Tasks listed under `local_ai_course_assistant` (26 at 8.4.2) |
| Cron running | `php admin/cli/cron.php` | Exit 0; scheduled tasks have recent run timestamps |

Command line verification:

```bash
php admin/cli/cfg.php --component=local_ai_course_assistant --name=enabled
php admin/cli/scheduled_task.php --list | grep local_ai_course_assistant
```

---

## 2. First-time configuration

Site admin → Plugins → Local plugins → AI Course Assistant.

| Step | Setting | Notes |
|---|---|---|
| 1 | `enabled` | Set to 1 globally; per-course enablement is governed separately. |
| 2 | `provider` | Primary LLM driver. Default `auto` (uses a configured SOLA key, else the Moodle `core_ai` subsystem if available, else a direct provider). Explicit options: `openai`, `claude`, `gemini`, `mistral`, `deepseek`, `xai`, `minimax`, `openrouter`, `together`, `ollama`, `coreai`, `custom` (any OpenAI-compatible endpoint). |
| 3 | `apikey` | The default provider's API key. Since v7.9.0 there is no API Key field on the settings page: this value is an automatic copy of the default provider's key from the Providers and keys table, kept in step whenever the default provider, its model, the base URL or the table changes. It is encrypted at rest (v7.7.3, see [Keys and backups](#keys-and-backups) below) and never shown on any settings page. With `auto` and no key, chat routes through Moodle `core_ai`. |
| 4 | `model` | Provider-specific model identifier (e.g. `gemini-2.5-flash`, `gpt-4o-mini`, `claude-sonnet-5-5`). |
| 5 | `apibaseurl` | Override for self-hosted or compatible endpoints. Leave empty for provider defaults. |
| 6 | `default_course_mode` | `per_course` (opt-in, recommended for new installs) or `all` (opt-out, legacy). |

Verify via:

```bash
php admin/cli/cfg.php --component=local_ai_course_assistant --name=provider
```

### Keys and backups

Since v7.7.3 every provider key and secret is encrypted at rest with Moodle's own encryption (`\core\encryption`). The site key that opens them lives in `moodledata/secret/key/`. The upgrade encrypts keys already stored, and its output says how many.

- Back up `moodledata/secret/key/` together with the database. A database restored without it can't decrypt the keys.
- A database copied onto another site, such as a staging refresh of production, can't read the original site's keys. The assistant treats them as unset there; enter that site's keys again.
- A key forced in `config.php` through `$CFG->forced_plugin_settings` keeps working and isn't touched.
- Keys in the Providers and keys table, the Voice providers table and the two anomaly-digest webhook URLs are encrypted since v7.9.0, and no settings page ever shows a key. The spend guard fallback list holds labels only, no keys.

To confirm a key is stored encrypted without printing it:

```bash
php admin/cli/cfg.php --component=local_ai_course_assistant --name=apikey | cut -c1-7
# sodium:
```

---

## 3. Enabling SOLA on a course

Per-course enablement is stored in the `local_ai_course_assistant_course_cfg` table and toggled from the admin Analytics page.

1. Navigate to `/local/ai_course_assistant/analytics.php`.
2. Locate the course row.
3. Click the SOLA enable toggle. Adds or updates a row in `local_ai_course_assistant_course_cfg`.
4. Course-level override for provider/model/temperature: edit in the same row via Course → Settings → AI Course Assistant.

Alternative bulk path: `admin/tool/uploadcourse` with a custom field mapping to `sola_enabled_course_{id}`.

---

## 4. Verifying the learner widget

Log in as a non-admin, non-teacher user enrolled in a course with SOLA enabled.

| Verify | Where | Expected |
|---|---|---|
| Side tab visible | Right edge of a course page, halfway down | Tab renders; default Display Mode is `drawer` |
| Consent banner | On first drawer open | Full-width overlay; button text reads "I understand, start {`short_name`}" |
| Banner dismissal persists | Reload page | Banner stays gone; check `mdl_user_preferences` for `aica_sola_consent_given` with a unix timestamp |
| Streaming response | Send any message | SSE connection to `/local/ai_course_assistant/sse.php`; tokens arrive progressively |
| TTS latency | Click speaker icon on an assistant message | Time-to-first-audio 1 to 3 seconds; re-click is instant (bounded AudioBuffer cache in `amd/src/chat.js`) |
| Widget sanitizer | Send a message containing `[click](javascript:alert(1))` | Rendered link points to `about:blank`; `amd/src/markdown.js::sanitize()` runs on every response |

If the tab does not render, check `hook_callbacks::do_inject_chat_widget()` exit conditions: plugin disabled, wrong context level, `admin` pagelayout, SITEID course, missing capability, per-course disabled, edit mode active, or excluded category.

---

## 5. Privacy and consent

| Surface | File / URL | Purpose |
|---|---|---|
| Learner-facing privacy notice | `/local/ai_course_assistant/privacy.php` | Canonical notice, driven by the branding helper |
| Admin-editable override | `privacy_notice_override` config (HTML editor) | If populated, replaces the default notice via `format_text()` with `FORMAT_HTML` |
| Consent endpoint | `/local/ai_course_assistant/consent.php` | Records the `aica_sola_consent_given` user preference |
| Consent banner markup | `templates/chat_widget.mustache` | Gated on `{{^consentgiven}}` |

White-label config keys:

```
display_name              full product name
short_name                short product name (used in page titles, filenames)
institution_name          full institution name
institution_short_name    short institution name
dpo_email                 Data Protection Officer email (surfaced on privacy.php)
privacy_external_url      institution privacy page URL (surfaced on privacy.php)
```

Centralized in `classes/branding.php`; defaults preserve Saylor branding.

---

## 6. Data subject rights

Three paths — learner self-service, admin one-click, and Moodle Privacy API.

### Learner self-service

- `/local/ai_course_assistant/settings_user.php`
- Actions: view usage stats, download all data as JSON, delete per course, delete all.
- Every download or delete writes to `local_ai_course_assistant_audit`.

### Admin one-click

- `/local/ai_course_assistant/admin_user_data.php` (requires `moodle/site:config`).
- Look up by Moodle user ID, preview row counts across 11 SOLA tables, export as JSON, or purge with two-step confirmation.
- Audit row written on every action with `userid` = admin, `details.target_userid` = learner.

### Moodle Privacy API

- Site admin → Users → Privacy and policies → Data requests.
- Plugin implements `\core_privacy\local\metadata\provider`, `\core_privacy\local\request\plugin\provider`, `\core_privacy\local\request\core_userlist_provider` and (since 7.12.2) `\core_privacy\local\request\user_preference_provider` via `classes/privacy/provider.php`. Every external destination that can receive learner data is declared in the metadata, including Soapbox storage, WhatsApp delivery, the widget CDN, browser speech recognition and the usability-testing form; a test scans the code so a new outbound call fails the build until it is declared.

### Cascade on user deletion

`db/hooks.php` registers a `\core\hook\user\deleted` callback. When an admin hard-deletes a Moodle user, `conversation_manager::delete_user_data()` runs and the Privacy API is invoked for the plugin in the same transaction. Verification query:

```sql
SELECT COUNT(*) FROM mdl_local_ai_course_assistant_msgs m
JOIN mdl_local_ai_course_assistant_convs c ON c.id = m.conversationid
WHERE c.userid = :deleted_user_id;
-- Expect 0 after user delete.
```

---

## 7. Analytics and Learning Radar

URL: `/local/ai_course_assistant/analytics.php`.

| Feature | Location on page | Behavior |
|---|---|---|
| Metric chips | Top row | Click opens a templated Learning Radar query |
| Learning Radar chat | Main panel | Natural language questions against aggregated analytics |
| Show real names | Top bar toggle | Reveals learner identities; writes `admin_reveal_learner_identities` audit row |
| Course table | Below chat | Per-course SOLA enable, user-testing override, and link to per-course analytics |

Audit trail query:

```sql
SELECT userid, action, courseid, timecreated
FROM mdl_local_ai_course_assistant_audit
WHERE action = 'admin_reveal_learner_identities'
ORDER BY timecreated DESC LIMIT 20;
```

---

## 8. Token Cost, Spend Guard, LLM Optimizer

URL: `/local/ai_course_assistant/token_analytics.php`.

| Panel | Source | Notes |
|---|---|---|
| Spend status | `classes/spend_guard.php::check()` | Color-coded progress bars per capability (Chat, Voice, RAG, Analytics) |
| LLM Optimizer | `classes/llm_optimizer.php::recommend()` | Composite cost + quality score; projected monthly spend with confidence tier |
| Cost by Category | Aggregated `interaction_type` grouping | CASE expression on the msgs table |

Spend Guard config keys: `spend_cap_site`, `spend_cap_chat`, `spend_cap_voice`, `spend_cap_rag`, `spend_cap_analytics`, `spend_period`, `spend_failover_chain`, `spend_notify_emails`.

Failover chain syntax (one line per `capability:label`):

```
chat:mistral-free
voice:openai-tts-1
```

Labels resolve against the Providers and keys table (chat, analytics) or the Voice providers table (voice).

---

## 9. Vendor DPA posture

URL: `/local/ai_course_assistant/vendor_dpa.php`.

Data source: `classes/vendor_registry.php::DPA_STATUS`. Maintained by engineering; admins view only.

Columns: Provider label, Training opt-out (green/amber/red), DPA status (signed/available/negotiating/not_offered/not_applicable), Retention window, Tier ceiling, Vendor terms link.

Tier ceiling interpretation per the Saylor AI use policy:

| Tier | Meaning |
|---|---|
| 1 | Internal and employee use only |
| 2 | Learner-facing use permitted |
| 3 | Decision advisory with human in the loop |
| 4 | High-stakes automated decisions (prohibited by default) |

A driver with `tier_ok: 1` must not be the active provider on a learner-facing course until a signed DPA lands.

---

## 10. RAG

URL: `/local/ai_course_assistant/rag_admin.php`.

| Panel | Behavior |
|---|---|
| Stat cards | Courses indexed, total chunks, embedded, active |
| Per-course reindex | Calls `classes/content_indexer.php::index_course()` |
| Content sources | Shows extraction breakdown (pages, books, PDFs, DOCX, H5P, SCORM, iframe transcripts) |

RAG config keys: `rag_enabled`, `rag_embed_provider`, `rag_embed_model`, `rag_chunk_size`, `rag_topk`, `rag_content_cap`, `rag_scorm_enabled` (off by default).

Ingest sanitization: every chunk passes through `classes/security.php::sanitize_rag_chunk()` before DB insert. Prompt-injection markers (role delimiters, section markers, "ignore previous instructions") are replaced with `[redacted]`. Neutralization count is surfaced in the indexing stats.

---

## 11. Voice

### TTS / STT

- `/local/ai_course_assistant/tts.php` streams OpenAI or xAI TTS audio, rate-limited at 30 requests per 60 seconds per user.
- `/local/ai_course_assistant/transcribe.php` accepts audio uploads up to 25 MB of an allowlisted MIME type (`audio/webm`, `audio/ogg`, `audio/mp4`, `audio/mpeg`, `audio/wav`, `audio/flac`, `audio/aac`), rate-limited at 20 requests per 60 seconds per user.

Voice providers are stored pipe-delimited in `voice_providers`; active selection is per-capability via `voice_active_realtime`, `voice_active_tts`, `voice_active_stt`.

### OpenAI Realtime

Ephemeral client secret flow handled in `classes/external/get_realtime_token.php`. No proxy required.

### xAI Realtime (Cloudflare Worker proxy)

Worker source: `services/xai_rt_proxy/worker.js`. Deploy from operator laptop:

```bash
cd services/xai_rt_proxy
wrangler login
wrangler secret put XAI_API_KEY
wrangler secret put MOODLE_JWT_SECRET
wrangler deploy
```

`wrangler deploy` prints the Worker URL. Populate the Moodle side:

- `xai_proxy_url` = `wss://<worker>.workers.dev/rt` (or the custom route)
- `xai_proxy_jwt_secret` = the same value passed to `wrangler secret put MOODLE_JWT_SECRET`

Verification:

```bash
curl https://<worker>.workers.dev/health
# {"ok":true,"upstream":"wss://api.x.ai/v1/realtime"}
```

The master xAI API key never leaves the Worker. Moodle issues a short-lived HS256 JWT per session (claims `provider`, `voice`, `iat`, `nbf`, `exp`, `nonce`; since 7.12.2 it no longer carries the learner's user id or the course id), and the Worker validates and relays the WebSocket frames to `api.x.ai`.

---

## 12. Retention

Two daily scheduled tasks manage storage bounds.

| Task | Class | Schedule | Config key | Default |
|---|---|---|---|---|
| Audit cleanup | `\local_ai_course_assistant\task\audit_cleanup` | 04:30 daily | `audit_retention_days` | 365 |
| Conversation retention | `\local_ai_course_assistant\task\conversation_retention` | 04:45 daily | `conversation_retention_days` | 730 |

Set either config key to 0 to disable the corresponding sweeper.

Manual run:

```bash
php admin/cli/scheduled_task.php --execute='\local_ai_course_assistant\task\audit_cleanup'
php admin/cli/scheduled_task.php --execute='\local_ai_course_assistant\task\conversation_retention'
```

---

## 13. White-label rebrand

Rebranding is driven by seven config keys; no code edit required.

| Key | Surfaces |
|---|---|
| `display_name` | Widget header, privacy notice heading, page titles |
| `short_name` | Admin page titles, filenames (via `branding::filename_slug()`), tooltips |
| `institution_name` | Privacy notice text, consent banner |
| `institution_short_name` | Rendered where space is tight |
| `dpo_email` | Privacy notice Contact block (hidden if empty) |
| `privacy_external_url` | Privacy notice Contact block (hidden if empty) |
| `privacy_notice_override` | If set, replaces the default privacy notice with admin-authored HTML |

Download filenames resolve via `branding::filename_slug()`: the short name is lowercased, non-alphanumeric runs collapse to `-`, and the slug is used in JSON bundle filenames. Example: `short_name = "Saylor AI"` → `saylor-ai-data-{userid}-{yyyymmdd}.json`.

---

## 14. Troubleshooting

| Symptom | First check |
|---|---|
| Widget does not render | Capability `local/ai_course_assistant:use`, per-course enablement, edit mode off, not an excluded category |
| Streaming breaks | Reverse proxy buffering, `X-Accel-Buffering: no` header, zlib output compression disabled |
| TTS slow | Time to first audio should be 1 to 3 seconds; if longer, check `getOrCreateAudioContext()` in `amd/src/chat.js` and the OpenAI TTS response time |
| `429` on chat | Per-user SSE rate limit (20 per 60 seconds); tune in `classes/rate_limiter.php` |
| xAI voice silent | `xai_proxy_url` and `xai_proxy_jwt_secret` populated; Worker `/health` returns 200; JWT secret matches `MOODLE_JWT_SECRET` on the Worker |
| Learner cannot download own data | Session valid, `confirm_sesskey()` passes, check `mdl_local_ai_course_assistant_audit` for a `data_download_self` entry |
| Consent banner stuck on | User preference `aica_sola_consent_given` not set — check `/local/ai_course_assistant/consent.php` returned 200 |
| Scheduled tasks not firing | Cron running, `php admin/cli/scheduled_task.php --list`, check `mdl_task_scheduled` `nextruntime` |

### Diagnostic commands

```bash
# Jailbreak test suite (25 cases, ~3 minutes, consumes API credit)
php local/ai_course_assistant/admin/cli/jailbreak_test.php

# Smoke test a course
php local/ai_course_assistant/admin/cli/seed_demo_data.php --courseid=2

# Purge caches after a config change
php admin/cli/purge_caches.php

# Inspect the audit trail
mysql -e "SELECT action, COUNT(*) FROM mdl_local_ai_course_assistant_audit
          GROUP BY action ORDER BY 2 DESC;" moodle
```

### Log channels

- Moodle debug channel (`debugging()` calls) — most SOLA backend errors land here.
- `mdl_local_ai_course_assistant_audit` — security-relevant admin and learner events.
- Cloudflare Worker logs (`wrangler tail`) — Worker proxy events (auth rejects, upstream errors).

---

## 15. Further reading

- [Admin Settings](Admin-Settings) — every config key and what it does.
- [Features](Features) — end-user feature catalog, grouped by surface.
- [Architecture](Architecture) — file-by-file responsibility map.
- [Installation](Installation) — fresh install from a packaged release.
- [Integrity Monitoring](Integrity-Monitoring) — what the daily integrity task checks.
- [Changelog](Changelog) — release-by-release notes.

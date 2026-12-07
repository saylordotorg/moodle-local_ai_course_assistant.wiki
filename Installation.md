# Installation and Setup

This guide takes a Moodle administrator from an empty site to a working SOLA tutor. It was reviewed against release 8.4.2 (December 2026). For the full list of settings see [Admin Settings](Admin-Settings); for a longer tour of each subsystem see [Admin Walkthrough](Admin-Walkthrough); for which models to pick and what they cost see [LLM Recommendations and Cost Guide](LLM-Recommendations-and-Costs).

## 1. Requirements

| Item | Requirement |
|---|---|
| Moodle | 4.5 or later. `version.php` declares support for 4.5 to 5.3. CI runs 4.5, 5.0, 5.1 and 5.3 (5.2 is declared but not tested). |
| PHP | 8.1 or later. CI runs 8.1, 8.2 and 8.3. |
| Database | Whatever your Moodle uses. CI runs MySQL and PostgreSQL. |
| Cron | Moodle cron must run (every minute is the Moodle norm). The plugin registers 26 scheduled tasks for indexing, digests, retention, spend checks and price checks. Without cron, indexing, reminders and cleanup do nothing. |
| Outbound HTTPS | The web server must reach your AI provider (for example `api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`). A self-hosted model needs a route to its host instead. |
| AI provider key | At least one. Optional: a second provider for failover, and an embedding key if you use retrieval (see step 5). |
| Disk | The plugin zip is about 10 MB. Keep `moodledata/secret/key/` in your backups (see section 6). |

Moodle hosted by a managed provider: you may not be able to upload plugins, run CLI commands or change files yourself. In that case ask the host to install the zip and run the upgrade, and plan on settings-only changes after that.

## 2. Get the plugin

1. Open [GitHub Releases](https://github.com/saylordotorg/moodle-local_ai_course_assistant/releases) and download `ai_course_assistant.zip` from the latest release (8.4.2 at the time of this review).
2. Use the release zip rather than a "Download ZIP" of the repository, so the folder is named correctly for Moodle.

## 3. Install

**Through the Moodle admin pages**

1. Site administration, Plugins, Install plugins.
2. Upload `ai_course_assistant.zip`. Moodle shows the plugin type as *Local plugin* and the name `local_ai_course_assistant`.
3. Follow the prompts and complete the database upgrade when asked (Site administration, Notifications).

**Through the command line**

```bash
# the folder must be named ai_course_assistant, inside Moodle's local/ directory
unzip ai_course_assistant.zip -d /path/to/moodle/local/
php /path/to/moodle/admin/cli/upgrade.php --non-interactive
php /path/to/moodle/admin/cli/purge_caches.php
```

After either route, purge caches. A browser that kept the old JavaScript will show a broken or old widget until you do.

## 4. Check the install

Before configuring anything, confirm the basics.

| Check | Where | Expected |
|---|---|---|
| Plugin listed | Site administration, Plugins, Plugins overview | `local_ai_course_assistant`, version matches the release |
| Upgrade finished | Site administration, Notifications | No pending steps |
| Scheduled tasks present | Site administration, Server, Scheduled tasks | Tasks listed under `local_ai_course_assistant`, with recent run times once cron has run |
| Capability defined | Site administration, Users, Permissions, Define roles | `local/ai_course_assistant:use` present for students and teachers |

```bash
php admin/cli/scheduled_task.php --list | grep local_ai_course_assistant
```

## 5. First configuration

All settings live under **Site administration, Plugins, Local plugins, AI Course Assistant**. That is a hub with one page per task. Bookmark it: `https://<your-moodle-site>/admin/category.php?category=local_ai_course_assistant`.

**Change settings from the individual pages, not the hub's combined form.** The hub URL itself shows about 130 settings in one form, and saving it rewrites all of them. Use the page links under AI Course Assistant. Each page saves only its own fields, and every save ends with a notice listing what changed.

Do these in order:

1. **Models and keys, Providers and keys table.** Add a row for your provider and paste its API key. Keys are encrypted at rest and never shown again, only their last four characters.
2. **Models and keys, Provider and Model.** Choose the default provider and model. The default value `auto` uses a SOLA key if one exists, then Moodle's own `core_ai` subsystem, then a direct provider. Supported providers: Claude (Anthropic), OpenAI, Gemini (Google), Mistral, DeepSeek, xAI, MiniMax, OpenRouter, Together, Ollama (self-hosted), Moodle `core_ai`, and any OpenAI-compatible endpoint (Custom). For model choice and prices see the [LLM Recommendations and Cost Guide](LLM-Recommendations-and-Costs).
3. **Essentials, Enable.** Switch SOLA on, and set the default course mode. `per_course` (a teacher or admin switches SOLA on for each course) is the safer start for a new site; `all` turns it on everywhere.
4. **Cost and reliability, Spend caps.** Set caps before you open SOLA to learners. See the caution below about how caps are measured.
5. **Retrieval (Advanced, Retrieval).** Retrieval (RAG) is on by default. It needs an embedding key; the default embedding model is OpenAI `text-embedding-3-small`. If you have no embedding key yet, either add one or turn retrieval off, because a retrieval-on site without an embedding key cannot index course content.
6. **Models and keys, Failover.** Add a second provider as the failover so one provider's outage does not take SOLA down.
7. **Essentials, contact and privacy details and FAQ.** Add your support contact, privacy page link and an FAQ written for your learners (one line per entry: `Q: question | A: answer`). Each site has its own FAQ; do not reuse another institution's.
8. **Safety and privacy.** Review quiz lock, off-topic limits, wellbeing and data retention. Defaults are conservative; adjust to your policy.

**Spend caps caution.** The "site" cap is not a site total. It is compared with one course's chat spend, or with site-wide voice-only or retrieval-only spend. Set the per-course default as your main chat limit and leave the chat-specific cap blank (a chat cap overrides the per-course default). A retrieval cap that trips silently drops course passages from every answer, so set it with care.

## 6. Keys, backups and copied sites

Every provider key and secret is encrypted with Moodle's own encryption. The site key that opens them lives in `moodledata/secret/key/`.

- Back up `moodledata/secret/key/` with the database. A database restored without it cannot decrypt the keys.
- A database copied to another site, such as a staging refresh from production, cannot read the original site's keys. SOLA treats them as unset there. Enter that site's keys again.
- A key forced in `config.php` through `$CFG->forced_plugin_settings` keeps working and is not touched.

## 7. Turn SOLA on for a course and test

1. Open the course, then **More, Course AI Settings** (or open `/local/ai_course_assistant/course_settings.php?courseid=<id>`). In `per_course` mode, switch SOLA on there.
2. Wait for course content to be indexed if retrieval is on (the RAG Index page shows progress; the scheduled task also runs on cron).
3. Sign in as a student, or use student mode (`?sola_student_mode=1` while signed in as an admin). The round avatar button should appear at the bottom right.
4. Ask a question the course content can answer. Check that the answer cites the course and streams in without errors.
5. Check **Analytics** and the **Audit log** pages: your test message and its cost should appear.

If you use a self-hosted or small-context model, run the **Backend self-test** page right after configuring it. It sends a tiny completion, detects the model's context window, compares it to your setting and checks embeddings. See [Deployment Sizing](Deployment-Sizing).

## 8. Optional integrations

| Feature | Where | Notes |
|---|---|---|
| Zendesk escalation | Advanced, Integrations and governance | Needs a Zendesk subdomain, an API email and token (use a shared service account, not a person's), and learner consent. From 8.4.2 failed ticket creation is logged to the audit log (`zendesk_ticket_failed`) and the learner is told the fallback route. |
| Voice | Advanced, Prompt, voice and display | Billed per minute while a voice session is open. Stop-after-silence limits apply (see 8.3.1 release notes). Check provider voice-model shutdown dates before choosing. |
| Study reminders | Features | Email, optionally WhatsApp. |
| Analytics export | Advanced, Integrations and governance | Feeds Redash or similar. |
| Moodle Workplace | See README | Supported; see the Workplace section. |

## 9. Updating

- **Self-update:** Site administration, Plugins, Local plugins, AI Course Assistant, **Plugin Updates**. It checks GitHub Releases, downloads the zip, swaps the folder atomically and rolls back on failure. See [Self Update](Self-Update).
- **Manual:** upload the new zip through Install plugins, or replace the `local/ai_course_assistant` folder and run `php admin/cli/upgrade.php`.
- After any update: run the upgrade, **purge caches**, read the release notes ("Upgrade notes" lists any setting that moves on upgrade), and re-check the install checks in section 4.
- Managed hosting with a release freeze: record which version is frozen, and test the next release on a development site first.

## 10. Troubleshooting

| Symptom | Check |
|---|---|
| Widget missing | SOLA enabled on the Essentials page; course switched on (per-course mode); user has the `use` capability; caches purged; page is a course page |
| Answers fail or never start | The provider row has a key; the model name exists at that provider; outbound HTTPS is allowed; the Audit log for the error; the spend cap has not tripped |
| "No key" after a staging copy | Keys do not survive a database copy; re-enter them (section 6) |
| Course questions answered generically | Retrieval has an embedding key and the course has finished indexing |
| Indexing, reminders or digests never run | Moodle cron is not running, or the scheduled tasks are disabled |
| Old widget or script after update | Purge caches and hard-refresh the browser |
| No tickets reach Zendesk | Audit log for `zendesk_ticket_failed`; token and API access; the learner's consent; see 8.4.2 notes |

## See also

- [Admin Walkthrough](Admin-Walkthrough)
- [Admin Settings](Admin-Settings)
- [LLM Recommendations and Cost Guide](LLM-Recommendations-and-Costs)
- [Deployment Sizing](Deployment-Sizing)
- [Self Update](Self-Update)

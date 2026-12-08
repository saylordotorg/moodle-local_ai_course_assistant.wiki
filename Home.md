# AI Course Assistant

**Moodle Plugin: `local_ai_course_assistant`**

The AI Course Assistant is an AI powered learning coach that lives inside Moodle course pages. Students interact through a side tab that opens a chat drawer providing personalized tutoring, practice quizzes, study planning, and voice conversation, all grounded in course content. The default placement is a tab on the right edge, halfway down the page; an alternative floating avatar button at the bottom corner is available via the Display Mode admin setting.

Originally built by Tom Caswell and David Ta at Saylor University and released under GPLv3 for any institution to deploy and brand. See [CREDITS](https://github.com/saylordotorg/moodle-local_ai_course_assistant/blob/main/CREDITS.md). Saylor-specific deployment notes live on the [Saylor Deployment Notes](Saylor-Deployment-Notes) page.

## Finding the admin pages

Everything lives under one hub: **Site administration > Plugins > Local plugins > AI Course Assistant**. Bookmark the hub directly:

`https://<your-moodle-site>/admin/category.php?category=local_ai_course_assistant`

The hub lists every settings page and tool (Analytics, RAG Index, Prompt Debug Log, Emergency Controls, the Starter/Survey/Rubric editors, and more). Other quick ways in:

- **Site administration search**: type "AI Course" in the search box at the top of Site administration; every page is findable by name.
- **Provider, model and API key**: `/admin/settings.php?section=local_ai_course_assistant_models` (since v7.10.0 the settings are on five task pages plus an Advanced group; the first page is `section=local_ai_course_assistant_essentials`, and old section URLs redirect)
- **Per-course settings** (staff with the manage capability): `/local/ai_course_assistant/course_settings.php?courseid=<id>`
- **Course analytics** (staff with the view-analytics capability): `/local/ai_course_assistant/instructor_dashboard.php?courseid=<id>`

Note: Moodle does not show a "Settings" link for local plugins on the Plugins overview page (admin/plugins.php) — that column is reserved for other plugin types, so use the hub bookmark or admin search instead.

## Quick Links

| Page | Description |
|------|-------------|
| [Features](Features) | Complete feature list |
| [Adaptive Learning Engine](Adaptive-Learning-Engine) | The v4.0 product chapter — what mastery signal does for learners |
| [Mastery Tracking](Mastery-Tracking) | Schema, scoring math, attempt sources, configuration |
| [Migration to v4.0](Migration-to-v4) | What changes when sites upgrade from v3.4.x or v3.9.x |
| [Installation](Installation) | How to install and configure |
| [LLM Recommendations and Cost Guide](LLM-Recommendations-and-Costs) | Which model to pick, what it costs at small, medium and large scale, retirement dates (also as a [Google Doc](https://docs.google.com/document/d/1spfYVb6lTsZxb2ynDA3Ci1ynNo2ABKLK1XUGdz9xQRg/edit)) |
| [Admin Walkthrough](Admin-Walkthrough) | Step-by-step reference for a site admin |
| [Admin Settings](Admin-Settings) | Global and per course configuration |
| [RAG Guide](RAG-Guide) | Retrieval-augmented generation: when to enable, costs, monitoring, migration |
| [Deployment Sizing](Deployment-Sizing) | Self-hosted backends: context window vs concurrency, KV cache math, the A30 worked example |
| [Architecture](Architecture) | Technical architecture and key files |
| [Database Schema](Database-Schema) | All tables and their purpose |
| [Web Services API](Web-Services-API) | External service endpoints |
| [Internationalization](Internationalization) | Supported languages (46 UI, 46 voice) |
| [Self Update](Self-Update) | Built in update mechanism |
| [Integrity Monitoring](Integrity-Monitoring) | Automated health checks |
| [Provider Benchmark Harness](Provider-Benchmark-Harness) | Golden-tutor CLI: compare providers on cost + quality + latency |
| [Security Incident Response](Security-Incident-Response) | Runbook for the emergency-disable CLI and incident triage |
| [Build Process](Build-Process) | How to build JS and deploy |
| [Changelog](Changelog) | Version history |
| [Project Ideas](Project-Ideas) | Example projects to build with Claude Code |

## Overview

The plugin connects to multiple AI providers (Claude, OpenAI, DeepSeek, Ollama, Minimax, or any custom endpoint) and streams responses via SSE. It supports:

- **Text chat** with conversation history and smart suggestion chips
- **Practice quizzes** with AI generated questions, scoring, and adaptive follow up
- **Voice modes**: browser based STT/TTS and OpenAI Realtime WebSocket for pronunciation coaching
- **Study planning** with email and WhatsApp reminders
- **RAG semantic search** for grounding responses in course materials
- **Analytics dashboard** with AI powered insights, usage tracking, and provider comparison
- **Usability testing** with in widget task panel and external form support
- **Mobile app support** via Moodle's official mobile app framework
- **46 language UI** with 46 language voice support
- **Configurable institution name** for rebranding without code changes
- **Procedural SVG avatars** (3 body types, 5 skin tones, 6 hair colors)

## Requirements

- Moodle 4.5 or later
- PHP 8.1 or later
- At least one AI provider API key (Claude, OpenAI, etc.)

## License

GNU GPL v3 or later

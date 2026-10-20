# Features

## AI Chat

- **Multi provider backend**: Claude (Anthropic), OpenAI, DeepSeek, Ollama, Minimax, Mistral AI, Groq, OpenRouter, xAI (Grok), Google Gemini, or any custom OpenAI compatible endpoint (11 direct providers), plus the Moodle `core_ai` subsystem
- **Provider flexibility (Auto default)**: SOLA can manage LLM keys itself or route through Moodle's built-in AI subsystem (`core_ai`). The `Auto` default uses a configured SOLA key if present, otherwise Moodle core AI if configured, otherwise a direct provider — so a fresh install works whether or not the site centralizes AI credentials in Moodle. Any explicit provider choice overrides. (Availability and what Auto resolves to are reported by the backend self-test.)
- **SSE streaming**: Real time token by token response delivery
- **Conversation history**: Persistent across sessions with 50 pair cap
- **Smart suggestion chips (SOLA_NEXT)**: AI generates contextual follow up suggestions after each response
- **Conversation starters**: Topic overlay shown on open, after reset, and after quiz exit — 8 default starters including AI Project Coach
- **Off topic detection**: Configurable warning or session end after repeated off topic messages
- **Brevity mode**: 2 to 4 sentence responses by default; "I only have N minutes" triggers tighter time constrained mode
- **Notes tab**: Bookmark icon tab with Saved (default) and History views; saved notes are editable (double-click or Edit button); history items show Copy/Save buttons and source links
- **Source attribution**: Clickable pills linking to the specific course activity or page the answer came from; AI strongly prefers activity level links over generic course links
- **Stop button**: Appears during streaming so users can interrupt long responses
- **TTS stop button**: "Stop reading" button appears during text-to-speech playback for easy interruption

## CDN Frontend Delivery

- **Optional CDN mode**: Serve JS/CSS from GitHub Pages or any static host, bypassing Moodle's filesystem for frontend updates
- **Zero-risk fallback**: Clear the CDN URL setting to instantly revert to local files
- **Single bundle**: All 10 AMD modules compiled into one `sola.min.js` (224KB) with a mini AMD loader
- **Auto-deploy**: GitHub Actions builds and deploys on push to main
- **Cache busting**: Admin-configurable version string appended to CDN URLs

## Practice Quizzes

- **Setup panel**: AI guided topic selection or manual topic entry
- **Interactive question cards**: Multiple choice with immediate feedback
- **Score summary**: Performance breakdown with encouraging messages
- **Adaptive follow up**: Score based suggestion chips (<50% review, 50 to 80% practice, 80%+ advance)
- **Quiz history tracking**: Per course score history in localStorage

## Voice

- **Speech to Text (STT)**: Browser Web Speech API, 46 languages supported
- **Text to Speech (TTS)**: OpenAI TTS with browser Speech API fallback; read aloud button on every assistant message
- **Word highlighting**: Synchronized word-by-word highlighting during TTS with word-weighted timing model
- **Noise reduction**: Configurable VAD threshold and silence duration to reduce false triggers from ambient noise
- **Practice Speaking mode (Experimental)**: SSE + TTS + Web Speech API for conversation practice; brief 1–2 sentence exchanges with natural turn-taking
- **ELL Pronunciation mode**: OpenAI Realtime WebSocket for phoneme level pronunciation feedback (per course opt in)
- **Avatar glow**: Visual feedback during TTS playback
- **Turn-taking**: AI finishes speaking before listening for responses; no overlapping speech

## Personalization

- **First name greeting**: Passed from Moodle user profile
- **Coaching style preference**: Student selectable in settings panel (stored in localStorage, sent via SSE)
- **Re engagement**: Welcome back messages after 1+ hour absence; extended warm welcome after 5+ day absence
- **Study streaks**: Daily streak tracking with fire emoji notification
- **First generation student support**: Optional toggle for additional encouragement and context
- **Struggle detection**: Automatic tone shift when student shows frustration or confusion
- **Progress awareness**: Moodle course completion percentage threaded into AI context

## Practice Scoring

- **AI generated score cards**: Visual score card after conversation and pronunciation practice sessions
- **Per criterion scoring**: Each criterion rated 1 to 5 with progress bar and individualized feedback
- **Overall score and summary**: Encouraging summary with "Practice Again" or "Done" actions
- **Customizable rubrics**: Admin editor with drag reorder, add/remove criteria, live preview
- **Global and per course rubrics**: Global defaults (5 conversation criteria, 4 pronunciation criteria) with per course overrides
- **Persistent scores**: Saved to database for future analytics and progress tracking

## Study Planning

- **Study plans**: Hours per week, preferred days and times
- **Email reminders**: Opt in study reminders via Moodle messaging
- **WhatsApp reminders**: Optional WhatsApp delivery (with country blocking)
- **Inactivity reminders**: Nudge students who haven't engaged recently
- **Spaced repetition**: Automated review suggestions for topics studied 3 to 14 days ago
- **Quick Study**: Time picker (5/10/15/30 min) + topic selector for focused sessions

## Wellbeing

- **Crisis/distress detection**: Identifies concerning language and provides appropriate resources
- **Study break reminders**: Nudge after 30 messages to take a break

## Visual

- **Procedural SVG avatar**: 3 body types, 5 skin tones, 6 hair colors, 3 styles per body type
- **Draggable widget**: Header + avatar toggle button; position saved
- **Pulse animations**: Idle soft-pulse ring when drawer is closed; stronger bounce-pulse for first-time visitors
- **Resizable drawer**: Drag N/W/NW handles; size saved to localStorage
- **Mobile full screen**: Fixed drawer slides up from bottom on mobile
- **Swipe to dismiss**: Mobile gesture support via swipe handle and swipe right anywhere on drawer
- **Date separators**: "Today", "Yesterday", or date shown between messages
- **Message timestamps**: Hover to see time; history messages show creation time
- **Typewriter animation**: 20ms interval, 5 chars per tick for streaming responses

## Administration

- **Per course configuration**: Override global defaults at the course level
- **Analytics dashboard**: 7 tabbed sections (Overall Usage, By Course, AI vs Non-Users, By Unit, Usage Types, Themes, AI Feedback) with Chart.js visualizations, CSV export, and lazy-loaded AJAX data
  - **Overall Usage**: Line and bar charts for messages, sessions, and active users over time
  - **By Course**: Per-course usage breakdown with sortable columns, bulk actions, status filters, and course search
  - **AI vs Non-Users**: Comparison of completion rates, grades, and time to completion between AI users and non-users (from Moodle core data)
  - **By Unit**: Usage by course section/unit with progression tracking
  - **Usage Types**: Interaction type breakdown (chat, voice, quiz, practice) with doughnut and pie charts
  - **Themes**: Keyword/concept extraction with category tagging (concept vs navigation/UX); grouped bar charts
  - **AI Feedback**: Per-message thumbs up/down ratings with hallucination flagging and messages-to-resolution analytics
- **AI Insights**: One click AI analysis of all feedback, survey, and usability testing data; returns structured report with key issues, feature requests, and prioritized recommendations
- **Token cost analytics**: Track API spend across providers
- **Configurable conversation starters**: Admin defined starter chips with icons and conditional visibility
- **RAG semantic search**: Embedding based retrieval grounded in course content. On by default (`rag_enabled` ships as 1), so a site that has not touched the setting is indexing and incurring embedding spend. Since v6.9.5 embeddings are also stored as packed float32 in an `embedding_bin` column, which retrieval prefers, making the retrieval load phase roughly twice as fast (the JSON column is retained as a per-row fallback, so no reindex is needed; backfill via `admin/cli/backfill_embedding_bin.php`)
- **RAG retrieval tuning** (optional, off by default): two-stage rerank (Voyage rerank-2.5) and parent-document retrieval (`rag_return_scope` = window/page) that expands each matched chunk back to coherent surrounding context. Since v6.9.5 the rerank is selective rather than per-query: it runs only when the cosine margin between the top-1 and top-3 candidates is below `rerank_margin_threshold` (default 0.086), which skips about 30% of queries with no measurable recall loss. The candidate pool default is 20 (`rerank_candidates`). See RAG-Guide for the benchmark and when to enable.
- **Self update mechanism**: Check for and install updates from GitHub releases
- **Integrity monitoring**: 10 automated daily health checks with email reporting
- **SOC2 audit logging**: Action audit trail with IP, user agent, and details
- **Student survey tool**: Configurable in chat survey (multiple choice, rating, long text) with frequency control (once/monthly/quarterly/unlimited), global and per course question sets, admin question editor, and results in the analytics dashboard
- **Survey question editor**: Admin page for creating and editing survey questions with drag reorder, live preview, and per course overrides
- **Usability testing**: In widget task panel (8 default tasks, fully customizable) or external form link with session context placeholders; results in analytics dashboard
- **Institution name setting**: Configurable institution name under Branding; used in system prompt, avatar labels, and AI insights across all 46 languages
- **White-label short name**: Configurable assistant short name; used in voice overlay, intro modal, greetings, and email exports
- **Intro modal**: First-visit welcome screen with feature overview and "Continue →" CTA; uses white-labeled display name

## Mobile

- **Moodle mobile app support**: Native integration via `db/mobile.php`
- **Non streaming chat**: Uses `send_message` web service for mobile compatibility
- **Quick chips and typing indicator**: Ionic template with responsive layout

## Integrations

- **Zendesk**: Optional support ticket integration
- **FAQ**: Configurable FAQ content panel
- **Redash analytics export**: JSON API endpoint for external dashboards (course hotspots, user feedback, token costs). A `sections` allow-list lets a consumer pull only what it needs (for example usage, feedback and cost) rather than the whole payload including raw transcript excerpts. An absent `since` defaults to a 90 day lookback window (`redash_export_window_days`) rather than all time; pass `since=0` for all time. De-anonymized export (`anonymize=0`) returns 403 unless an admin enables "Allow de-anonymized export", and is audit logged when used.

## Data privacy and retention (v3.9.11 to v3.9.14)

- **Learner data download**: Every learner can download a complete JSON bundle of their SOLA data across 11 tables from `/local/ai_course_assistant/settings_user.php`. GDPR Article 15, FERPA right to inspect. One click, no admin intermediary.
- **Learner delete per course and delete all**: Two self service delete paths on the same page. Immediate, cannot be undone.
- **Privacy notice endpoint**: Canonical learner facing privacy notice at `/local/ai_course_assistant/privacy.php`. Linked from the widget footer and the consent banner.
- **First run consent banner**: Full width modal shown once per learner with the data collection summary and a link to the privacy notice. Dismissal timestamp stored per user. Covers GDPR Article 13 and the FERPA school official notification.
- **Admin find user, export, purge**: `/local/ai_course_assistant/admin_user_data.php` looks up a learner, previews per table row counts, exports as JSON, or purges with two step confirmation. Every action audit logged.
- **`user_deleted` hook cascade**: Deleting a Moodle user scrubs every SOLA table for that user automatically.
- **Admin access audit**: Toggling "show real names" in analytics writes an audit row tying the admin user id and timestamp to the reveal event.
- **Vendor DPA status page**: `/local/ai_course_assistant/vendor_dpa.php` renders `classes/vendor_registry.php` as a color coded table per provider (training opt out, DPA status, retention window, tier ceiling).
- **Audit retention sweeper**: Daily scheduled task at 04:30 purges audit rows older than `audit_retention_days` (default 365).
- **Conversation retention sweeper**: Daily scheduled task at 04:45 purges conversation and message rows older than `conversation_retention_days` (default 730).

## Keys encrypted at rest (v7.7.3)

- **Every key and secret is encrypted at rest** with Moodle's own encryption (`\core\encryption`, site key in `moodledata/secret/key/`): the main, Realtime, embedding and re-rank keys, speech-to-text, Zendesk, Redash, WhatsApp, the spend-export key, recording storage, the xAI proxy secret, each talking-avatar key and webhook secret, per-course key overrides, and the keys in the Voice providers table. A database backup on its own no longer reveals them.
- **No key reaches the browser.** Key fields show only whether a value is set, and the Voice providers page carries the encrypted form rather than the key.
- **One read path, enforced by a test.** Code reads a secret only through `secrets::get()`; a test fails on any direct `get_config()` read of one.
- Since v7.9.0 the Providers and keys table, the Voice providers table and the anomaly-digest webhook URLs are encrypted too, and no settings page shows a key or its ciphertext. The spend guard fallback list holds labels only.

## Reliability and failover (v7.8.8)

- **Backups are checked:** a daily task, a command-line check and a settings notice test every chat backup with the settings a real failover would use, and flag a missing key or a model written as a display name. Results are under Reports > Status.
- **Failures explain themselves:** the audit log records what a provider actually said, with credentials removed. A refused long or malformed conversation is retried repaired, then shortened, and the variant that worked is remembered for that learner for five minutes.
- **One course cannot block the others:** a provider is paused only for the key and model that failed. A request it called malformed never pauses it, an account or key problem pauses it at once for that key, and a passing fault needs two failures in a row within five minutes, and a provider that refuses six requests in a row (from at least three different learners) with nothing getting through is paused too.
- **Course key guard:** a course cannot keep another provider's key.
- **Failure alerts:** the unanswered-question alert counts failed replies correctly and also fires on a set number of failures site-wide.
- **Read-only audit access:** a dedicated capability for a monitoring account.

## Phones and auto-open (v7.7.2)

- **Typing works with Moodle's menu open.** On small screens Moodle traps focus inside an open drawer; the assistant closes Moodle's drawers when it opens and whenever it's tapped, so its text box always takes typing.
- **Auto-open is for course pages.** The assistant opens by itself only on a course page, and only when auto-open is on. The dashboard and other site pages never open it unasked.

## Security hardening (v3.9.10 to v3.9.14)

- **AI output sanitizer**: `amd/src/markdown.js` exports a `sanitize()` helper that strips `<script>`, `<iframe>`, `<object>`, `<embed>`, `<form>`, inline event handler attributes, and dangerous URI schemes. Applied to every AI response in `amd/src/ui.js`.
- **Link URL scheme denylist**: `javascript:`, `data:`, `vbscript:`, `file:` in markdown links are rewritten to `about:blank`.
- **Debuginfo leak gate**: SSE errors never expose internal SQL, paths, or stack traces to learners.
- **Rate limiting on TTS and STT**: 30 TTS requests and 20 STT requests per 60 seconds per user, returning 429 with `Retry-After: 60` on excess.
- **SSRF validation on every outbound HTTP call**: `base_provider::http_post_stream` and `content_extractor::fetch_transcript` reject loopback, link local, private, and reserved ranges before `curl_init` fires. Blocks a compromised admin account from pointing a provider at `127.0.0.1` or `169.254.169.254`.
- **Content Security Policy plus hardened headers**: `Content-Security-Policy` (explicit AI provider `connect-src` allowlist), `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: same-origin` on sse, tts, and transcribe endpoints.
- **Audio upload validation**: 25 MB maximum, finfo MIME sniff against an allowlist of audio formats. 413 or 415 on violation.
- **X-Forwarded-For tightening**: Rate limiter only honors XFF when `$CFG->reverseproxy` is true.
- **RAG chunk sanitization at ingest**: Prompt injection markers (`## system`, `[system]`, "ignore previous instructions", etc.) are replaced with `[redacted]` before the chunk is stored. Indexing stats report the neutralized count per run.
- **xAI Realtime Cloudflare Worker proxy**: `services/xai_rt_proxy/` (`worker.js` plus `wrangler.toml`). Moodle mints a short lived HS256 JWT per voice and nonce (no learner or course id since 7.12.2); the Worker validates it and opens the upstream WebSocket to api.x.ai with the master key from its own secret store. The master xAI key never reaches the browser. No EC2, no systemd unit, deploys with `wrangler deploy` from the operator laptop.

## TTS and voice UX (v3.9.10)

- **Sentence level TTS chunking**: Long responses are split on punctuation into ~220 character groups, fetched in parallel, and played sequentially. Time to first audio drops from 10 to 20 seconds to 1 to 3 seconds.
- **Bounded TTS cache**: Last 50 decoded AudioBuffers keyed on voice plus text, making replays instant.
- **Voice UI gate**: Mic button and Voice section of the help panel are hidden on installs where no voice provider is configured. Clean UX on voice disabled sites.

## Cost controls and provider economics (v3.9.5 to v3.9.9)

- **Spend Guard**: Period-aligned site, course, and per-capability caps (chat, voice, RAG, analytics); 60s MUC cache; 80/95/100% email alerts; failover chain when the active provider hits its cap. Status surface on the Token Cost page. Since v6.9.5 the RAG cap actually enforces (before that it displayed a figure that was always $0.00 and stopped nothing): exceeding it stops query embedding, reranking (retrieval degrades to no context, chat still answers without citations) and indexing.
- **LLM Optimizer**: Ranks providers by composite cost-and-quality score (thumbs-up rate as the quality signal). Configurable weights. Monthly spend projection card on the Token Cost page.
- **Cost-by-Category**: Token Cost table breaks out chat, voice realtime + TTS + STT, RAG, and analytics spend separately via `interaction_type` CASE.
- **Model registry** (v7.4.0): model prices live in a database table with provenance — which layer supplied each price, who set it, when — and are corrected through an admin form rather than a code edit. Vendor pricing feeds are configurable rows with a declarative parse spec, and a daily task proposes corrections without ever applying one silently. Its top-severity finding is a model appearing in real traffic with no price at all, which is the case that silently reports spend as $0.00 — exactly what had happened to the primary chat model before this shipped. Benchmark results persist, so "similar quality at lower cost" is a measurement with a sample size attached rather than an assertion
- **Background RAG spend counted** (v6.9.5): embedding and rerank cost, previously omitted from every spend surface (token analytics per-model table, Learning Radar Tokens (30d) chip, LLM Optimizer, cost-anomaly detector and digest, Redash export), now counts everywhere, so a runaway reindex is visible to the anomaly alert. Voyage AI embedding and reranker rates are in the rate card, so RAG spend reports dollars rather than "unknown".
- **Multi-provider voice registry**: Active provider chosen separately for Realtime, TTS, and STT. Adds Grok voice via Cloudflare Worker proxy.
- **Per-provider temperature**: the Providers and keys table lets each row carry its own temperature override for the LLM picker.
- **Course AI Settings shortcut**: Global settings TOC links straight back to a chosen course's per-course settings page for one-click pivot.

## Mastery tracking (v3.9.17 to v3.9.19)

- **Per-course objectives**: `local_ai_course_assistant_objs` table; admin/teacher editor at `/local/ai_course_assistant/objectives_admin.php`. Objectives carry an optional title, description, and (since v3.9.25) a multi-select of upstream prerequisites.
- **Mastery attempts**: `local_ai_course_assistant_obj_att` records every quiz answer and practice score against the objective the AI tagged it with. Per-objective rolling mastery percentages.
- **Subtle by default**: nothing learner-visible unless `mastery_chip_course_<id>` (chip in chat) or `mastery_dashboard_course_<id>` (Progress tab) is enabled per course. Server-side tracking is gated by `mastery_enabled_course_<id>`. All three default off.
- **Instructor & Instructional Designer Dashboard** (v3.9.19): per-course page at `/local/ai_course_assistant/instructor_dashboard.php?courseid=<id>`. Aggregate-only by default; a "Show real names" toggle binds the engagement-gap sample list to learners and writes a FERPA audit row each time it is enabled. Sections: header tiles, mastery aggregate, most-asked topics, confusion heatmap (modules ranked by question volume), helpful/unhelpful rates, engagement gap.
- **Prerequisite-aware coaching** (v3.9.25): `build_prompt_injection` adds a "Prerequisite gaps detected" block when a weak objective has a weak upstream prereq, steering the assistant back to the prereq instead of pushing deeper.

## Outcomes reporting (WSCUC-aligned, v6.8.28)

- **Per-outcome achievement report**: `/local/ai_course_assistant/outcomes_report.php?courseid=<id>` — for each course outcome, the percentage of assessed learners who met a faculty-set benchmark (site default 70%, per-outcome override). Requires `viewanalytics`; course-nav link.
- **Reporting benchmark distinct from the coaching threshold**: the benchmark is the accreditation reporting standard; the separate mastery threshold (0.75) drives in-tutor coaching.
- **Fed by quizzes and presentations alike**: any signal recorded against an objective counts — quiz answers, practice, and (v6.8.30) rubric-scored Soapbox presentations via rubric-criterion → outcome mapping.
- **Accreditation CSV export**: one-click per-outcome CSV (code, outcome, benchmark, assessed, met, percent). Aligned to WSCUC practice.
- **Course-scoped today**: program (degree-level) rollup is not yet built.

## Pedagogy features (v3.9.20 to v3.9.26)

- **Socratic mode** (v3.9.20, per-course): when on, the assistant leads with guiding questions instead of direct answers.
- **Weekly instructor digest emails** (v3.9.20, per-course): scheduled task `instructor_weekly_digest` runs Mondays 09:00 server time; HTML + plain-text summary of 7-day cohort numbers to anyone with `viewanalytics`. Aggregate-only.
- **Math rendering** (v3.9.20): `tryRenderMath` post-render hook supports MathJax v3, v2, and KaTeX auto-render. No-op when no math filter is loaded; sites with `filter_mathjaxloader` get LaTeX rendering for free.
- **Accessibility settings** (v3.9.21): Settings panel adds a dyslexia-friendly font (Lexend stack with bumped letter-spacing and line-height), a high-contrast theme (stark black/white with yellow focus rings), and a reading-level select (Default / plain language ~6th grade / plain language ~high school) that flows through SSE into the system prompt.
- **Spaced-repetition flashcards** (v3.9.23, per-course): `local_ai_course_assistant_flashcards` table; SM-2 lite scheduler (Again=1, Hard=3, Easy=5); "Generate flashcards from this page" starter; standalone review page at `/local/ai_course_assistant/flashcards.php`.
- **Worked examples with fading** (v3.9.23, per-course): "Show me a worked example" starter; assistant walks through a fully solved example, then progressively withdraws scaffolding.
- **Essay feedback** (v3.9.25, per-course): `/local/ai_course_assistant/essay_feedback.php` standalone page; structured-output rubric scoring (per-criterion 0–4, overall, three prioritised revisions). Essay text is not persisted.
- **In-browser Python code sandbox** (v3.9.26, per-course): Pyodide runtime, no server-side execution. Per-course toggle keeps the sandbox starter off in courses without code work. Since v7.6.0 the runtime loads from an admin-set location with no default (it used to come from jsDelivr, sending every learner's IP to a third party), and the sandbox stays off until that is set. Since v7.6.9 a failing program shows the full Python traceback.
- **PowerPoint (PPTX) RAG ingestion** (v3.9.30, per-course via `rag_extract_pptx`, default on): `file_extractor::extract_pptx()` walks `ppt/slides/slide*.xml` in the OOXML zip via ZipArchive, sorts by slide number, prefixes each block with `Slide N:` to preserve deck structure for the chunker, and picks up speaker notes from `ppt/notesSlides/notesSlide*.xml` when present. Legacy binary `.ppt` is not supported — re-save as `.pptx`.
- **Strengthened Socratic mode** (v3.9.30): the per-course Socratic directive in `context_builder` is now placed immediately before the security block (most-recent attention zone) and includes explicit do/don't worked examples plus an override clause stating Socratic trumps the brevity instruction. Smaller models now actually behave Socratically instead of defaulting to direct answers. Carve-outs spelled out: learner says "just tell me" / "I give up" → assistant gives the direct answer.

## Adaptive Learning Engine (v3.9.33+, full v4.0 cut pending)

Three milestones of the v4.0 [Adaptive Learning Engine](Adaptive-Learning-Engine), shipped incrementally as 3.9.x point releases.

- **Adaptive quiz mode** (v3.9.33): `Quiz Me → Adaptive — focus on my weak spots`. Server pulls the learner's three weakest objectives via `objective_manager::get_weak_objectives()` and biases every question toward those, weighted by weakness, with at least one beginner-friendly anchor question. Falls back to AI-guided silently when mastery is off or no weak data exists. Visible whenever the course has objectives defined.
- **"What should I focus on?" starter** (v3.9.33): new builtin `focus-next` starter conditional on mastery being enabled and at least one objective existing. Click it and the assistant answers in natural prose using the per-objective mastery snapshot already in its system prompt. No new external function — leverages the snapshot from v3.9.17.
- **Learner weekly digest email** (v3.9.34, opt-in only): scheduled task `learner_weekly_digest` (Mondays 09:15) sends opted-in learners a personalized email with their three weakest objectives + a deep link back to the course. Soft in-chat opt-in chip on first visit; per-user data page is the permanent unsubscribe surface. Empty-state silent skip — never spam.
- **Bootstrap-switch UI consistency** (v3.9.33): the four older switches in `course_settings.php` (`sola_course_enabled`, `enabled`, `rag_course_enabled`, `english_lock`) now use the `aica-toggle` flat-checkbox pattern with the v3.9.31 smartedu-bypass `pointerdown` handler, matching the v3.9.20+ pedagogy toggles.
- See [Adaptive Learning Engine](Adaptive-Learning-Engine) for the end-to-end story; [Mastery Tracking](Mastery-Tracking) for the underlying schema and scoring math; [Migration to v4.0](Migration-to-v4) for production rollout planning.

## v7.6 series and v7.7.0 (October 2026)

- **Support-mode starters**: outside a course the assistant offers its own three starters (technical trouble, finding your way around, enrolment and certificates) instead of filtering the course starters, which had let a course-project coach appear where there is no course (v7.6.4).
- **Bottom-aligned chat**: a short conversation sits just above the composer instead of at the top of the drawer; long replies still begin at their first line (v7.6.5).
- **Validated rating scales**: survey and usability-testing rating questions must run 1 to 10, low end first, and surveys stored badly before are repaired once by an upgrade step that logs the old and new bounds (v7.6.5).
- **Results that add up**: rating answers recorded under an old scale stay in the results histogram, and the average is shown against the question's own scale (v7.6.5).
- **Newest Claude models**: works with Claude Opus 5.5, Sonnet 5.5, Fable 5.1 and Mythos 5.1, which removed `temperature` with thinking and forced tool calls; structured output retries once when the model answers in prose, and bills both attempts (v7.6.6, v7.6.7).
- **Premium escalation stays on Claude Sonnet 5**, re-benchmarked against Opus 5.5 on the 50-prompt tutor set (14.46 vs 14.00, at a third of the cost) (v7.6.6).
- **Bounded retries**: the retry settings refuse out-of-range values, and total waiting per request is capped at 30 seconds (v7.6.8).
- **Settings split into 11 pages** so each stays under core's dependency-map limit (v7.6.4), and every page now opens with its own section heading (v7.7.0).
- **"Reset to template" restores the prompt exactly** in all 46 languages (it garbled accented text in 37 of them until v7.6.9).

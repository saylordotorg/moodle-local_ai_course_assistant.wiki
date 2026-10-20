# Admin Settings

Since v7.10.0 the settings are organized by task: five task pages and an **Advanced** group of five more, all under a single **AI Course Assistant** category:
**Site administration > Plugins > Local plugins > AI Course Assistant**.

**Direct URL:** `https://<your-moodle-site>/admin/category.php?category=local_ai_course_assistant`
(replace `<your-moodle-site>` with your Moodle base URL). You must be logged in as a site administrator. That page shows the five task pages in one form, with **Advanced** as a link to its own combined page. As before, change settings from the individual pages.

There were 7 pages until v7.6.4, which split them into 11 so that each page's show/hide dependency map fits under the 1,024-character limit Moodle core warns about at DEVELOPER debug level (that warning had turned the category page into an HTTP 500). v7.10.0 replaced those 11 flat pages with the task menu below. It is a move, not a cleanup: no setting was renamed, deleted or given a new default, and the upgrade changes no data. Pages are now balanced by the measured size of their show/hide data, which is why Advanced is five pages and not one. The task pages carry 129 settings and the Advanced pages the other 160. Purge caches after upgrading, because the new markup, strings and CSS are cached.

Every page opens with a row of links to the five task pages and **Advanced**, with the page you're on marked and one sentence saying what it's for. **Advanced** opens Retrieval, and an Advanced page has a second row for the five Advanced pages. The Site administration search box finds a setting on any of the ten pages by its name or label. Page ids are `local_ai_course_assistant_<id>`, for example `admin/settings.php?section=local_ai_course_assistant_models`.

The ten settings pages are:

| Page | What it configures |
|------|--------------------|
| **Essentials** (`_essentials`) | Switch SOLA on, default course mode and auto-open, institution and product names, welcome message and avatar, contact and privacy details, FAQ and supplemental courses, footer links. The version banner and the quick links to the tool pages sit at the top. No key, token or webhook is on this page |
| **Models and keys** (`_models`) | The Providers and keys table (every provider's key, models and base URL), default provider, model, max tokens, reasoning effort and system prompt, model roles (quiz, essay, mastery classifier), premium escalation tier, failover chain and backend retries |
| **Features** (`_features`) | Pedagogy defaults, mastery and learning paths, study plans and reminders, the voice tab switch, surveys, practice scoring, usability testing, active learners, Learning Radar batch, outreach and other empathy features |
| **Safety and privacy** (`_safety`) | Quiz lock, hiding on quiz pages, off-topic detection, wellbeing, integrity checks, audit and conversation retention |
| **Cost and reliability** (`_cost`) | Spend caps and their notify emails, cost anomaly and answer-rate alerts, the anomaly digest, automatic model upgrades |
| **Advanced > Retrieval** (`_adv_retrieval`) | RAG toggle, external resources, embeddings, search tuning |
| **Advanced > Reranking and documents** (`_adv_documents`) | Two-stage retrieval (re-ranking), embedding model migration, content source extractors (PDF, DOCX, PPTX, H5P, SCORM, transcripts), content size limits |
| **Advanced > Prompt, voice and display** (`_adv_prompt`) | Model call details (API Base URL, temperature), prompt budget and debugging, section proportions, history and learner profile, Voice Mode, voice providers, self-hosted speech-to-text, widget appearance and position |
| **Advanced > Integrations and governance** (`_adv_integrations`) | Support and Zendesk, analytics export, CDN delivery, remote config URL (empty by default since v7.6.0), vendor and cost data, price drift, signed policy bundle, model benchmarks and recommendations, optimizer weights |
| **Advanced > Soapbox, avatars and legacy** (`_adv_legacy`) | Deprecated Soapbox and talking-avatar vendors |

Plus 13 tool pages in the same category: Courses, Conversation Starter Settings, Survey Editor, Usability Testing Editor, Rubric Editor, Model registry, RAG Index Status & Reindex, Prompt metrics, Prompt debug log viewer, Prompt Playground, Integrity Checks, Testing Environment, and Learner data export and purge.

Admin display names carry no institution specific prefix so the plugin reads cleanly for institutions that rebrand via the Branding section of the Essentials page. The student facing widget header respects the `Short Name` admin setting, which defaults to a generic placeholder and can be overridden per install or per course.

## Where did my setting go?

Old settings URLs still work. Ten hidden pages are registered under the old page names and, when opened, show a short "this page moved" notice and take you to the page named for the same topic, so `admin/settings.php?section=local_ai_course_assistant_ai` lands on Models and keys (before 7.12.2 the move was a server redirect, which Moodle 5.x turned into a coding error on some pages). The old `_safety` id is still a real page (now Safety and privacy), so it needs no redirect. A redirect lands on one page, but the settings of an old page can now be on several, because the old pages were cut at arbitrary points. If something isn't where you expect, use the search box or this table.

| Old page | Old URL redirects to | Where its settings are now |
|----------|----------------------|----------------------------|
| **Settings** (`_general`) | Essentials | Essentials: enable switch, default course mode, auto-open, hidden categories. Safety and privacy: quiz lock. Advanced > Integrations and governance: remote config URL |
| **AI provider and models** (`_ai`) | Models and keys | Models and keys: Providers and keys table, default provider, model, max tokens, reasoning effort, system prompt. Advanced > Prompt, voice and display: API Base URL, temperature, prompt budget, section proportions, history limit, backend context window, SSRF trusted endpoints, xAI proxy. The deprecated `prompt_budget_auto_tune` setting was retired in v7.12.0 and no longer exists |
| **Content and retrieval** (`_content`) | Advanced > Retrieval | All of it: RAG toggle, embeddings, search tuning, external resources |
| **Reranking** (`_rerank`) | Advanced > Reranking and documents | All of it: re-ranking and embedding model migration |
| **Document extraction** (`_extraction`) | Advanced > Reranking and documents | Reranking and documents: extractors and content size limits. Cost and reliability: the spend caps. Advanced > Integrations and governance: optimizer weights |
| **Resilience and operations** (`_operations`) | Cost and reliability | Cost and reliability: cost anomaly detector and unanswered-question alert. Models and keys: failover chain and backend retries. Advanced > Integrations and governance: signed policy bundle |
| **Safety and moderation** (`_safety`) | None, same id | Safety and privacy: all of it (quiz page visibility, off-topic detection, wellbeing, integrity checks, retention). The quiz lock joins it from Settings |
| **Engagement** (`_engagement`) | Features | Features: study plans and reminders, voice tab switch. Advanced > Prompt, voice and display: Voice Mode, voice providers, self-hosted speech-to-text. Advanced > Soapbox, avatars and legacy: Soapbox |
| **Surveys and feedback** (`_feedback`) | Features | Features: surveys, practice scoring, usability testing, pedagogy defaults, mastery tracking, code sandbox runtime location. Essentials: footer links. Models and keys: premium escalation tier and the quiz, essay and mastery classifier roles. Advanced > Soapbox, avatars and legacy: talking avatar |
| **Branding and interface** (`_branding`) | Essentials | Essentials: names, welcome message, chat greeting, avatar, contact and privacy details. Advanced > Prompt, voice and display: display mode, position, avatar colors and animation |
| **Integrations and delivery** (`_integrations`) | Advanced > Integrations and governance | Integrations and governance: Support and Zendesk, analytics export, CDN delivery, vendor and cost data, price drift, benchmarks, recommendations. Essentials: FAQ content and supplemental courses. Features: Learning Radar batch, outreach. Cost and reliability: anomaly digest, automatic model upgrades |

Notable moves:

- The signed policy bundle, price drift and Support and Zendesk settings are on Advanced > Integrations and governance, not on Cost and reliability or Features. That page carries almost no show/hide rules, so every rule still fires. Cost and Features would have been over the size limit with them.
- Soapbox and the talking-avatar settings are on Advanced > Soapbox, avatars and legacy. That's placement, not hiding: a site where one course turns Soapbox on still finds its settings in one place, and nothing was removed.
- The spend caps and their notify emails are together on Cost and reliability. They used to sit on the old Document extraction page.
- Branding is split. Names, messages, the avatar choice and contact details are on Essentials. The widget's display mode, position and avatar colors are on Advanced > Prompt, voice and display.

What no longer shows is the old in-page table of contents, the section anchors it linked to, and the "AI Provider & Conversation" heading above the provider table. No setting is among them.

## Global Settings

### Enable/Disable
- **Enable plugin**: Master on/off switch for the entire plugin

### AI Provider & Conversation

These settings are on two pages. On **Models and keys**, in this order: the **Providers and keys** table, then **Default provider** (provider, model, max tokens, reasoning effort and system prompt). **API Base URL** and **Temperature** (under Model call details) and **History Limit** (under History and learner profile) are on **Advanced > Prompt, voice and display**.

| Setting | Description |
|---------|-------------|
| Providers and keys (`comparison_providers`) | One row per AI provider, holding its key, models, temperature and base URL. This is the only place a provider key is entered. See [Providers and keys (v7.9.0)](#providers-and-keys-v790) below. |
| Default chat AI provider (`provider`) | `Auto` (default) plus 11 direct providers and `Moodle AI (core_ai subsystem)`, see the table below. Choosing a provider never changes a key: it picks which row's key chat uses. **Auto** goes direct only when the site already has a saved key for its default provider, and then picks the provider from the model name. With no saved key it routes through Moodle's core AI subsystem when that's configured, and otherwise tries OpenAI, which reports that a key is missing. Adding rows to the table doesn't change this on its own, so to move a site that's on Auto with no key onto a direct provider, choose that provider here. |
| Model Name (`model`) | Leave blank to use the provider's default (see table below). Override only when needed. If a model is misspelled or deprecated, the plugin automatically falls back to the default. A hosted provider's model id is lowercase with no spaces, so a display name such as `GPT-4o-mini` gets a warning on the next admin page after a save. |
| API Base URL | Custom endpoint URL (required for Custom provider). |
| Temperature | Response creativity (0.0 to 1.0). |
| System Prompt | Base instructions for the AI. |
| Max Tokens | Maximum response length. |
| History Limit | Number of conversation pairs to include as context. |

#### Provider Defaults & Costs

| Provider | Default Model | Input $/M tokens | Output $/M tokens | Free Tier? |
|----------|--------------|------------------:|-------------------:|:----------:|
| **Auto (default)** | resolves per call (SOLA key → direct; else Moodle core AI; else direct) | n/a | n/a | n/a |
| Moodle AI (core_ai subsystem) | site's core AI provider/key | Varies | Varies | n/a |
| OpenAI | `gpt-4o-mini` | $0.15 | $0.60 | No |
| Claude (Anthropic) | `claude-sonnet-5-5` | $2.00 | $10.00 | No |
| DeepSeek | `deepseek-chat` | $0.14 | $0.28 | No |
| Google Gemini | `gemini-2.5-flash` | $0.30 | $2.50 | Yes |
| Mistral AI | `mistral-large-latest` | $2.00 | $6.00 | Limited |
| OpenRouter | `openai/gpt-4o` | Varies | Varies | No |
| xAI (Grok) | `grok-3` | $3.00 | $15.00 | No |
| MiniMax | `MiniMax-Text-01` | $0.50 | $0.50 | No |
| Ollama | `llama3` | Free | Free | Local |
| Together AI | set per provider | Varies | Varies | Varies |
| Custom (OpenAI-compatible) | (user-defined) | n/a | n/a | n/a |

Prices are the plugin's built-in rate card as of v7.6.9 and drift as vendors change them; the **Model registry** page is the source of truth on a running site, and its daily price-drift check flags a change. Groq has no dedicated driver; reach it through **Custom** with its OpenAI-compatible base URL.

#### Providers and keys (v7.9.0)

One table holds every provider key. Add a row for each provider you use, whether for chat, for failover, for the admin LLM picker, or as the source of an Embedding, Rerank or Voice key. Before 7.9.0 the chat key lived in an **API Key** field that belonged to whichever provider was the default, and other providers' keys went in a comparison table that stored them as plain text. Both are gone.

| Column | What it holds |
|--------|---------------|
| Provider | `openai`, `claude`, `deepseek`, `gemini`, `ollama`, `minimax`, `mistral`, `openrouter`, `together`, `xai`, `coreai` or `custom`, plus `voyage`, a key for Embedding and Rerank only that the LLM pickers, the benchmark and the failover chain skip. |
| API key | A saved key shows as "Saved, ends in ab12" (a key shorter than 12 characters shows just "Saved") with a **Change** button. Press Change to type a new key; leave the box blank when you save and the stored key stays. A new row has an empty box. Ollama and Moodle AI rows can be saved without a key. |
| Models | A comma-separated list. The first is that row's default model. |
| Temp. | Optional, 0 to 2. Blank uses the global temperature. |
| Base URL | Optional, starting `http://` or `https://`, for a gateway or a regional endpoint. |
| Remove | The x button drops the row and its key. |

**The display rule.** No SOLA settings page ever contains a key, token, webhook URL or the encrypted form of one: not on first load, not on reload, not after a save, and not after a save that failed. A key box is always empty. The page carries only a short row id, which is a keyed hash and not the key. A key you typed into a form that failed to save comes back as an empty box, with "Nothing was saved. Keys are never shown again, so type any key you changed once more." The **Voice providers** table follows the same rule. Every single-key field shows "Saved key ends in ab12." under its description, and the two anomaly-digest webhook fields show only "A URL is saved." because the end of a webhook URL is part of its secret. The settings-changed notice and Moodle's configuration log hide secrets as well. A test renders every settings page with a marker in every secret and fails if one shows up.

**How the table is used.**

- The default provider uses the key of its own row only when that row's base URL is the same as **API Base URL**. Both are compared with spaces trimmed, and an empty row URL matches an empty **API Base URL**, which is the normal case. The old `apikey` setting is no longer on the page. It's an automatic copy of that row's key, made again whenever the table, **Default chat AI provider**, **Model Name** or **API Base URL** changes (Moodle runs the copy only when a value actually changes). It's also kept in step after a signed policy bundle that changes the provider or model is applied, after the automatic model switcher changes the model, and after its rollback. A key forced in `config.php` is left alone.
- If the default provider's keyed row has a base URL of its own that differs from **API Base URL**, and no keyed row matches, the next admin page after a save warns that chat still uses the previous default key. Make the two match, or clear the row's base URL. The warning stays quiet on a site where `apikey` or the table is forced in `config.php`.
- Deleting the default provider's row doesn't stop its old key (the `apikey` copy stays and chat keeps using it), so the next admin page after the save warns, and adding a key for that provider replaces it; the warning stays quiet where `apikey` or the table is forced in `config.php`.
- Switching the default provider picks another row's key. If the new default has no keyed row, the next admin page after a save warns you when no key is saved anywhere, or when the saved key clearly belongs to another vendor (and it names that vendor).
- Failover (the `chat:<provider>` lines of the failover chain) uses the first row that has a key for a provider. A `chat:voyage` line is reported as having no usable row, because `voyage` rows are key-only and never chat rows. The admin LLM picker (in the chat widget and on the analytics page) lists a provider once, and the provider benchmark reads the same rows.
- A provider can be listed more than once, and saving shows a warning. 7.9.0 can't keep one key for the default provider and a different one for a failover backup of the same provider and base URL.
- Saving rewrites the list from the rows shown, so lines that start with `#` aren't kept, and a stray one-column line shows as a row that needs a key.
- A typed key can't contain `|` or a line break. A base URL can't contain a user name, a password, a credential-like query parameter (key, token, secret, signature, auth, code and similar) or a `#` part, and a base URL saved earlier shows those parts as `***`.
- A table forced in `config.php` shows read-only and is never written to the database.

**Key sources for Embedding, Rerank and Voice.** Three selects let a feature use a row's key instead of its own pasted one:

| Setting | Page | Offers |
|---------|------|--------|
| Embedding key source (`embed_key_from`) | Advanced > Retrieval | "Use the key pasted below" and every provider that has a keyed row |
| Rerank key source (`rerank_key_from`) | Advanced > Reranking and documents | The same |
| Voice and TTS key source (`realtime_key_from`) | Advanced > Prompt, voice and display | "Use the key pasted below" and the OpenAI row |

- A chosen row's key wins over the pasted one. If the row is gone, has no key or can't be decrypted, the pasted key is used, with no message.
- Embedding and Rerank also skip a chosen row whose key is clearly another vendor's (an OpenAI key chosen for Voyage, say), unless a base URL is set for that feature, and use the pasted key.
- A chosen row that has its own base URL is used for Embedding or Rerank only when that URL is exactly the one the feature sends to. An Azure or gateway row is never silently used against the vendor's default endpoint. A trailing slash, or a URL that spells out the vendor's default endpoint, counts as a mismatch, and the pasted key is used.
- Voice takes the first OpenAI row that has a key and no base URL of its own, wherever it sits in the table (a gateway row listed before it is skipped). Choosing it turns on the speak button, the Conversation Practice chip (for courses that enable it) and the speech-to-text fallback, even with Voice Mode off. Adding an OpenAI row for failover alone doesn't. The select is hidden while Voice Mode is off, the same as the pasted key.
- `admin/cli/run_rag_fixture_benchmark.php` refuses to run while Embedding or Rerank points at a row, because the row would override the key each benchmark arm sets.

**What the 7.9.0 upgrade did to your site.**

- Encrypted every stored key still in plain text: the table, the Voice providers table and the two webhook URLs.
- Gave the default provider a keyed row carrying its key and base URL, only if it had none for that address. It adds nothing, and says nothing, when the saved key's prefix clearly belongs to another vendor (for example Auto with a Gemini key and no model name resolves to openai, so no openai row is filed). A gateway base URL turns that check off, because a gateway takes any key. A site on Auto with no saved key (a core AI site) gets no row and never starts using a direct provider.
- Where the default provider already had a row with a different key from the one chat was using, the row now holds the key chat was using. One notice named the provider and the last four characters of both keys, on the first admin page opened in a browser after the upgrade. The replaced key is kept, still encrypted, in the `provider_keys_displaced` setting for one release, and an audit row (`provider_key_displaced`) records it.
- Left everything else alone. A site that configured nothing new behaves the same, with four visible differences: voyage rows no longer appear in the LLM pickers or the benchmark; on Auto sites the new default row adds a picker entry with no models, and a `chat:<primary provider>` failover line now resolves; where a key conflict was resolved, comparison and failover use the default's key for that provider; and on Auto sites, calls that name a provider by id (the mastery classifier's default `openai`, and quiz, essay and premium calls that name the resolved provider) used to refuse for lack of a row and now run on the new row.
- Rolling back: 7.8.x doesn't understand encrypted rows. The `apikey` copy still works but the row keys don't, and Moodle blocks a code-only downgrade, so a rollback means restoring the database from before the upgrade. After upgrading, purge caches (a benchmark payload cached by an earlier release can still hold plain row keys) and run the audit command described under [Credential settings and the config log](#credential-settings-and-the-config-log-v695).

**Voice providers table (Advanced > Prompt, voice and display page).** It uses the same row editor: provider (`openai` or `xai`), label, realtime voice, TTS voice, and a key that's never shown. A blank key keeps the stored one. Adding an OpenAI or xAI row here turns on the speak button, the Conversation Practice chip (for courses that enable it) and the speech-to-text fallback, even with Voice Mode off.

**Known limits.** Plain base URL fields (`apibaseurl` and the embedding and rerank base URLs) aren't masked, only the table's base URL column is. Learning Radar schedule webhooks are still plain database columns, behind an admin-only page. The admin presets export carries the encrypted value of every secret and of both provider tables, and applying a preset writes its raw values to the configuration log. Changing a row's base URL host keeps its key, so retype the key after moving a row to another host. A row with its own credential and an empty base URL still sends its key to a course's own gateway URL when that course sets one (that's how it worked before 7.9.0, and it hasn't changed). A table forced in `config.php` can leave a shadowed plain copy in the database if one existed before, because the upgrade doesn't touch a forced table. On Auto sites, a course's own key isn't protected from the new default row for calls that name a provider by id (the fourth visible difference above). On the all-settings hub page a new row and a key-source choice naming it can't both be applied in one save, so use the individual pages. A typed key that only starts with an encryption prefix (`sodium:`) is stored as typed.

**Keys are encrypted at rest (v7.7.3).** Every key and secret setting is stored with Moodle's own encryption (`\core\encryption`, with a site key in `moodledata/secret/key/`), so a database backup on its own doesn't reveal them. That covers the table's keys (plain text before 7.9.0), the Voice providers table, the two webhook URLs and per-course keys. A single-key field shows "Click to enter text" or that a value is set; click it to type a new key. The failover chain lists provider names only and holds no key. Two consequences: back up `moodledata/secret/key/` with the database, and a database restored onto another site (a staging copy, say) can't decrypt the keys, so enter them again there. Prefer keys scoped to this plugin's use either way (see [Provider Key Scoping](Provider-Key-Scoping)).

### Conversation Starters
Link to the dedicated starter configuration page where you define:
- Starter label text
- Icon selection
- Conditional visibility rules
- Prompt placeholders

### How SOLA builds the system prompt

Every chat turn assembles a structured system prompt from six sections, in this order:

```
[ system 1 ]  ->  [ course structure ]  ->  [ course content ]  ->  [ current page ]  ->  [ history ]  ->  [ system 2 ]
```

Each section serves a different role:

| Section | What it carries | Source |
|---|---|---|
| **system 1** | Identity, role, course-aligned guardrails (the "you are SOLA" opener), course-structure summary headline | `classes/context_builder.php::build_identity()` |
| **course structure** | Section + activity outline with titles and types; lets the model reason about navigation | course modinfo for the active course |
| **course content** | Full text of each page/resource in the course, capped per section | course modinfo + `mdl_local_ai_course_assistant_chunks` if RAG is on |
| **current page** | Full text of the page the learner is reading, capped by `current_page_content_maxchars` | the page record, sent fresh on every turn |
| **history** | Last N user+assistant message pairs from this conversation, capped by `maxhistory` | `mdl_local_ai_course_assistant_msgs` |
| **system 2** | Non-negotiable safety rules (jailbreak resistance, output-format markers, persona-vs-truth precedence), `[SOLA_NEXT]` instruction | `classes/context_builder.php::build_safety_block()` |

The assembler organises sections by category (identity, course context, learner state, behaviour, markers, safety) and drops or truncates the **lowest-priority sections** when the budget is exceeded. Safety guidance is always preserved in full. Identity is preserved in full. The first thing to get truncated is the course-content section, then course-structure, then history. The current-page section gets clamped to `current_page_content_maxchars` *before* the budget check, so it always lands at its configured size up to that cap.

### Budget knobs (Site Admin → Plugins → Local plugins → AI Course Assistant → Advanced → Prompt, voice and display; the two backend retry settings are on Models and keys, under Failover and retries)

| Setting | Default | What it caps |
|---|---:|---|
| **System prompt character budget** (`prompt_budget_chars`) | 12,000 | Total system-prompt size before the user message. The structured builder drops or truncates lowest-priority sections when this budget is exceeded. Higher values let more course content land in-prompt at the cost of more input tokens per turn. |
| **Current page content cap (characters)** (`current_page_content_maxchars`) | 12,000 | Max characters of the current page's text injected as the "Current Page Content" section. Default keeps the prior behaviour where the full page (up to that cap) is sent. Independent of `prompt_budget_chars`: this caps just the page section; the budget caps the whole prompt. Clamped to the range 500 to 12,000. |
| **Max Conversation History** (`maxhistory`) | 20 | Number of recent message pairs (user + assistant) to include in the history section. Higher values give the model more conversational context; lower values cut input cost. |
| **Backend context window (tokens)** (`backend_context_tokens`) (v5.10.0) | 0 | The `max_model_len` of a self-hosted backend, in tokens. 0 means hosted/unlimited (no clamping). When set above 0, SOLA shrinks the character budget above so the prompt plus reserved output and history fit the window, even in token-dense languages. See [Deployment Sizing](Deployment-Sizing) for how this maps to concurrent users, plus the deployment-presets and backend self-test pages. |
| **Backend retry attempts** (`backend_retry_attempts`) (v5.10.0) | 2 | Times to retry a transient backend error (HTTP 429 or 503) before showing the learner an error. Retries happen only before any response text has streamed, so output is never duplicated. Aimed at small self-hosted backends that reject under load. 0 disables. **Range 0 to 10** (v7.6.8): the form refuses anything outside it. |
| **Backend retry maximum wait (seconds)** (`backend_retry_max_wait`) (v5.10.0) | 5 | Upper bound on how long to honor a `Retry-After` header before retrying; otherwise a short exponential backoff is used. **Range 0 to 30** (v7.6.8). Separately, the total time one request may spend waiting between retries is capped at 30 seconds, so no combination of these two can hold a PHP worker for long. A value already stored outside the range, or set outside the form, is brought into range when read. |

The daily auto-tune of the prompt budget (`prompt_budget_auto_tune` and its 03:20 task) was retired in v7.12.0. The upgrade leaves **System prompt character budget** and the budget mode as they were. To tune the budget by hand, open **Prompt metrics + budget recommendation** and press **Apply recommendation**. The button shows when there are at least 30 samples and the recommendation differs from the current budget.

### Section proportions (v5.6.0)

Allocates the system prompt budget across four buckets as percentages summing to 100. Defaults are empirically tuned (see the v5.6.0 release notes for the benchmark methodology).

| Setting | Default | Purpose |
|---|---:|---|
| **Base section weights** (`prompt_section_weights`, JSON) | 10 / 10 / 40 / 40 | JSON object: `{"safety_identity": 10, "course_structure": 10, "course_content": 40, "current_page": 40}`. Leave blank to use defaults. Weights must sum to 100 (±5%). `safety_identity` has a floor of 10%; `current_page + course_content` must be ≥ 40%. Invalid weights silently fall back to defaults. |
| **Context boost mode** (`prompt_context_boost_mode`) | `page_focus` | Automatic per-turn shift toward the current page when one is in scope, or toward course content when no page is selected. `page_focus` (default) shifts ~15 weight points; `aggressive` shifts ~25; `off` disables the shift. |
| **Coach-mode override** (`prompt_section_weights_coach`, JSON) | empty (inherits base) | Optional JSON override applied only during graded-quiz coach mode (`quizmode='coach'`). Useful for forcing heavier `current_page` allocation during quizzes without changing normal-chat defaults. |

How the buckets map to system-prompt sections:

| Bucket | Sections it allocates to |
|---|---|
| `safety_identity` | `base_template`, `security`, `quiz_coach_mode`, `page_grounding_reminder` |
| `course_structure` | `course_topics` |
| `course_content` | `course_content` (full or RAG-retrieved chunks) |
| `current_page` | `current_page_content` |

History is not in this map; `maxhistory` continues to govern message-pair count independently. Learner-state sections (`personalization`, `learner_goals`, `student_profile`, etc.) and behavior sections (`role`, `house_style`, etc.) are not explicitly weighted because they are short and fixed-size; they pass through the assembler at their natural size and fall back to the drop-on-priority safety net under any residual budget pressure.

How the boost works (for `page_focus`, default):
- **pageid > 0 OR quizmode='coach'**: 3 points shifted from `course_structure` and 12 points shifted from `course_content` into `current_page`. Resulting allocation: 10 / 7 / 28 / 55.
- **pageid == 0 AND quizmode != 'coach'**: `current_page`'s 40% is redistributed 70/30 into `course_content` and `course_structure`. Resulting allocation: 10 / 22 / 68 / 0.

### Tuning recipes

| Goal | Setting changes |
|---|---|
| **Reduce per-turn cost on a long course** | Drop `current_page_content_maxchars` to 4,000 (typical pages only need a few thousand chars to be answerable). Drop `prompt_budget_chars` to 8,000. Lower `maxhistory` to 10. Expect 30 to 50% lower per-turn input-token cost. |
| **Improve answer quality on page-specific questions** | Leave `current_page_content_maxchars` at 12,000 (the default). Make sure RAG is on so the course-content section can pull in cross-page references via the chunks table. |
| **Improve answer quality on cross-page questions** | Enable RAG (see RAG-Guide). Raise `rag_topk` to 7 or 8 so more relevant chunks land in-prompt. Keep `prompt_budget_chars` at 12,000+ so the chunks don't get truncated by the budget. |
| **Reduce hallucinations on small courses** | Default settings are fine; the structured builder fits the whole course in 12,000 chars for small courses. |
| **Add longer back-and-forth conversational memory** | Raise `maxhistory` from 20 to 40. Watch input-token cost grow proportionally. |

### Why this is structured rather than a single text blob

The structured-builder pattern replaced an earlier "one big templated string" approach. Two reasons:

1. **Budget pressure is graceful**: dropping the lowest-priority section is safer than truncating the middle of a single blob, which could leave a partial sentence that confuses the model.
2. **Safety guidance survives budget pressure**: identity and the non-negotiable safety rules always land in full, regardless of how much other context gets dropped.

### RAG / Semantic Search

See [RAG-Guide](RAG-Guide) for the full decision tree (when to enable, when not to, what it costs, monitoring queries, common problems, when to migrate off the current MySQL + JSON storage).

The settings in this section:

| Setting | Description |
|---------|-------------|
| Enable RAG (`rag_enabled`) | Master toggle, **on by default** (`settings.php` ships it as 1). Turn it off per-course via the per-course settings page if you want it off for some courses but not others. Because it is on by default, a site that has never touched this setting is indexing content and therefore incurring embedding spend, which is worth knowing when reading the RAG line in the spend panel. |
| Auto-reindex drifted RAG content (`rag_auto_reindex_drifted`) | Daily cron sweep that re-embeds only chunks whose source page changed since the last sweep. Default on; turn off only if your content rewriter triggers the drift sweep too aggressively. |
| Embedding Provider (`embed_provider`) | Provider for generating embeddings. Default `openai`; supports any OpenAI-compatible embedding API. |
| Embedding key source (`embed_key_from`) | "Use the key pasted below" (default), or the key of a provider row from [Providers and keys](#providers-and-keys-v790). A chosen row wins over the pasted key, unless its key is clearly another vendor's (and no base URL is set for Embedding), or the row has its own base URL that isn't the one Embedding sends to. |
| Embedding API Key (`embed_apikey`) | API key for the embedding provider, used when the key source is "Use the key pasted below". Can be different from the chat key. Not required for Ollama. |
| Embedding Model (`embed_model`) | Model name. Default `text-embedding-3-small` (1536-dim, $0.02 per million tokens with OpenAI). |
| Embedding Base URL (`embed_apibaseurl`) | Override the embedding provider's endpoint if using a self-hosted or alternate-region endpoint. |
| Dimensions (`embed_dimensions`) | Embedding vector dimensions. Default 1536. Change only if you switch to a model with a different dimension AND re-index everything. |
| Top K Chunks (`rag_topk`) | Number of chunks to retrieve per query. Default 3 since v6.9.6 (5 before). **Upgrading does not change a stored value** — if this reads 5 on your site, it is stored in `config_plugins` and you need to set it to 3 yourself; Moodle writes the default to the database the first time anyone saves this page, so most configured sites are in that position. A blind A/B over 40 questions found 3 and 5 statistically tied — 11 wins vs 12, 17 ties — while 3 used 31% fewer prompt tokens. Raise it for narrow-chunk courses where the top 3 keeps missing the right passage. |
| Chunk Size (`rag_chunksize`) | Target chunk size in **words**, default **400** (about 530 tokens), with a 50-word overlap between adjacent chunks. Chunking is paragraph-aware (`classes/content_chunker.php`): text is split on blank lines, paragraphs are merged up to the target, and each chunk is prefixed with `[Section] Title:` for retrieval context. Lower (200 to 300) for tightly-scoped quizzy content; raise (500 to 800) for narrative content. Changing this requires a full re-index to take effect on existing courses. |
| Retrieval return scope (`rag_return_scope`) | What to inject for each retrieved hit: `chunk` (default) the matched ~400-word chunk; `window` the matched chunk plus neighbouring chunks from the same page; `page` the whole module page. window/page give the model coherent, complete passages and help most on conversational, multi-part questions, at the cost of a larger prompt (more tokens). **Default `chunk` (off).** See RAG-Guide for the benchmark and when to enable. |
| Retrieval window size (`rag_window_size`) | For `window` scope: neighbouring chunks to include on each side of a match. Default 1. |
| Parent passage cap (`rag_parent_max_chars`) | Max characters for an expanded window/page passage; an over-cap page falls back to a window, then to the single chunk. Default 6000. |
| Enable rerank (`rerank_enabled`) | Two-stage retrieval: re-score the top cosine candidates with a cross-encoder (Voyage rerank-2.5) for a relevance-ordered top-k. **Off by default**; needs a rerank key: a provider row chosen in **Rerank key source** (`rerank_key_from`, for example a `voyage` row), the pasted `rerank_apikey`, or the Voyage embedding key, tried in that order. The single biggest quality gain in our benchmark; falls back to plain cosine if the key is missing or the call fails. |
| Rerank model (`rerank_model`) | Cross-encoder model. Default `rerank-2.5` (Voyage). |
| Rerank candidate window (`rerank_candidates`) | How many cosine top-N candidates feed the rerank stage. **Default 20** (was 50 before v6.9.5). Measured over 1,008 queries: 20 matches 30 on recall (R@3 89.0% vs 89.3%) for a third less cost, and 50 costs 2.5x with no measurable gain. Below 10 recall degrades. Cost scales linearly with this value. |
| Rerank ambiguity threshold (`rerank_margin_threshold`) | Rerank only when the cosine margin between the top-1 and top-3 candidates is below this value, i.e. only when retrieval is ambiguous. Default 0.086, which skips about 30% of queries with no measurable recall loss (and avoids displacing an already-correct top result). Set to 0 to rerank every query. |
| Supplemental courses (`supplemental_courses`) | Course IDs, comma separated, whose indexed content retrieval may also score when answering in **any** course. The case it exists for is an orientation or resource centre: a learner asking about exam policy in MBA603 gets the answer from the Student Resource Center instead of nothing. Nothing extra is embedded, so adding a course here is immediate and free. Hidden courses are dropped (this is not a route around course visibility), SITEID is dropped (the FAQ clause already reaches those chunks), and the list is capped at 5 because every listed course is loaded and scored on every retrieval. A per-course value **replaces** this list rather than adding to it, and the per-course field is gated on `moodle/site:config` for the same reason `apibaseurl` is: the only validation the ids get is `visible = 1`, which in Moodle means "listed in the catalogue", not "this user may read it". Ids are per site: the same orientation course is 16 on Degrees and 506 on Learn. |

### Off Topic Detection
| Setting | Description |
|---------|-------------|
| Enable | Turn on off topic message detection |
| Max Off Topic | Number of off topic messages before action |
| Action | Warn or end session |
| Lockout Duration | How long to lock out after session end |

### Wellbeing & Safety
| Setting | Description |
|---------|-------------|
| Enable Distress Detection | Detect crisis language and provide resources |

### Study Planning & Reminders
| Setting | Description |
|---------|-------------|
| Enable Study Plans | Allow students to create study plans |
| Email Reminders | Enable email based study reminders |
| WhatsApp Reminders | Enable WhatsApp delivery |
| WhatsApp API URL | WhatsApp Business API endpoint |
| WhatsApp Token | API authentication token |
| WhatsApp Sender | Sender phone number |
| Blocked Countries | Countries excluded from WhatsApp service |
| Inactivity Reminders | Nudge inactive students |

### Branding
| Setting | Description |
|---------|-------------|
| Institution Name | Name of your institution (default: "Your Institution"); used in system prompt, avatar labels, and AI insights |
| Display Name | Full name shown in widget header |
| Short Name | Abbreviated name |
| Welcome Message | Message on first visit |
| Chat Greeting | Greeting at start of each session |
| Display Mode | Widget or drawer |
| Position | Bottom right, bottom left, top right, top left |
| Avatar | Choose from 10 avatar options |
| Avatar Border Color | Border color for avatar |
| Avatar Fill Color | Background fill for avatar |

### Voice Mode (OpenAI Realtime)
| Setting | Description |
|---------|-------------|
| Enable Realtime | Turn on WebSocket voice mode |
| Voice and TTS key source (`realtime_key_from`) | "Use the key pasted below" (default), or the OpenAI row from [Providers and keys](#providers-and-keys-v790). Choosing the row also turns on the speak button, the Conversation Practice chip (for courses that enable it) and the speech-to-text fallback. Hidden while Voice Mode is off. |
| Realtime API Key | OpenAI API key for Realtime, the speak button and speech-to-text, used when the key source is "Use the key pasted below" |
| Voice | Voice selection (alloy, echo, fable, onyx, nova, shimmer) |

### Plugin Updates
| Setting | Description |
|---------|-------------|
| GitHub Token | Personal access token for private repo updates |

### CDN / Frontend Delivery
| Setting | Description |
|---------|-------------|
| CDN Base URL | Base URL where `sola.min.js` and `sola.min.css` are hosted (e.g. `https://your-org.github.io/sola-cdn`). Leave empty to use local plugin files. |
| CDN Asset Version | Version string appended to CDN URLs for cache busting. Update after each CDN deploy (e.g. `3.3.0` or a commit hash). |

When a CDN URL is configured, the plugin loads its frontend JS and CSS from the CDN instead of Moodle's AMD loader. This allows frontend updates to ship without a Moodle plugin upgrade. The PHP backend, database schema, and settings remain in the Moodle plugin. Clear the CDN URL to revert to local files at any time.

### Integrity Monitoring
| Setting | Description |
|---------|-------------|
| Enable | Run daily automated health checks |
| Report Email | Email address for failure notifications |

### Student Surveys
| Setting | Description |
|---------|-------------|
| Enable Surveys | Master toggle for the in chat survey feature |
| Survey Frequency | How often to show the survey: once, monthly, quarterly, or unlimited |
| Trigger After Messages | Number of chat messages before showing the survey |
| Edit Survey Questions | Link to the survey question editor page where you can customize questions (multiple choice, rating, long text), reorder them, set per course overrides, and preview the survey. A rating scale must run from 1 to 10 with the low end first (v7.6.5); the editor refuses a scale entered backwards or outside that range, because it would render a question with no buttons. |

### Usability Testing
| Setting | Description |
|---------|-------------|
| Enable Usability Testing | Master toggle for the usability testing feature |
| External Form URL | Optional URL for external testing form; supports `{{userid}}`, `{{courseid}}`, `{{messages}}`, `{{session_minutes}}` placeholders |
| Edit Tasks | Link to the task editor page where you can customize tasks (action+rate, multiple choice, free response), reorder them, set per course overrides, and preview |

### Analytics Export
| Setting | Default | Description |
|---------|--------:|-------------|
| Redash API Key (`redash_api_key`) | empty | API key for external analytics platforms. Provides read only access to usage data, feedback, and cost analytics via `/redash_export.php`. Leave blank to disable. Stored as a password field, so rotations are masked in `mdl_config_log`. |
| **Export lookback window (days)** (`redash_export_window_days`) (v6.9.5) | 90 | How far back `redash_export.php` reaches when the caller does not pass a `since` timestamp. Before v6.9.5 an absent `since` meant every row ever recorded, so a data source that forgot the parameter pulled the full history on every run. A caller can still request any window it wants, and an explicit `since=0` still means all time. Set this to 0 to restore all-time as the default. |
| **Allow de-anonymized export** (`redash_allow_deanonymized`) (v6.9.5) | off | When off, a request carrying `anonymize=0` is refused with HTTP 403 and learners always appear as pseudonyms. Turn it on only if an external report genuinely needs real learner names. |
| Allowed CORS origin (`redash_allowed_origin`) | empty | Leave empty, which is the recommended setting: the export is fetched server to server and needs no browser CORS header. Set a single exact origin (for example `https://redash.example.org`) only if a browser-based dashboard must read the export directly. Never a wildcard, which would let any web page fetch bulk learner data if it learned the key. |

The de-anonymized toggle deserves a second look before you enable it: the export authenticates with a shared API key, not with a signed-in administrator, so anyone holding that key can retrieve real learner names once the toggle is on. De-anonymized requests are audit-logged with the requesting IP whether the toggle is on or off.

## Data Retention (v3.9.12)

| Setting | Description |
|---------|-------------|
| Audit log retention (days) | Daily scheduled task at 04:30 purges `local_ai_course_assistant_audit` rows older than this. Default 365. 0 disables the task. |
| Conversation retention (days) | Daily scheduled task at 04:45 purges conversation and message rows whose `timemodified` is older than this. Default 730. 0 disables the task. |

## SSRF trusted-endpoints allowlist (v3.9.28)

| Setting | Description |
|---------|-------------|
| SSRF trusted endpoints | Multi-line textarea, default empty. Each non-empty, non-comment line is parsed as a URL. When a provider URL's scheme + host + port matches an entry, `security::is_safe_provider_url()` bypasses the loopback / private-IP / https-only checks for that endpoint. Used by operators running self-hosted LLMs on the same VPC as Moodle (Ollama on `localhost`, vLLM on a private IP). Every other private and reserved range is still rejected by default, so the cloud-metadata SSRF surface remains closed. Lines beginning with `#` are comments. Match is exact on scheme + host + port; any path on the configured line is ignored. Example: a single line `http://localhost:11434` lets the OpenAI-compatible driver point at a local Ollama server. |

## xAI Realtime Proxy (v3.9.13, Worker edition v3.9.14)

| Setting | Description |
|---------|-------------|
| xAI Realtime proxy URL | Public `wss://` URL of the Cloudflare Worker deployed from `services/xai_rt_proxy/`. When set together with the JWT secret, xAI voice routes through the Worker and the master xAI API key never reaches the browser. Leave empty to disable xAI Realtime; OpenAI Realtime is unaffected. |
| xAI Realtime proxy JWT secret | HS256 shared secret used to sign short lived session tokens. Must match the `MOODLE_JWT_SECRET` secret set on the Cloudflare Worker via `wrangler secret put MOODLE_JWT_SECRET`. Rotate periodically. |

## New Admin Pages (v3.9.11 to v3.9.14)

Three standalone admin pages were added under the SOLA admin tree. All three require `moodle/site:config`.

| Page | URL | Purpose |
|------|-----|---------|
| Learner data export and purge | `/local/ai_course_assistant/admin_user_data.php` | Look up a learner by user id, preview row counts across 11 SOLA tables, export as JSON, or purge with two step confirmation. Operational path for a GDPR Article 15 or Article 17 request. Audit logged. |
| Vendor DPA status | `/local/ai_course_assistant/vendor_dpa.php` | Color coded table showing training opt out posture, DPA status, retention window, and tier ceiling for every provider driver. Read only; data lives in `classes/vendor_registry.php`. |
| SOLA Privacy Notice | `/local/ai_course_assistant/privacy.php` | Learner facing canonical privacy notice referenced by the Saylor AI use policy. Accessible without `moodle/site:config` — any logged in user can view. |

## Cost controls (v3.9.5 to v3.9.9)

| Setting | Description |
|---------|-------------|
| Spend Guard caps | Site, course, and per-capability caps. Period-aligned (daily, weekly, monthly). 60s MUC cache. Hits at 80%, 95%, and 100% email the configured admin address. When the active provider hits its cap, the failover chain promotes the next provider on the list for that capability. |
| LLM Optimizer weights | Composite cost-and-quality ranking. Default weights bias toward cost; raise the quality weight to favour providers with higher thumbs-up rates. Monthly spend projection visible on the Token Cost page. |
| Providers and keys table | Per-provider key, models, temperature and base URL, used by failover, the admin LLM picker and the provider benchmark. See [Providers and keys](#providers-and-keys-v790). |
| Voice provider registry | Active provider chosen separately for Realtime, TTS, and STT (was a single field pre-v3.9.5). |

## Which spend cap applies (v7.3.1)

**The most specific cap that is set wins.** Caps do not stack, and they are not
combined by taking the lowest. The first one found in this order is the cap that
applies, and it replaces the others entirely:

| Order | Cap | Scope | Set in |
|------:|-----|-------|--------|
| 1 | Per-course cap | One course | Course settings → *Monthly spend cap for this course* |
| 2 | Per-capability cap | Site-wide, one capability (chat / voice / rag; `spend_cap_analytics` is stored but never enforced) | `spend_cap_chat`, `spend_cap_voice`, `spend_cap_rag`, `spend_cap_analytics` |
| 3 | Per-course default | Site-wide, applied to every course with no cap of its own | `spend_cap_per_course_default` |
| 4 | Site cap | Used when none of the above is set: one course's chat spend, site-wide voice spend, or site-wide retrieval spend (it is not a site total, see below) | `spend_cap_site` |

The rule exists so the setting is predictable: the number you type on a course is
the number that applies to that course. You do not have to reason about whether a
site-wide figure is silently overriding it.

An unset cap reads as 0, and 0 means unlimited — so an unset cap is skipped rather
than treated as "cap everything at zero".

**What a cap is compared with (checked against the code on 2026-10-19, true on every version from 7.3.1).** Nothing adds up the whole site. A cap that applies to chat in a course is compared with that one course's chat spend. The site cap, when it is the one that applies, is compared with one course's chat spend for a course, with site-wide voice spend for voice, and with site-wide embedding and rerank spend for retrieval. So `spend_cap_site` does not stop a site whose spend is spread over many courses, and the help text "Total USD cap across all courses and capabilities" is not what the code does. Two more facts: setting `spend_cap_chat` replaces the per-course default for chat in every course, and `spend_cap_analytics` is shown on the dashboard but never enforced.

**What happens when a cap trips (v7.12.1).** With a backup provider on the `spend_failover_chain` list, chat moves to the first `chat:` line and uses that backup row's own model and base URL (a row with no model of its own uses its provider's default model; before 7.12.1 the main model name went with the call, so a backup from another vendor was asked for a model it doesn't have). The backup is not capped, so everything that builds its provider the standard way in that course (chat, quizzes, essay scoring, the mastery classifier, premium escalation, Soapbox slide and gesture vision) answers and spends on the backup vendor until the period ends. With no backup, learners get "SOLA spend cap reached for this period; no failover provider configured." A tripped retrieval cap drops course passages from every answer without telling the learner. Alerts go out at 80%, 95% and 100% once per level per period, to `spend_notify_emails` or, when that is empty, to every site administrator.

Two things this corrects, both shipped in v7.3.1:

- **Per-course caps did nothing at all before this release.** The guard read the
  value from a config array that never contained it, and there was no database
  column to store it and no field to set it. Every course silently fell through to
  the site-wide default. If you set per-course caps on an earlier version, they were
  not being enforced — check them after upgrading, because now they will be.
- **A site-wide capability cap used to beat an explicit per-course cap**, which is
  the least specific setting winning over the most specific.

## RAG spend cap enforcement (v6.9.5)

The RAG cap (`spend_cap_rag`, falling through to `spend_cap_site` when unset) now enforces rather than only reporting. Two things stop when the cap is exceeded:

| Path | Behaviour once the cap is exceeded |
|------|-------------------------------------|
| Retrieval (`classes/rag_retriever.php`) | Query embedding and the rerank pass are skipped, so retrieval returns no context. Chat keeps answering, it just answers without citations. This is the same degraded path already taken when the index is empty or an embedding call fails. |
| Indexing (`classes/content_indexer.php`) | The run stops embedding. A cap-stopped run deliberately does **not** prune the existing index: the run is incomplete, so pruning would delete chunks that are still valid. |

Two things worth knowing before you read this as a behaviour change on your site:

- It is inert unless a cap is actually set. An unset cap reads as 0, and 0 means unlimited.
- Before v6.9.5 the RAG line in the admin spend panel always read $0.00 no matter how much indexing had run, because the query behind that figure could never match a row. If your RAG spend suddenly looks non-zero on this release, that is the reporting defect being fixed, not new spend.

## Credential settings and the config log (v6.9.5)

| Setting | Change |
|---------|--------|
| **Soapbox storage access key ID** (`soapbox_storage_key`) | Changed from a plain text field to a password field (`admin_setting_configpasswordunmask`). Moodle only writes `********` into `mdl_config_log` for password-type settings, so as a text field every value this setting had ever held stayed readable in a table that is never purged. Its sibling `soapbox_storage_secret` was already declared correctly. The same defect was fixed for `redash_api_key` in PR #174. |

No action is required on your side beyond being aware that historical values written before this release are still in `mdl_config_log` in the clear. Treat any access key ID saved on an earlier version as exposed and rotate it.

**Follow-up in v7.9.0.** Moodle's own encrypted-password setting, which every SOLA secret uses, wrote the whole encrypted value into `mdl_config_log` when saved on a settings page. SOLA's secret fields now write `********` there, and the Providers and keys and Voice providers tables write it in their key column. Rows written before 7.9.0 are still in the log. Run `php local/ai_course_assistant/admin/cli/audit_config_log_secrets.php` to list them. It covers every plugin on the site, prints no values, and exits 1 when it finds any. Add `--redact` to overwrite them, or `--ids=` for chosen rows: a table row loses only its key column, and any other row is overwritten whole. Besides settings whose names sound like a credential, it now reports every setting this plugin lists as a secret (the two anomaly-digest webhook URLs, which were logged raw before 7.9.0, among them) and the two key tables. It skips table lines that start with `#` and doesn't look at a table row's base URL, so check those by hand. Redacting isn't rotating: treat any key it lists as disclosed.

## Mastery and instructor analytics (v3.9.17 to v3.9.20)

| Setting | Default | Description |
|---------|--------:|-------------|
| Per-course `mastery_enabled_course_<id>` | off | Server-side mastery tracking against course objectives. Quizzes and practice scores tag each answer with the objective the AI matched it to. |
| Per-course `mastery_chip_course_<id>` | off | Mastery progress chip rendered in chat, learner-facing. |
| Per-course `mastery_dashboard_course_<id>` | off | Learner-facing Progress tab with per-objective mastery. |
| Per-course `digest_email_enabled_course_<id>` | off | Weekly instructor digest emails (Monday 09:00 server time, HTML + plain text). |
| Per-course `socratic_mode_course_<id>` | off | Assistant leads with guiding questions instead of direct answers. |

## Outcomes reporting (WSCUC, v6.8.28)

| Setting | Default | Description |
|---------|--------:|-------------|
| Outcome benchmark, site default (`outcomes_benchmark_default`) | 70 | Percentage of mastery an assessed student must reach to count as having "met" a course outcome in the outcomes report. This is the reporting standard, distinct from `mastery_threshold` (0.75), which drives in-tutor coaching. |
| Per-outcome benchmark override (`outcomes_benchmark_obj_<id>`) | (site default) | Optional per-outcome override; falls back to the site default when unset. |

The report is at `/local/ai_course_assistant/outcomes_report.php?courseid=<id>` (course-nav link, requires `local/ai_course_assistant:viewanalytics`): a per-outcome table of benchmark, students assessed, students who met it, and percent met, with a CSV export for accreditation reporting. It reads the same objective/mastery signal as the instructor dashboard and is fed by quizzes and rubric-scored Soapbox presentations alike. See [Mastery Tracking](Mastery-Tracking).

## Pedagogy and accessibility (v3.9.21 to v3.9.26)

| Setting | Default | Description |
|---------|--------:|-------------|
| Per-course `flashcards_enabled_course_<id>` | off | Spaced-repetition flashcards starter and standalone review page. |
| Per-course `worked_examples_enabled_course_<id>` | off | Worked-examples-with-fading starter. |
| Per-course `essay_feedback_enabled_course_<id>` | off | Essay feedback standalone page (`essay_feedback.php`). |
| Per-course `code_sandbox_enabled_course_<id>` | off | Pyodide-based in-browser Python sandbox at `sandbox.php`. Also needs the **Pyodide runtime location** (`code_sandbox_pyodide_baseurl`, on the Features page): empty by default since v7.6.0, and the sandbox stays off until it is set. |
| Settings panel — dyslexia-friendly font | learner-controlled | Lexend stack with bumped letter-spacing and line-height; persists per learner in localStorage. |
| Settings panel — high-contrast theme | learner-controlled | Stark black/white with yellow focus rings. |
| Settings panel — reading level | Default | Plain language ~6th grade or ~high school; flows through SSE into the system prompt. |

## Privacy notice override (v3.9.16)

| Setting | Description |
|---------|-------------|
| Privacy notice override (HTML) | Optional HTML editor. When set, the learner-facing privacy notice at `/local/ai_course_assistant/privacy.php` renders this content in place of the default branded text. Lets operators drop in a Legal-reviewed notice without touching code. Leave blank to use the default. |

## First-run consent and support escalation (v5.10.x)

| Setting | Description |
|---------|-------------|
| First-run consent banner | The banner shown on a learner's first use (gated on the `aica_sola_consent_given` user preference) presents the notice in a scrollable region; the Accept button stays disabled until the learner scrolls to the bottom (v5.10.1, corrected in v5.10.2). It unlocks immediately when the notice is short enough to need no scrolling, and is keyboard-operable. The banner text now discloses that requesting human help may share the conversation with the support desk. |
| **Require consent before support escalation** (`zendesk_require_consent`) (v5.10.1) | Default on. When on, SOLA escalates a conversation to the Zendesk support desk only after the learner has accepted the first-run consent notice (which discloses the support sharing). Turn it off only if you obtain that consent some other way; with it off, escalations send immediately. Has no effect unless Zendesk escalation is enabled. |

## New Admin Pages (v3.9.15 to v3.9.26)

Standalone pages added since the v3.9.11–v3.9.14 batch. All admin pages require `moodle/site:config`.

| Page | URL | Purpose |
|------|-----|---------|
| Objectives Admin | `/local/ai_course_assistant/objectives_admin.php?courseid=<id>` | Define per-course learning objectives with title, description, and upstream prerequisites (v3.9.25). Required before mastery tracking has anything to attach to. |
| Instructor Dashboard | `/local/ai_course_assistant/instructor_dashboard.php?courseid=<id>` | Per-course aggregate metrics for instructors and instructional designers. Mastery, most-asked topics, confusion heatmap, engagement gap, helpful/unhelpful rates. Show-real-names toggle is FERPA audit-logged. Requires `local/ai_course_assistant:viewanalytics`. |
| Flashcards | `/local/ai_course_assistant/flashcards.php?courseid=<id>` | Learner-facing spaced-repetition review. Requires `local/ai_course_assistant:use`. |
| Essay Feedback | `/local/ai_course_assistant/essay_feedback.php?courseid=<id>` | Learner-facing essay scoring against a four-criterion rubric. Requires `local/ai_course_assistant:use`. |
| Code Sandbox | `/local/ai_course_assistant/sandbox.php?courseid=<id>` | Learner-facing in-browser Python runtime via Pyodide, loaded from the admin-configured runtime location (no default; see above). Requires `local/ai_course_assistant:use`. CSP intentionally relaxed on this page only. A failing program shows the learner the full Python traceback (v7.6.9; before that it showed only "PythonError"). |
| Testing Environment | Admin tree → Demo Admin | Seeds a hidden course with fake learners and synthetic chat history. One click. |
| Update Admin | Admin tree → Plugin Updates | Internal release tracking and self-update orchestration. |
| Survey Editor | Admin tree → Survey Editor | Question editor for the in-chat survey. Drag-reorder, per-course overrides, live preview. |
| Usability Testing Editor | Admin tree → Usability Testing Editor | Task set editor (action+rate, multiple choice, free response). |
| Rubric Editor | Admin tree → Rubric Editor | Practice scoring rubric editor. |
| Backend Self-Test | `/local/ai_course_assistant/backend_selftest.php` | On-demand live check of the configured AI backend (v5.10.0): a tiny chat round-trip, automatic detection of the context window via `/v1/models` and comparison to `backend_context_tokens`, the prompt-budget floor, and (when RAG is on) an embedding round-trip. Network calls run only when you press Run. |
| Deployment Presets | `/local/ai_course_assistant/deployment_profile.php` | Apply a recommended bundle of settings (v5.10.0) for a self-hosted small-context backend or restore hosted large-context defaults. Apply-once: values are written into the normal settings and stay editable. |

## Adaptive Learning Engine surfaces (v3.9.33+, v4.0 cut pending)

| Setting | Default | Effect |
|---------|--------:|--------|
| Adaptive quiz mode | (auto) | Quiz Me setup panel exposes "Adaptive — focus on my weak spots" whenever the course has objectives defined. No separate admin toggle; gated on the existing `mastery_enabled_course_<id>` plus the presence of objectives. |
| Focus-next starter (`focus-next`) | (auto) | Built-in conversation starter "What should I focus on?" appears when mastery is enabled and at least one objective is defined on the course. No separate admin toggle. |
| Per-learner digest opt-in (`local_ai_course_assistant_digest_optin_<courseid>`) | unset | User preference, not a course-author setting. Set by the soft prompt above the chat starters on first visit, or by the per-user data page. The scheduled task `learner_weekly_digest` (Mondays 09:15 server time) only emails learners with this set to `'1'`. |
| `learner_weekly_digest` scheduled task | always-on, opt-in driven | Runs Mondays 09:15. Iterates every (learner, course) pair where the digest opt-in pref is `'1'`, mastery is enabled, and the learner is enrolled. No course-author toggle to disable across an institution; admins can disable the task itself via the standard scheduled-task admin if needed. |

See [Adaptive Learning Engine](Adaptive-Learning-Engine) for the end-to-end picture and [Mastery Tracking](Mastery-Tracking) for the underlying schema and scoring constants.

## Backup checks, alerts and audit access (v7.8.8)

**Failover backup checks.** Site administration > Plugins > Local plugins > AI Course Assistant lists the failover chain (lines such as `chat:openai`) and the Providers and keys table (one row per provider: key, models, temperature, base URL). The plugin now checks them:

- **After you save** either setting, or the per-call failover switch, a notice lists problems that need no network: a chain line with no row or no key (it is skipped at runtime), per-call failover on with no backup at all, and a model written with capitals or spaces on a hosted provider (write `gpt-4o-mini`, not `GPT-4o-mini`; a display name can fail every real failover while the admin LLM picker still works).
- **Daily** (scheduled task "Check the failover backup providers", 04:25) and **on demand** (`php local/ai_course_assistant/admin/cli/verify_failover.php`, add `--settings-only` to skip the requests), each chat backup gets one tiny real request. It is built by the same code a failover uses, so the model goes out exactly as typed. Each result is a `failover_probe` row in the audit log. The task is skipped while an emergency control is active. Each probe costs a few tokens and is not counted in token analytics or spend caps. It tests the site-level settings only: a course with its own provider is not probed.
- **Reports > Status** shows "AI Course Assistant backup providers": a settings problem or one failed check is a warning, two failed checks in a row is an error, and a backup you have since removed or corrected is not reported until the next check.

**Course keys.** Reports > Status also shows "AI Course Assistant course keys", listing any course whose saved key clearly belongs to a different provider than the one it uses (a Claude key under Gemini, for example). Saving a course's AI settings refuses such a key and removes a stored one that no longer fits, with a notice. Courses with their own base URL are never checked.

**Unanswered-question alert** (Site administration > Plugins > Local plugins > AI Course Assistant, off by default). It emails `spend_notify_emails` (or the site administrators) once a day when learners ask and do not get answers:

| Setting | Default | What it does |
|---|---|---|
| `unanswered_check_enabled` | off | Turns the check (every two hours) on |
| `unanswered_window_hours` | 6 | How far back it looks |
| `unanswered_min_questions` | 5 | Questions a course needs before its answer rate is judged |
| `unanswered_min_answer_rate` | 0.5 | A course answering fewer than this share of questions is failing |
| `unanswered_min_failed_turns` | 3 | Failed replies anywhere on the site in the window that raise the alert by themselves; 0 turns this test off |

A reply that failed at the provider counts as failed, not as an answer. A chat stopped on purpose (the emergency pause) or refused by a limit before any provider was reached is stored as blocked and counts as neither. The email lists failed replies per course and the most common provider message.

**Audit log access.** `audit_log.php` opens for anyone with `moodle/site:config` or the new capability `local/ai_course_assistant:viewaudit` ("View the AI tutor audit log"). No role has the new capability by default; grant it at the system level to a monitoring account that should read the log without being able to change settings. It has no menu link, so give that account the page address.

## Settings usage report (CLI) (v7.10.0)

`admin/cli/settings_usage_report.php` reports, for the site it runs on, which SOLA settings are still at their default and which were changed. Run it from the Moodle root as the web server user:

```bash
sudo -u www-data php local/ai_course_assistant/admin/cli/settings_usage_report.php [--json] [--per-course] [--tables]
```

Every setting is listed as one of `default`, `changed`, `secret set`, `secret unset` or `not stored`. The plain-text report gives a summary count, then one line per changed setting and per secret that is set.

| Option | What it adds |
|--------|--------------|
| `--per-course` | Counts of per-course override settings and per-course config rows |
| `--tables` | Exact row counts for each table the plugin owns |
| `--json` | Prints the whole report as JSON instead of text, for a script to read |

**It never prints a value or a secret.** It compares each stored value with the registered default by hash, so a changed setting shows only its name, and a secret shows only whether one is set. It changes nothing and removes nothing. It exists so a later release can remove settings on evidence, not guesses: run it on a site and you know which settings anyone has ever touched.

## Finding and rotating an API key (CLI) (v7.11.0)

`admin/cli/rotate_key.php` shows every place SOLA stores an AI key and replaces one key in all of them at once. It covers the rows of Providers and keys, the five pasted-key settings (Embedding, Rerank, the embedding migration target, Realtime and self-hosted speech-to-text), the Voice providers rows, the legacy `apikey` setting, and the key saved on each course's own AI settings page. Run it from the Moodle root as the web server user:

```bash
php local/ai_course_assistant/admin/cli/rotate_key.php --list
read -rs SOLA_NEW_KEY; export SOLA_NEW_KEY    # hidden prompt, nothing is echoed
php local/ai_course_assistant/admin/cli/rotate_key.php --old-last4=ab12            # dry run, changes nothing
php local/ai_course_assistant/admin/cli/rotate_key.php --old-last4=ab12 --apply    # replace it everywhere
```

`--list` prints each key as a fingerprint and its last four characters, with the vendor and every place that holds it, and never a key. Name the old key with `--old-last4=` or, when two keys share an ending or a key is under 12 characters, with `--old-fingerprint=` from the list. Without `--apply` it's a dry run: it prints the places it would change and stops. With `--apply` it replaces the key in every place in one database transaction, re-syncs the `apikey` copy of the default provider's key when a Providers and keys row or `apikey` held it, reads the stores back, and writes one `key_rotated` audit row (last four characters and counts, never a key).

**Where the new key comes from.** An environment variable (`SOLA_NEW_KEY`, or another name with `--new-key-env=NAME`) or the first line of piped standard input with `--stdin`. Never the command line. If sudo drops your variable, pipe it in: `printf '%s\n' "$SOLA_NEW_KEY" | sudo -u www-data php ... --stdin`.

**What it refuses, changing nothing.** A key on the command line (`--new-key`, `--key`, `--apikey` and similar), any unknown option, and `--stdin` on a terminal, where the key would show as you type. An old key that matches no stored key, or more than one (it lists their fingerprints). A new key outside printable ASCII, shorter than 8 or longer than 512 characters, or the same as the old one. A new key whose prefix names another vendor than a place it would go into (for example a Claude key for an OpenAI row). Any place forced in `config.php`, which the command can't write: the dry run prints `FORCED IN config.php`, so put the new key there first and run it again. If any write fails, everything is rolled back.

**Reports > Status.** The check "AI Course Assistant key places" lists each key stored in two or more places, by its last four characters and the places that hold it. The automatic `apikey` copy doesn't count as a place. It's always INFO, advice and not a fault.

It handles AI provider keys only, and it doesn't revoke the old key at the vendor: check that SOLA still answers, then do that yourself. Saylor's Learn and Degrees sites are on 7.5.7, which doesn't have it.

## Per Course Settings

Per course settings override global defaults. Access via **Course > Settings > AI Course Assistant** (requires `local/ai_course_assistant:manage` capability).

Available overrides: enabled, provider, API key, model, base URL, system prompt, temperature.

Since v7.10.0, **base URL, system prompt, temperature and the monthly spend cap** sit under a closed **More options** section on the course's AI settings page, because almost no course changes them. The section opens by itself when one of the four already has a value. Provider, API key and model stay at the top, and the form saves the same fields as before.

Plus 14 per-course feature toggles, all default off:

- `rag_enabled_course_<id>` — RAG semantic retrieval
- `english_lock_course_<id>` — force English replies
- `sola_voicetab_course_<id>` — voice tab in widget
- `sola_autoopen_course_<id>` — auto-open drawer on first visit
- `socratic_mode_course_<id>` — Socratic prompting style (v3.9.20)
- `digest_email_enabled_course_<id>` — weekly instructor digest (v3.9.20)
- `mastery_enabled_course_<id>`, `mastery_chip_course_<id>`, `mastery_dashboard_course_<id>` — mastery tracking surfaces (v3.9.17–v3.9.18)
- `flashcards_enabled_course_<id>` — spaced-repetition flashcards (v3.9.23)
- `worked_examples_enabled_course_<id>` — worked-examples starter (v3.9.23)
- `essay_feedback_enabled_course_<id>` — essay feedback page (v3.9.25)
- `code_sandbox_enabled_course_<id>` — Pyodide sandbox (v3.9.26)
- `sola_usertesting_course_<id>` — usability testing tasks

Leave any provider field blank to inherit the global setting.

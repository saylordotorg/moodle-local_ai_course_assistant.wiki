# Admin Settings

Since v3.4.5, settings are organized into 7 pages under a single **AI Course Assistant** category:
**Site administration > Plugins > Local plugins > AI Course Assistant**.

The 7 settings pages are:

| Page | What it configures |
|------|--------------------|
| **General** | Plugin enable toggle, remote config URL, version banner |
| **AI Provider & Models** | Provider choice, API key, model, temperature, system prompt, max tokens, history limit, starter editor link, token analytics link |
| **Content & RAG** | RAG toggle, embedding provider and API, chunk and top-k tuning, performance content caps, RAG admin link |
| **Safety & Moderation** | Quiz hide, off-topic detection, wellbeing, integrity checks |
| **Engagement** | Study plans, email and WhatsApp reminders, voice and realtime mode, student surveys, usability testing, practice scoring rubrics |
| **Branding & UI** | Institution name, display name, welcome message, chat greeting, display mode, position, avatar, colors |
| **Integrations & Delivery** | FAQ and Zendesk, Redash export, CDN frontend delivery, plugin self-update |

Plus 7 editor and tool pages (Starter Editor, Survey Editor, Usability Testing Editor, Rubric Editor, RAG Index, Plugin Updates, Integrity Checks) all listed under the same **AI Course Assistant** category.

Admin display names carry no institution specific prefix so the plugin reads cleanly for institutions that rebrand via the Branding & UI page. The student facing widget header respects the `Short Name` admin setting, which defaults to a generic placeholder and can be overridden per install or per course.

## Global Settings

### Enable/Disable
- **Enable plugin**: Master on/off switch for the entire plugin

### AI Provider & Conversation
| Setting | Description |
|---------|-------------|
| Provider | One of 11 providers (see table below) |
| API Key | Provider API key |
| Model | Leave blank to use the provider's default (see table below). Override only when needed. If a model is misspelled or deprecated, the plugin automatically falls back to the default. |

#### Provider Defaults & Costs

| Provider | Default Model | Input $/M tokens | Output $/M tokens | Free Tier? |
|----------|--------------|------------------:|-------------------:|:----------:|
| OpenAI | `gpt-4o` | $2.50 | $10.00 | No |
| Claude (Anthropic) | `claude-sonnet-4-20250514` | $3.00 | $15.00 | No |
| DeepSeek | `deepseek-chat` | $0.14 | $0.28 | No |
| Google Gemini | `gemini-2.5-flash` | $0.10 | $0.40 | Yes |
| Mistral AI | `mistral-large-latest` | $2.00 | $6.00 | Limited |
| Groq | `llama-3.3-70b-versatile` | $0.59 | $0.79 | Yes |
| OpenRouter | `openai/gpt-4o` | Varies | Varies | No |
| xAI (Grok) | `grok-3` | $3.00 | $15.00 | No |
| MiniMax | `MiniMax-Text-01` | $0.50 | $0.50 | No |
| Ollama | `llama3` | Free | Free | Local |
| Custom | (user-defined) | — | — | — |
| API Base URL | Custom endpoint URL (required for Custom provider) |
| Temperature | Response creativity (0.0 to 1.0) |
| System Prompt | Base instructions for the AI |
| Max Tokens | Maximum response length |
| History Limit | Number of conversation pairs to include as context |

### Conversation Starters
Link to the dedicated starter configuration page where you define:
- Starter label text
- Icon selection
- Conditional visibility rules
- Prompt placeholders

### RAG / Semantic Search
| Setting | Description |
|---------|-------------|
| Enable RAG | Master toggle for retrieval augmented generation |
| Embedding Provider | Provider for generating embeddings |
| Embedding API Key | API key for embedding provider |
| Embedding Model | Model for embeddings (e.g. `text-embedding-3-small`) |
| Embedding Base URL | Custom embedding endpoint |
| Dimensions | Embedding vector dimensions |
| Top K Chunks | Number of chunks to retrieve per query |
| Chunk Size | Size of content chunks for indexing |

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
| Realtime API Key | OpenAI API key for Realtime |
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
| Edit Survey Questions | Link to the survey question editor page where you can customize questions (multiple choice, rating, long text), reorder them, set per course overrides, and preview the survey |

### Usability Testing
| Setting | Description |
|---------|-------------|
| Enable Usability Testing | Master toggle for the usability testing feature |
| External Form URL | Optional URL for external testing form; supports `{{userid}}`, `{{courseid}}`, `{{messages}}`, `{{session_minutes}}` placeholders |
| Edit Tasks | Link to the task editor page where you can customize tasks (action+rate, multiple choice, free response), reorder them, set per course overrides, and preview |

### Analytics Export
| Setting | Description |
|---------|-------------|
| Redash API Key | API key for external analytics platforms. Provides read only access to usage data, feedback, and cost analytics via `/redash_export.php`. Leave blank to disable. |

## Data Retention (v3.9.12)

| Setting | Description |
|---------|-------------|
| Audit log retention (days) | Daily scheduled task at 04:30 purges `local_ai_course_assistant_audit` rows older than this. Default 365. 0 disables the task. |
| Conversation retention (days) | Daily scheduled task at 04:45 purges conversation and message rows whose `timemodified` is older than this. Default 730. 0 disables the task. |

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

## Per Course Settings

Per course settings override global defaults. Access via **Course > Settings > AI Course Assistant** (requires `local/ai_course_assistant:manage` capability).

Available overrides: enabled, provider, API key, model, base URL, system prompt, temperature.

Leave a field blank to inherit the global setting.

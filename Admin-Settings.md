# Admin Settings

All settings are under **Site Administration > Plugins > Local plugins > AI Course Assistant**.

## Global Settings

### Enable/Disable
- **Enable plugin**: Master on/off switch for the entire plugin

### AI Provider & Conversation
| Setting | Description |
|---------|-------------|
| Provider | Claude, OpenAI, DeepSeek, Ollama, Minimax, or Custom |
| API Key | Provider API key |
| Model | AI model identifier (e.g. `claude-sonnet-4-20250514`, `gpt-4o`) |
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
| Institution Name | Name of your institution (default: "Saylor University"); used in system prompt, avatar labels, and AI insights |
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

## Per Course Settings

Per course settings override global defaults. Access via **Course > Settings > AI Course Assistant** (requires `local/ai_course_assistant:manage` capability).

Available overrides: enabled, provider, API key, model, base URL, system prompt, temperature.

Leave a field blank to inherit the global setting.

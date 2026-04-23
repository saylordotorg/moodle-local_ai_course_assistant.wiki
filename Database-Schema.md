# Database Schema

The plugin uses 16 database tables, all prefixed with `local_ai_course_assistant_`.

## Tables

### Conversations (`_convs`)

Stores conversation metadata per user per course.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Moodle course ID |
| title | VARCHAR(255) | Conversation title |
| offtopic_count | INT | Number of off topic messages detected |
| offtopic_locked_until | BIGINT | Timestamp when lockout expires |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last modified timestamp |

### Messages (`_msgs`)

Individual messages within conversations.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| conversationid | BIGINT | FK to conversations |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Moodle course ID |
| role | VARCHAR(20) | `user` or `assistant` |
| message | TEXT | Message content |
| prompt_tokens | INT | Tokens used in prompt |
| completion_tokens | INT | Tokens in response |
| total_tokens | INT | Total tokens |
| model | VARCHAR(100) | AI model used |
| provider | VARCHAR(50) | AI provider name |
| interaction_type | VARCHAR(20) | Interaction type: `chat`, `voice`, `quiz`, or `practice` |
| cmid | BIGINT | Course module ID (section context for by-unit analytics) |
| timecreated | BIGINT | Creation timestamp |

### Message Ratings (`_msg_ratings`)

Per-message thumbs up/down ratings with optional hallucination flagging.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| messageid | BIGINT | FK to messages |
| userid | BIGINT | Moodle user ID (rater) |
| courseid | BIGINT | Course context |
| rating | TINYINT | 1 = thumbs up, -1 = thumbs down |
| hallucination | TINYINT | 1 if flagged as hallucination, 0 otherwise |
| comment | TEXT | Optional free-text comment |
| timecreated | BIGINT | Rating timestamp |

### Keywords (`_keywords`)

Extracted keywords/concepts from conversations for theme analytics.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| conversationid | BIGINT | FK to conversations |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Course context |
| keyword | VARCHAR(255) | Extracted keyword or concept |
| category | VARCHAR(50) | Category tag: `concept`, `navigation`, or `ux` |
| frequency | INT | Number of occurrences in the conversation |
| timecreated | BIGINT | Extraction timestamp |

### Study Plans (`_plans`)

Student study plan configurations.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Moodle course ID |
| hours_per_week | NUMERIC(5,2) | Weekly study hours |
| plan_data | TEXT | JSON plan details |
| preferred_days | VARCHAR(100) | Preferred study days |
| preferred_time | VARCHAR(20) | Preferred time of day |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last modified timestamp |

### Reminders (`_reminders`)

Reminder delivery preferences per user per course.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Moodle course ID |
| channel | VARCHAR(20) | `email` or `whatsapp` |
| destination | VARCHAR(255) | Email address or phone number |
| country_code | VARCHAR(10) | Phone country code |
| frequency | VARCHAR(20) | Reminder frequency |
| enabled | TINYINT | Active flag |
| unsubscribe_token | VARCHAR(64) | One click unsubscribe token |
| last_sent | BIGINT | Last reminder sent timestamp |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last modified timestamp |

### Course Config (`_course_cfg`)

Per course configuration overrides.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| courseid | BIGINT | Moodle course ID |
| enabled | TINYINT | Override enable/disable |
| provider | VARCHAR(50) | Override AI provider |
| apikey | VARCHAR(500) | Override API key |
| model | VARCHAR(100) | Override model |
| apibaseurl | VARCHAR(500) | Override base URL |
| systemprompt | TEXT | Override system prompt |
| temperature | NUMERIC(3,2) | Override temperature |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last modified timestamp |

### Audit Log (`_audit`)

SOC2 compliance audit trail.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| action | VARCHAR(100) | Action performed |
| userid | BIGINT | Acting user ID |
| courseid | BIGINT | Course context |
| ipaddress | VARCHAR(45) | Client IP |
| useragent | VARCHAR(500) | Browser user agent |
| details | TEXT | JSON action details |
| timecreated | BIGINT | Timestamp |

### RAG Chunks (`_chunks`)

Content chunks for RAG semantic search.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| courseid | BIGINT | Source course |
| cmid | BIGINT | Course module ID |
| modtype | VARCHAR(50) | Module type (page, book, etc.) |
| chunkindex | INT | Chunk position within content |
| content | TEXT | Chunk text content |
| contenthash | VARCHAR(64) | SHA hash for deduplication |
| embedding | TEXT | JSON vector embedding |
| embed_model | VARCHAR(100) | Embedding model used |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last modified timestamp |

### Surveys (`_surveys`)

Survey definitions (global and per course).

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| courseid | BIGINT | Course ID (0 = global default survey) |
| title | VARCHAR(255) | Survey title |
| questions | TEXT | JSON array of question objects |
| active | TINYINT | Active flag |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last modified timestamp |

Each question object in the JSON array has: `type` (multiple_choice, rating, long_text), `text`, and type specific fields (`options` for MC, `min`/`max`/`min_label`/`max_label` for rating).

### Survey Responses (`_survey_resp`)

Individual survey question responses.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| surveyid | BIGINT | FK to surveys |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Course context |
| question_index | INT | Question position in survey |
| answer | TEXT | Response value |
| timecreated | BIGINT | Submission timestamp |

### Feedback (`_feedback`)

User feedback and ratings.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Course context |
| rating | INT | 1 to 5 star rating |
| comment | TEXT | Free text feedback |
| browser | VARCHAR(100) | Browser name |
| os | VARCHAR(100) | Operating system |
| device | VARCHAR(100) | Device type |
| screen_size | VARCHAR(20) | Screen dimensions |
| user_agent | VARCHAR(500) | Full user agent string |
| page_url | VARCHAR(500) | Page URL when submitted |
| timecreated | BIGINT | Submission timestamp |

### Practice Scoring Rubrics (`_rubrics`)

Rubric definitions for conversation and pronunciation practice scoring (global and per course).

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| courseid | BIGINT | Course context (0 = global default) |
| type | VARCHAR(20) | `conversation` or `pronunciation` |
| title | VARCHAR(255) | Rubric display name |
| criteria | TEXT | JSON array of criterion objects |
| active | TINYINT | 1 if active, 0 if archived |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last update timestamp |

### Practice Scores (`_practice_scores`)

Student practice session scores generated after conversation or pronunciation practice sessions.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| rubricid | BIGINT | FK to rubrics |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Course context |
| session_type | VARCHAR(20) | `conversation` or `pronunciation` |
| scores | TEXT | JSON array of per criterion scores |
| overall_score | INT | Overall session score |
| ai_feedback | TEXT | AI generated summary feedback |
| session_duration | INT | Session length in seconds |
| timecreated | BIGINT | Session end timestamp |

### Usability Testing Tasks (`_ut_tasks`)

Usability testing task set definitions (global and per course).

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| courseid | BIGINT | Course context (0 = global default) |
| title | VARCHAR(255) | Task set display name |
| tasks | TEXT | JSON array of task objects |
| external_url | VARCHAR(500) | Optional external form URL (Option C) |
| active | TINYINT | 1 if active, 0 if archived |
| timecreated | BIGINT | Creation timestamp |
| timemodified | BIGINT | Last update timestamp |

### Usability Testing Responses (`_ut_resp`)

Student responses to usability testing tasks with session context.

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| tasksetid | BIGINT | FK to ut_tasks |
| userid | BIGINT | Moodle user ID |
| courseid | BIGINT | Course context |
| task_index | INT | Zero based index into the task set |
| rating | TINYINT | Optional rating (if the task asks for one) |
| answer | TEXT | Optional free text answer |
| message_count | INT | Chat messages sent during the task session |
| session_minutes | INT | Session length in minutes |
| timecreated | BIGINT | Submission timestamp |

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

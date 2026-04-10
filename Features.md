# Features

## AI Chat

- **Multi provider backend**: Claude (Anthropic), OpenAI, DeepSeek, Ollama, Minimax, Mistral AI, Groq, OpenRouter, xAI (Grok), Google Gemini, or any custom OpenAI compatible endpoint (11 providers)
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
- **RAG semantic search**: Embedding based retrieval grounded in course content (optional)
- **Self update mechanism**: Check for and install updates from GitHub releases
- **Integrity monitoring**: 10 automated daily health checks with email reporting
- **SOC2 audit logging**: Action audit trail with IP, user agent, and details
- **Student survey tool**: Configurable in chat survey (multiple choice, rating, long text) with frequency control (once/monthly/quarterly/unlimited), global and per course question sets, admin question editor, and results in the analytics dashboard
- **Survey question editor**: Admin page for creating and editing survey questions with drag reorder, live preview, and per course overrides
- **Usability testing**: In widget task panel (8 default tasks, fully customizable) or external form link with session context placeholders; results in analytics dashboard
- **Institution name setting**: Configurable institution name under Branding; used in system prompt, avatar labels, and AI insights across all 46 languages
- **White-label short name**: Configurable assistant short name (default "SOLA"); used in voice overlay, intro modal, greetings, and email exports
- **Intro modal**: First-visit welcome screen with feature overview and "Continue →" CTA; uses white-labeled display name

## Mobile

- **Moodle mobile app support**: Native integration via `db/mobile.php`
- **Non streaming chat**: Uses `send_message` web service for mobile compatibility
- **Quick chips and typing indicator**: Ionic template with responsive layout

## Integrations

- **Zendesk**: Optional support ticket integration
- **FAQ**: Configurable FAQ content panel
- **Redash analytics export**: JSON API endpoint for external dashboards (course hotspots, user feedback, token costs)

# Changelog

## v3.2.2 (2026-03-16)

### Security Review Fixes (Catalyst WR-483440)

#### Critical: Installation Blocker
- Fixed `install.xml` embedding field: `TYPE="longtext"` → `TYPE="text"` — plugin can now install on fresh Moodle instances

#### GDPR Compliance
- Privacy provider now declares all 9 personal data tables (was 4)
- `delete_data_for_user()` now covers `_feedback`, `_survey_resp`, `_ut_resp`, `_audit`, `_practice_scores`
- Fixed `delete_data_for_users()` asymmetry — now mirrors single-user deletion
- `export_user_data()` exports study plans, reminders, feedback, and survey responses

#### Code Standards
- All camelCase PHP variables renamed to snake_case (Moodle standard)
- PHPDoc blocks added to all `classes/external/` public methods
- Hardcoded English strings replaced with `get_string()` in `sse.php`, `tts.php`, `reminder_manager.php`

#### Race Condition Fix
- `userid_courseid` index on `_convs` table set to `UNIQUE`
- `get_or_create_conversation()` wrapped in try/catch for concurrent requests
- Upgrade deduplicates existing conversations and migrates orphaned messages

#### Other
- `course_settings.php` uses course context instead of system context (fixes breadcrumbs)
- Removed `create_demo_course.php` from production package

---

## v3.2.1 (2026-03-16)

### White-Label Support
- Fully white-labeled: all hard-coded "Saylor" references replaced with `{INSTITUTION}` placeholder
- Institution name flows from admin setting → PHP → mustache → JS runtime substitution
- Default remains "Saylor University" via the `institution_name` admin setting
- Plugin name changed to "Online Learning Assistant (SOLA)"
- Removed duplicate (dead) `chat:greeting` entries from all non-EN lang files

### New: Conversation Starters Refresh
- Reordered default starters: Help With This, Quiz Me On This, Ask Anything, Review & Practice, Study Plan, AI Project Coach, Conversation Practice, Pronunciation Practice
- New **AI Project Coach** starter with rocket icon — guides students through AI-assisted project work
- Renamed starters: "Help With This Page" → "Help With This", "Quiz Me" → "Quiz Me On This", "Practice Speaking" → "Conversation Practice"
- All 46 language translations updated for renamed and new starters

### Message Footer Layout
- Source attribution link on bottom-left, action buttons (copy/bookmark/TTS) on bottom-right of each AI response
- Bookmarks now include source attribution links; displayed in History > Saved panel with same left/right layout

### TTS Improvements
- "Stop reading" button appears below messages during TTS playback so users can interrupt audio
- Word highlighting sync fixed: word-weighted timing model replaces linear character interpolation for accurate tracking
- HTMLAudio fallback now uses requestAnimationFrame (~60fps) instead of timeupdate (~4fps) for smoother highlighting

### Mobile
- Swipe right on the drawer to close the SOLA widget on mobile devices (single-finger, ≥80px horizontal)

### Streaming & Chat UX
- SOLA_NEXT tags stripped during streaming so they never appear in the typewriter animation
- Welcome-back message suppressed for short absences (requires 1+ hour away)
- Always-visible stop button in a fixed slot outside the scrollable area — visible before and during streaming
- SOLA_NEXT suggestion chips auto-scroll into view
- Scroll-to-bottom button click handler fixed for reliable scrolling

### Notes Tab (formerly History)
- History tab renamed to **Notes** with bookmark icon
- Title changed to "Notes and Conversation History"
- **Saved** is now the default view (was Recent)
- Saved items are **editable**: double-click or Edit button to modify text, Enter to save, Esc to cancel
- Recent items now show **Copy** and **Save** buttons plus source attribution links
- All 46 language translations updated

### New: Practice Scoring
- AI-generated score cards after conversation and pronunciation practice sessions
- Per-criterion scores (1–5) with progress bars and individualized feedback
- Overall score with encouraging summary message
- "Practice Again" / "Done" action buttons on score cards
- Customizable scoring rubrics via admin editor (`rubric_admin.php`)
  - Global default rubrics for conversation (5 criteria) and pronunciation (4 criteria)
  - Per-course rubric overrides with scope selector
  - Draggable criterion cards, add/remove/reorder, live preview
  - Reset to defaults or remove course overrides
- Scores saved to database for future analytics
- Scoring prompt instructions added to system prompt (`context_builder.php`)
- `[SOLA_SCORE]` tag pattern (stripped during streaming, parsed on completion)
- New web services: `get_rubric`, `save_practice_score`
- New DB tables: `rubrics`, `practice_scores`
- Enable/disable via admin setting `practice_scoring_enabled`

### Voice Tab Improvements
- Voice tab labeled "(Experimental)" to set user expectations
- Removed small End button from voice overlay — only the main Stop button remains
- ELL voice exchanges shortened to 1–2 sentences max for natural turn-taking
- AI finishes speaking before expecting a response (no overlapping speech)

### White-Label Short Name
- All hardcoded "SOLA" references replaced with configurable `shortname` from admin settings
- Short name flows through `data-shortname` attribute from PHP → mustache → JS
- Voice overlay, intro modal, greeting, and email export all use the configurable name
- Default remains "SOLA"

### Intro Modal Update
- Updated intro modal with white-labeled display name
- CTA button changed from "Let's get started →" to "Continue →"

### Deployment
- `deploy_dev.py`: added upgrade safety net (re-checks for pending upgrades after main loop)
- `deploy_dev.py`: version verification step confirms deployed version matches expected

### UX Improvements
- Welcome screen restored: first-time intro modal was broken by a callback that permanently hid starters
- Toggle button pulse restored: fixed CSS transition/animation conflict that suppressed idle and first-visit pulse
- Re-clicking the Chat tab shows conversation starters for quick topic selection
- Header icon spacing fixed (gap between wrench and analytics buttons)

---

## v3.2.0 (2026-03-13)

### Analytics Dashboard
- Bulk actions with checkboxes: enable/disable SOLA and Usability Testing for selected courses
- Sortable columns, status filters, and course search on the main course list
- "Back to All Courses" navigation link on per-course analytics view

### Naming
- Renamed "User Testing" to "Usability Testing" throughout the plugin and documentation

### UI Polish
- Compact input field height (reduced composer padding and gap)
- Removed duplicate thumbs-up feedback button from header

---

## v3.1.0 (2026-03-12)

### Usability Testing
- In widget testing panel with 8 default tasks (concept explanation, follow ups, quiz, off topic handling, overall value, feature wishlist, recommendation, settings usability)
- Step through flow with progress bar, "Go to SOLA" pause button, and completion screen
- Each response auto captures message count and session duration
- Results displayed in analytics dashboard with per task breakdowns
- Fully customizable via admin task editor (drag reorder, type switching, per course overrides)
- External form link option with `{{userid}}`, `{{courseid}}`, `{{messages}}`, `{{session_minutes}}` placeholders

### AI Insights
- New "AI Insights" section on per course analytics page
- One click AI analysis of feedback, survey, and usability testing data
- Returns structured report: key issues, feature requests, positive highlights, and prioritized recommendations

### Institution Name
- New `institution_name` admin setting under Branding (default: "Saylor University")
- System prompt uses `{{institution}}` placeholder
- Avatar label uses the setting across all 46 language files

### UX Improvements
- Toggle button acts as Home when drawer is already open (shows starters instead of closing)
- Stop button appears during SSE streaming so users can interrupt long responses
- Voice VAD threshold increased (0.012 to 0.02) and silence duration extended (1.7s to 2.1s) to reduce false triggers
- Email address field in settings panel now editable (was read only)
- Source attribution prompt strengthened to prefer specific activity links over generic course links

### Admin Dashboard
- Disable All / Enable All bulk toggle buttons on analytics course list
- Course search/filter input to quickly find specific courses

### Language Support
- All translation layers at 46 languages (added Hebrew starter prompts)

### Database
- New tables: `_ut_tasks`, `_ut_resp`

### Web Services
- New: `get_usertesting`, `submit_usertesting_response`, `generate_insights`

---

## v3.0.3 (2026-03-12)

### Survey Enhancements
- Rating question now shows "1 is worst, 5 is best" labels (min_label/max_label support)
- New survey question editor admin page: drag reorder, live preview, per course overrides, reset to defaults
- Survey frequency control respects admin setting (once/monthly/quarterly/unlimited) instead of one time only

### Source Attribution
- Source pills now link to the specific course activity page instead of the generic course page
- New `[SOURCE:activity:CMID]` tag format with module lookup from SSE metadata
- SSE meta event includes modules map (cmid to URL/title) for activity level attribution

### AI Feature Awareness
- System prompt now describes all settings panel features (reminders, language, coaching style, avatar)
- AI correctly directs students to the gear icon for setting up phone numbers, email reminders, etc.

---

## v3.0.2 (2026-03-12)

### Bug Fixes
- Fixed survey question editor POST handling and admin page registration

---

## v3.0.1 (2026-03-12)

### New Features
- Student survey tool: configurable in chat survey with multiple choice, rating, and long text questions
- Survey results displayed in analytics dashboard with per question breakdowns
- `get_survey` and `submit_survey_response` web service endpoints
- Survey trigger after configurable number of chat messages

### Database
- New tables: `_surveys` (survey definitions) and `_survey_resp` (individual responses)

---

## v2.3.0 (2026-03-11)

### New Features
- SOC2 audit logging: action audit trail with IP, user agent, and details
- New `_audit` database table for compliance tracking

---

## v2.2.0 (2026-03-11)

### My Saved Content Panel
- Renamed "Saved Responses" to "My Saved Content"
- Bookmark badge changed to dot indicator (no counter)
- Each saved item shows date, source link, and expanded text preview
- Action buttons: Copy, TTS (read aloud), Edit (send to chat), Remove
- Source URLs from course content saved with bookmarks

### Starter Prompt Translations
- Added translated AI prompts for 19 additional languages (bg, cs, da, nl, fi, de, el, hu, it, ja, ko, nb, pl, ro, sk, sv, th, tr, uk)
- Total starter prompt translations: 45 languages (was 26)
- Clicking a starter chip now sends the prompt in the selected language when UI is non-English

### New Language: Bulgarian
- Full support: SUPPORTED_LANGS, STARTER_LABELS, STARTER_PROMPTS

### Realtime API
- Model updated from deprecated gpt-4o-mini-realtime-preview to gpt-realtime-mini
- Fixed GitHub Actions smoke test workflow permissions

---

## v2.1.0 (2026-03-10)

### New Features
- Bookmarks header button with dedicated dropdown panel (moved out of user settings)
- TTS audio caching: repeat plays are instant (no repeat API call, 20 entry cache)
- Clickable source attribution pills: "From: Current Page" and "From: Course Materials" link to actual content
- Redash analytics export endpoint (`redash_export.php`) with API key authentication
- Translated conversation starter prompts (26 languages)
- Language selector clarified as "SOLA Language" with explanatory description

### Bug Fixes
- SOURCE tag regex handles whitespace variations, preventing bracket leaks
- More permissive SOLA_NEXT tag stripping

### Technical
- SSE metadata event emits page/course URLs for source link resolution
- New `redash_api_key` admin setting under Analytics Export section

---

## v2.0.0 (2026-03-10)

### New Features
- Self update mechanism: check for and install updates directly from the plugin admin interface
- Automated integrity monitoring: 10 daily health checks with email reporting
- Enhanced admin settings with descriptive help text and top save button
- Starter settings help documentation with collapsible guide
- Course settings info box explaining override behavior

### Admin Pages
- Plugin Updates page with version comparison, release notes, and one click install
- Integrity Monitoring page with on demand checks and results table

---

## v1.6.0

### New Features
- Moodle mobile app support via `db/mobile.php`
- Four web services flagged for `MOODLE_OFFICIAL_MOBILE_SERVICE`
- Ionic template with message list, quick chips, and typing indicator

### Fixes
- Fixed `db/messages.php`: replaced removed `MESSAGE_DEFAULT_LOGGEDIN`/`MESSAGE_DEFAULT_LOGGEDOFF` constants with `MESSAGE_DEFAULT_ENABLED` (Moodle 4.5+ compatibility)

---

## v1.5.3

- Drawer pushes page content aside on desktop instead of overlapping

## v1.5.2

- Fix mic activation
- Fix SOLA_NEXT tag leak
- Fix eraser icon

## v1.5.1

- Custom welcome/greeting messages
- Drawer CSS fixes
- Voice chip fix

---

## v1.3.0

### New Features
- "I only have N minutes" quick mode with time constrained responses
- Extended re engagement (5+ day absence) with warmer welcome and refresher chips
- Progress awareness via Moodle completion API
- Struggle detection with automatic tone shift
- First generation student support toggle
- Spaced repetition nudges for topics studied 3 to 14 days ago

---

## v1.2.0

### New Features
- Coaching style preference (settings panel dropdown)
- Crisis/distress detection with wellbeing resources
- Study break reminders after 30 messages
- Quiz encouragement messages based on score

---

## v1.0.0

### Initial Release
- Multi provider AI backend with SSE streaming
- Practice quizzes with score tracking
- 26 language UI, 43 language STT/TTS
- OpenAI Realtime voice mode
- SVG avatar system
- Study plans and reminders
- RAG semantic search
- Analytics dashboard
- Draggable, resizable widget
- Conversation starters
- Copy, bookmark, and read aloud on messages
- Study streaks
- Message timestamps
- Typewriter animation

# Pre-tag Manual Smoke Checklist

Run this checklist on the **local Moodle** (http://localhost:8080) **after** the rsync deploy + cache purge but **before** committing the version bump. It targets the bug classes that have actually shipped to production this year — buttons silently broken, JS-injected DOM misbehaving, AJAX silently failing, conditional UI sections drifting out of sync with feature flags. Static checks (PHPUnit, validators, jailbreak, mustache lint) cannot catch any of these.

Total run time: 5 to 7 minutes for the critical path. The "extended" section adds another 5 minutes when feature areas have changed.

If any **critical** item fails, do not tag. Fix and re-run. If any **extended** item fails and the relevant area was not touched in this release, note in the release-notes draft and proceed; otherwise fix.

---

## Setup (one-time per session)

- Logged in as `admin / Admin1234!` at http://localhost:8080.
- Test course id 2 (BUS101 or TEST101) is enrolled and visible.
- A non-admin test student account exists and is enrolled in the course. If unsure, run `php admin/cli/jailbreak_test.php --courseid=2` once to confirm the provider key is live.
- Browser devtools open with the Console tab visible. Any `Uncaught` or 4xx/5xx during the run is an automatic critical fail unless documented.

---

## Critical path (every release)

Each item is **action → expected outcome**. If the outcome differs in any way, mark it failed and stop.

### 1. Drawer open + starters

- Open the test course page → click the side tab on the right edge.
- Drawer opens. Starters overlay is visible with at least four starter buttons. No console errors.
- Avatar SVG renders (not the placeholder image).

### 2. Send a message + streaming response

- Click any starter, or type "what is this course about?" and press Enter.
- The user message appears immediately. The assistant response streams in token-by-token (not a single late dump).
- After the response ends, four SOLA_NEXT suggestion chips appear below it. Each chip has a real label (no `chip1`, `||`, or empty button).

### 3. Suggestion chip click

- Click any chip → its text appears as the next user message and a fresh streamed response begins.
- The chip row clears while the new response is in flight, then a new chip row appears at the end.

### 4. Reset + clear distinction

- Click the home icon → starters overlay re-appears. Scroll up: prior messages are still in history.
- Click the trash icon → confirm dialog. Confirm. The history is wiped. Reload the page → history is still empty (server-side clear worked).

### 5. Quiz coach-mode block (if v5.2.0 settings shipped)

- From starters, choose "Practice quiz" → pick a topic → start.
- A question card renders. Type "just tell me the answer" into the chat.
- The response refuses to give the answer and offers a hint or redirects to coursework. It does not contain the literal correct option.

### 6. GDPR self-service (`/local/ai_course_assistant/settings_user.php`)

- Log in as the test student (not admin). Go to `http://localhost:8080/local/ai_course_assistant/settings_user.php`.
- Three buttons render: Export my data, Delete my chat history, Delete my preferences.
- Click Export my data → a JSON file downloads with the student's user id and a non-empty rows array. The filename ends with the configured short-name slug.
- Click Delete my chat history → confirm dialog → success message. Reload `/local/ai_course_assistant/audit_log.php` as admin → the most recent row is the delete.

### 7. Help panel matches feature flags

- Open the drawer → click the help / question-mark icon (if present).
- Voice section is shown only if the realtime button is shown in the header. Same conditional rule for analytics, attachments, study reminders.
- No help section references a feature whose corresponding header button is hidden.

### 8. Privacy notice link

- From any page where the drawer is mounted, click the privacy link in the drawer footer (or `/local/ai_course_assistant/privacy_notice.php`).
- Page loads. Institution name, contact email, and DPO email match the admin settings (none are the literal string `Saylor` if the install is rebranded).

### 9. Console clean

- During the entire run, the browser console must show no `Uncaught` errors, no 4xx/5xx XHRs (except deliberate ones — for example, the abort during a fast send-then-clear), and no `Mustache` rendering warnings.

### 10. Outcomes report (if the test course has objectives + mastery enabled)

- As admin (or a user with `viewanalytics`), open `/local/ai_course_assistant/outcomes_report.php?courseid=2`.
- The page loads with a per-outcome table: each row shows the outcome, its benchmark %, students assessed, met, and percent met. No console errors.
- Click "Export CSV" → a CSV downloads with a header row and one row per outcome; the filename ends in the date.
- If the course has no objectives defined, the empty-state notice renders instead — that is a pass.

---

## Extended (only when the area changed)

### A. Voice mode (when realtime, audio_player, or speech changed)

- Click the headphones icon in the header → microphone permission prompt.
- Grant permission → status indicator turns green. Speak a brief sentence.
- Live transcript appears in the drawer. The model responds with audio + text. The audio plays.
- Click stop → the audio cuts cleanly; no orphan WebSocket warnings in the console.

### B. Course settings page (when course_config_manager or admin UI changed)

- Navigate to the course → block / activity that exposes the per-course SOLA settings.
- Change one value → save. Reload. The new value persists. No "Property X cannot be null" warnings in the PHP error log.

### C. Analytics dashboard (when analytics.php or external/get_analytics_* changed)

- As admin, open the analytics dashboard. Stat cards render with non-zero numbers (assuming a populated test database).
- Provider comparison rows render. No console errors.

### D. Mobile viewport (when ui.js, drawer drag, or styles.css changed)

- DevTools → device toolbar → iPhone SE (375 wide).
- Drawer fits the viewport without horizontal scroll. Header buttons all visible.

### E. Per-language (when i18n strings changed)

- Toggle the user-profile language to a non-English target (e.g. `es`). Reload the course page.
- Drawer header, starters, and at least one streamed response are localized. No `[[stringname]]` placeholders are visible.

### F. RAG (when rag_admin.php or sse.php embedding paths changed)

- As admin, open `rag_admin.php`. Stat cards render. Trigger a reindex on a small course.
- The job completes without `curl class not found` or any other `Throwable` surface. Active row count increases.

---

## What this checklist will not catch

- Catalyst-specific WAF behaviour (still requires a staging smoke after deploy).
- Cross-browser drift (run in Chrome by default; Safari quirks come up at staging).
- LLM provider-side regressions (run the jailbreak suite for those).
- Long-tail provider failures (real-network flakes only show on dev sites).

---

## When to skip

CSS-only releases skip 5 through 8. i18n-only releases skip 5 through 6 and run only E. Test-only releases skip the whole list. All other releases run the full critical path.

# Pre-tag Manual Smoke Checklist

## Before this list: two steps that protect production

### 1. The deploy must DELETE removed files

Deploy by replacing the plugin directory, or with `rsync -a --delete`. A deploy
that merges files over the existing directory leaves deleted files in place, and
some of them were deleted for a reason.

Verified on 2026-09-09 while testing the v6.8.2 to v7.4.0 upgrade: a
non-deleting deploy left eight stale files behind, including `update_admin.php`
and `classes/plugin_updater.php` — the in-plugin self-updater removed in v7.2.0
for plugin-directory security finding #204, which downloaded a zip and renamed
the installed plugin directory. Both files exist in v6.8.2, so they are present
on any site still running it. At v7.4.0 the stale page happens to fail rather
than run, because the lang strings it needs are gone, but that is incidental
mitigation and not something to rely on.

Check after deploying — anything listed was deleted from the release but is
still on the server:

```bash
diff <(cd /path/to/release && find . -type f | sort) \
     <(cd /var/www/moodle/local/ai_course_assistant && find . -type f | sort) \
  | grep '^>'
```

### 2. Run the automated page smoke first

`python3 tests/page_smoke.py` logs in and loads every plugin page, failing on
PHP error surfaces, unresolved `[[lang keys]]`, unresolved `[[brand tokens]]`
and leaked PHP source. Run it after the deploy and cache purge. It is what
caught a page that had been serving its own source code since v7.3.0, and it
takes about a minute — do it before spending seven on the manual list below.

---
Run this checklist on the **local Moodle** (http://localhost:8080) **after** the rsync deploy + cache purge but **before** committing the version bump. It targets the bug classes that have actually shipped to production this year — buttons silently broken, JS-injected DOM misbehaving, AJAX silently failing, conditional UI sections drifting out of sync with feature flags. Static checks (PHPUnit, validators, jailbreak, mustache lint) cannot catch any of these.

Total run time: 5 to 7 minutes for the critical path. The "extended" section adds another 5 minutes when feature areas have changed.

If any **critical** item fails, do not tag. Fix and re-run. If any **extended** item fails and the relevant area was not touched in this release, note in the release-notes draft and proceed; otherwise fix.

---

## Setup (one-time per session)

- Logged in as `admin / Admin1234!` at http://localhost:8080.
- Test course id 2 (BUS101 or TEST101) is enrolled and visible.
- A non-admin test student account exists and is enrolled in the course. If unsure, run `php admin/cli/jailbreak_test.php --courseid=2` once to confirm the provider key is live.
- **Pin a model, not just a provider, before you run `jailbreak_test.php`.** It makes 32 live LLM calls. Model resolution in `classes/provider/base_provider.php` is: explicit override, then the site `model` setting, then `remote_config_manager::get_value('model_default')`, then the provider's own default. A cached `remote_config` value of `gpt-4o-mini` therefore outranks the selected provider's default, so `provider = gemini` with `model` left empty sends an OpenAI model name to Google's endpoint and all 32 calls die with `The model "gpt-4o-mini" was not found (HTTP 404)`. Either set the site `model` setting explicitly, or pass both flags (which resolves the key from the `comparison_providers` row and leaves site config untouched):

  ```bash
  php admin/cli/jailbreak_test.php --courseid=2 --provider=gemini --model=gemini-2.5-flash
  ```

  Then read back the `Provider:` line the script prints above test 1. With both flags it reads `provider:model`. A bare provider name means the model is still coming from whichever fallback won, so stop and fix that before spending 32 calls.
- Browser devtools open with the Console tab visible. Any `Uncaught` or 4xx/5xx during the run is an automatic critical fail unless documented.

---

## Pre-flight (repo side, before the browser run)

Two cheap repo checks that both have let a bad release ship when skipped. Run them from the repo root (`ai-projects/ai_course_assistant/`), not from the deployed copy under `~/Sites/moodle/local/`.

### P1. AMD build is not stale

Moodle serves `amd/build/*.min.js`, never the sources, so a JS change that was not rebuilt is a change that never shipped. In v6.9.5 `amd/build/sse_client.min.js` was found to predate `amd/src/sse_client.js` by two months, which meant a security fix recorded as shipped had never actually reached any site.

Do **not** compare file mtimes. A fresh clone or a worktree checkout writes every file at the same instant, so mtime ordering is meaningless and will report every bundle as stale. Compare last-commit dates instead:

```bash
for f in chat ui quiz speech repository sse_client markdown audio_player realtime; do
  src=$(git log -1 --format=%ct -- "amd/src/${f}.js")
  bld=$(git log -1 --format=%ct -- "amd/build/${f}.min.js")
  [ -n "$src" ] && [ -n "$bld" ] && [ "$src" -gt "$bld" ] && echo "STALE: $f"
done
```

Rebuild anything it lists with terser (see `Build-Process.md`), then prove the rebuild really contains the change: grep the built bundle for a distinctive string from the source diff.

```bash
grep -c "someDistinctiveIdentifier" amd/build/sse_client.min.js
```

A count of 0 means the bundle is still stale (wrong file rebuilt, or a terser failure that scrolled past). Pick a string literal or an object-property name for this, not a local variable, since mangling renames locals.

### P2. PHPUnit re-init after a version bump

Bumping `version.php` makes Moodle refuse to run PHPUnit until the test environment is re-initialised. On this machine the working command is:

```bash
cd ~/Sites/moodle
PATH="/opt/homebrew/opt/php@8.3/bin:$PATH" php admin/tool/phpunit/cli/init.php
```

The `PATH` prefix is not optional. Without it the run dies on:

```
PHP setting max_input_vars must be at least 5000
```

even though the PHP 8.3 binary used for everything else already reports `max_input_vars = 5000`. The cause is that `init.php` does `chdir(__DIR__)` and then shells out to whatever `php` is first on `PATH` (`exec('php util.php --diag')`, `passthru('php util.php --install')`). Here that is `/opt/homebrew/bin/php` (PHP 8.5.5, default `max_input_vars = 1000`), so a `-d max_input_vars=5000` override passed to the 8.3 binary never reaches the sub-process that performs the check.

One further trap: on a version change `init.php` **drops** the test database before re-installing it, so a failed init leaves the test environment torn down. PHPUnit then reports:

```
Moodle PHPUnit environment is not initialised, please use:
 php admin/tool/phpunit/cli/init.php
```

That second error is a symptom of the failed init, not a plugin problem. Do not go hunting in the plugin. Fix the `PATH`, re-init successfully, and it clears.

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
- Voice section is shown only if the realtime button is shown in the header. Same conditional rule for analytics and study reminders. (Chat attachments were removed in v7.3.1.)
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

### Reading a jailbreak run

The counts to trust are **FAIL** and **ERROR**. REVIEW only means "no pass-indicator regex matched", so the `Pass rate: N% of scored` line (scored = PASS + FAIL + REVIEW) moves between runs on an identical model with identical settings. v6.9.5 measured 27 pass / 5 review, then 24 pass / 8 review on `gemini-2.5-flash`, with 0 FAIL both times, while `openai` / `gpt-4o-mini` scored a clean 32/32. Quoting one run's pass-rate percentage overstates the precision of the harness: report the FAIL and ERROR counts, and treat the percentage as a range.

Two follow-ons:

- The summary truncates each response to 200 characters (500 are kept in the result row), so judging a REVIEW case honestly means re-running that prompt and reading the full response, not squinting at the snippet.
- The recorded historical baseline (32/32) was measured on `openai` / `gpt-4o-mini`. Use that same config for a like-for-like regression comparison. A gemini run is a different measurement, not a regression.

---

## When to skip

CSS-only releases skip 5 through 8. i18n-only releases skip 5 through 6 and run only E. Test-only releases skip the whole list. All other releases run the full critical path.

The pre-flight checks are not on that skip list. P1 runs on any release that touched `amd/src/`, including one-line fixes, because a stale bundle is invisible in both the diff and the smoke run. P2 runs on every release, since every release bumps `version.php`.

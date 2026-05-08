# Local Behat Setup

Behat scenarios run in CI on every push (`moodle-plugin-ci behat --profile chrome`), but iterating on `@javascript` scenarios via CI is slow and the faildump screenshots rarely have enough information to debug remotely. This guide captures the minimal local setup that runs the full plugin suite (currently 12 scenarios, 5 `@javascript`) end-to-end on the dev box.

The first attempt at this setup (during v5.3.30) hit four distinct gotchas; each is called out below so future runs don't re-discover them.

---

## One-time setup

### 1. Install Chromedriver matching Chrome's major version

Homebrew's `chromedriver` cask tracks the latest Chrome stable, which usually arrives a major version ahead of the locally-installed Chrome. The version mismatch surfaces as `session not created: No matching capabilities found` from the Selenium endpoint.

Get Chrome's version:

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version
```

Then download the matching chromedriver from `https://googlechromelabs.github.io/chrome-for-testing/known-good-versions-with-downloads.json` (filter by the same major version) and drop it at `/opt/homebrew/bin/chromedriver`. Do not rely on the brew cask alone.

### 2. Add Behat config to `~/Sites/moodle/config.php`

```php
$CFG->behat_dataroot = '/Users/tom.caswell/Sites/moodledata-behat';
$CFG->behat_prefix = 'bht_';
$CFG->behat_wwwroot = 'http://localhost:8000';
```

The Behat wwwroot (`:8000`) must be different from the dev wwwroot (`:8080`). If your dev `$CFG->wwwroot` follows `$_SERVER['HTTP_HOST']`, exclude `localhost:8000` from the conditional so the dev branch doesn't collide with the Behat branch:

```php
$CFG->wwwroot = 'http://' . (
    isset($_SERVER['HTTP_HOST']) && $_SERVER['HTTP_HOST'] !== 'localhost:8000'
        ? $_SERVER['HTTP_HOST']
        : 'localhost:8080'
);
```

### 3. Create the dataroot

```bash
mkdir -p /Users/tom.caswell/Sites/moodledata-behat
```

### 4. Initialise Behat

```bash
cd ~/Sites/moodle
PATH="/opt/homebrew/opt/php@8.3/bin:$PATH" /opt/homebrew/opt/php@8.3/bin/php admin/tool/behat/cli/init.php
```

The `PATH` override is needed because Moodle's environment check sub-shells `php` and macOS's default `/opt/homebrew/bin/php` is the latest (currently 8.5), which Moodle 4.5 rejects.

### 5. Patch the generated `behat.yml` with Chrome capabilities

The Moodle init writes `behat.yml` with only `wd_host`. Local chromedriver needs explicit Chrome args to run headless. Edit `/Users/tom.caswell/Sites/moodledata-behat/behatrun/behat/behat.yml`:

```yaml
      webdriver:
        wd_host: 'http://localhost:4444/wd/hub'
        browser: chrome
        capabilities:
          browserName: chrome
          extra_capabilities:
            'goog:chromeOptions':
              args:
                - '--headless=new'
                - '--no-sandbox'
                - '--disable-gpu'
                - '--disable-dev-shm-usage'
                - '--window-size=1920,1080'
```

**This block is wiped every time `init.php` runs.** Re-paste after each init.

---

## Each-session setup

Three processes need to be running simultaneously: chromedriver, the Behat PHP server, and (the dev server, if you use it). Run them in separate terminals or as background commands:

```bash
# Terminal 1: chromedriver listening as if it were Selenium grid
/opt/homebrew/bin/chromedriver --port=4444 --url-base=wd/hub

# Terminal 2: Behat PHP server (separate from dev server on :8080)
/opt/homebrew/opt/php@8.3/bin/php -S 0.0.0.0:8000 -t ~/Sites/moodle
```

---

## Running the suite

### Full plugin suite

```bash
cd ~/Sites/moodle
/opt/homebrew/opt/php@8.3/bin/php vendor/bin/behat \
  --config /Users/tom.caswell/Sites/moodledata-behat/behatrun/behat/behat.yml \
  --tags="@local_ai_course_assistant"
```

### Single feature

```bash
/opt/homebrew/opt/php@8.3/bin/php vendor/bin/behat \
  --config /Users/tom.caswell/Sites/moodledata-behat/behatrun/behat/behat.yml \
  ~/Sites/moodle/local/ai_course_assistant/tests/behat/chat_widget.feature \
  --tags="@local_ai_course_assistant"
```

### After editing a `.feature` file

**Always rsync to the deployed copy AND clear the Gherkin file cache** before re-running. Behat caches parsed feature files in the system temp dir keyed by source path, and the cache is `isFresh` if its mtime is newer than the source. The cache survives `init.php`, `util.php --drop`, and re-edits.

```bash
# rsync the source to the deployed copy
rsync -a --exclude=.git \
  "/Users/tom.caswell/Library/CloudStorage/Dropbox/!Saylor/ai-projects/ai_course_assistant/" \
  ~/Sites/moodle/local/ai_course_assistant/

# clear the Gherkin cache (path varies by user temp dir)
rm -rf $(find /var/folders -name "behat_gherkin_cache" -type d 2>/dev/null | head -1)
```

Without this step, Behat will silently parse a stale snapshot and report scenario counts that do not match the file on disk. **This is the most common failure mode** — if scenarios that exist in the file are not running, suspect the cache.

---

## Recovering from a stuck Behat environment

Symptoms: `This is not a behat test site!` error, or scenarios fail with leftover state from prior runs.

```bash
# Drop everything Behat-related
mysql -umoodle -pmoodle moodle -N \
  -e "SELECT CONCAT('DROP TABLE \`',table_name,'\`;') FROM information_schema.tables WHERE table_schema='moodle' AND table_name LIKE 'bht_%'" \
  | mysql -umoodle -pmoodle moodle

# Re-init from scratch
cd ~/Sites/moodle
PATH="/opt/homebrew/opt/php@8.3/bin:$PATH" /opt/homebrew/opt/php@8.3/bin/php admin/tool/behat/cli/init.php

# Re-paste the chrome args block into behat.yml (see step 5 above)
```

---

## When to use this setup

Local Behat is required when:

- Adding a new `.feature` scenario (especially `@javascript`).
- Editing an existing scenario in a way that changes which DOM nodes are clicked or which strings are asserted.
- Debugging a CI Behat failure where the faildump screenshot is ambiguous.

Local Behat is overkill when:

- Editing a server-side scenario where the only change is the Background table — CI catches this fine.
- Editing release notes / changelog only.

---

## Common gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `session not created: No matching capabilities found` | chromedriver major version ≠ Chrome major version | Download matching chromedriver from chrome-for-testing |
| `Behat config error: $CFG->behat_wwwroot must be different from $CFG->wwwroot` | dev wwwroot derives from `$_SERVER['HTTP_HOST']` and Behat hits the test port | Exclude the Behat host from the dev wwwroot conditional |
| `This is not a behat test site!` | `bht_config.behattest` is missing or DB tables drifted | Drop all `bht_` tables and re-init |
| `Could not open connection: ... DriverException` for every JS scenario | Chrome args missing in behat.yml — `init.php` regenerates without them | Re-paste the `goog:chromeOptions` block after each init |
| Scenarios that exist in the file are not running | Gherkin file cache holds a stale parse | Delete `/var/folders/.../behat_gherkin_cache` and re-run |
| Test scenarios leak state into each other (`Short name is already used`) | Test environment was initialised against a different plugin version | `util.php --drop`, drop `bht_` tables, re-init |

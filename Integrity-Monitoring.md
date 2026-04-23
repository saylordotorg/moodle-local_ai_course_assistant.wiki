# Integrity Monitoring

The plugin runs 10 automated health checks daily to verify plugin integrity. Failed checks trigger email notifications to a configured address.

## Health Checks

| # | Check | What It Verifies |
|---|-------|-----------------|
| 1 | PHP Syntax | All `.php` files pass `php -l` syntax check |
| 2 | JS Build Files | All 10 AMD modules have corresponding `.min.js` build files |
| 3 | Language Files | All 26 language directories contain the expected string file |
| 4 | API Key Config | At least one AI provider API key is configured |
| 5 | RAG Tables | RAG database tables exist (if RAG is enabled) |
| 6 | Version Consistency | `version.php` contains valid version, release, and component values |
| 7 | Class Autoloading | 7 critical classes can be loaded by Moodle's autoloader |
| 8 | Template Files | All 6 mustache template files exist |
| 9 | Database Tables | All 8 plugin database tables exist |
| 10 | SSE Endpoint | `sse.php` file exists and is readable |

## Results

Each check returns one of three statuses:
- **Pass**: Check completed successfully
- **Fail**: Critical issue detected (triggers email notification)
- **Warn**: Non critical issue (logged but does not trigger email)

## Admin Page

Access via **Site Administration > Plugins > Local plugins > AI Course Assistant > Integrity Monitoring** or the link in the main settings page.

The page shows:
- Last run timestamp
- Summary stat cards (passed, failed, warnings)
- Full results table with status badges
- "Run Now" button for on demand checks

## Scheduling

The `run_integrity_checks` scheduled task runs daily at 3:00 AM. Results are stored in plugin config:
- `integrity_last_results`: JSON array of check results
- `integrity_last_run`: Unix timestamp of last execution

## Email Notifications

When any check fails:
1. If a report email is configured in settings, sends to that address using `email_to_user()`
2. If no email is configured, falls back to sending a Moodle message to the primary admin

## Configuration

| Setting | Location | Description |
|---------|----------|-------------|
| Enable | Global settings > Integrity Monitoring | Turn on/off daily checks |
| Report Email | Global settings > Integrity Monitoring | Email address for failure notifications |

## Technical Details

- Implementation: `classes/integrity_checker.php`
- Scheduled task: `classes/task/run_integrity_checks.php`
- Admin page: `integrity_admin.php`
- Message provider: `integrity_report` (defined in `db/messages.php`)

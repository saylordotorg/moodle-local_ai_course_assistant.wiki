# Migration to v4.0

This page covers what changes for sites upgrading to v4.0. The most-asked path is **v3.4.x → v4.0**, which is the Saylor production rollout from Learn and Degrees. Sites already on v3.9.x have a much smaller delta; that section is at the bottom.

The full v4.0 plan with milestone-by-milestone scoping is `.drafts/sola-v4-adaptive-learning-plan.md` in the repo. For the production runbook (pre-flight checklist, day-of sequence, rollback, week-1 monitoring), see `.drafts/sola-prod-rollout-v3.9.26.md` — most of it applies directly to v4.0 as well; the version numbers shift but the pattern doesn't.

## v3.4.x → v4.0 — the big rollout

v3.4.x → v4.0 spans 30+ tagged releases. Treat this as the largest single SOLA upgrade we've ever attempted. The change set:

- **14 database savepoints** (`2026030900` through the v4.0 cut). All additive — no destructive renames or column drops.
- **10 new tables** beyond what existed at v3.4.x.
- **9 new admin pages** under the SOLA admin tree.
- **15 new per-course toggles** — every one defaults off, so existing courses see no behaviour change at upgrade time.
- **8 scheduled tasks** total (5 new since v3.4.x): `index_course_content`, `send_inactivity_reminders`, `run_integrity_checks`, `run_meta_ai_query`, `audit_cleanup`, `conversation_retention`, `instructor_weekly_digest`, `learner_weekly_digest` (v4.0).
- **1 new external dependency**: the Cloudflare Worker xAI Realtime proxy (`sola-xai-rt-proxy.tom-caswell.workers.dev`) — required only if xAI Grok voice will be enabled in prod.
- **First-run consent banner** — every learner will see it once after the upgrade.

### What learners notice without any admin enabling anything new

Most v3.4.x → v4.0 changes are admin-side or gated on per-course toggles that default off. The exceptions — the things every learner notices after the migration regardless of admin action:

1. **Consent banner.** First visit to SOLA shows a one-time GDPR/FERPA consent dialog. Dismissal stamps a user preference. Pre-announce it; "the next time you open the SOLA tab you'll see a one-time consent dialog — please read it" is enough.
2. **Starter cleanup.** v3.4.x had eight default starters; v4.0 ships with four (Help with this page, Take a practice quiz, Build a study plan, AI project coach). The other four are still available; admins who want them back use the Starter Editor.
3. **Privacy notice.** Linked from the widget footer and the consent banner. Confirm with Legal before going live; the override HTML setting (v3.9.16) lets you drop in a Legal-reviewed notice without touching code.
4. **Side-tab placement.** Default placement moved to the right edge, halfway down the page. The floating-avatar bottom-corner placement is still available via Display Mode admin setting.

### Database migration audit

Every savepoint between v3.4.x and v4.0 is additive. No `drop_field`, no `drop_table`, no destructive renames. Estimated migration time on prod: <60s per site at typical row counts.

| Savepoint | Release | Change |
|---|---|---|
| 2026030900 | v3.7.x | Audit log table extensions |
| 2026030905 | v3.7.x | RAG embedding columns |
| 2026031200 | v3.8.0 | Student profile table |
| 2026031202 | v3.8.x | Profile column additions |
| 2026031204 | v3.8.x | Practice scoring tables |
| 2026031712 | v3.9.5 | Voice provider config |
| 2026031713 | v3.9.x | Custom avatar storage |
| 2026033001 | v3.9.7 | RAG ingestion log |
| 2026041600 | v3.9.16 | Privacy notice override |
| 2026041802 | v3.9.17 | Mastery tracking (objs + obj_att tables) |
| 2026042400 | v3.9.20 | Socratic mode + digest config |
| 2026042406 | v3.9.22 | Flashcards table |
| 2026042408 | v3.9.25 | Prereq column on objs |
| (v4.0)     | v4.0    | (see plan; only one open candidate — the M5 flashcards `objectiveid` column) |

Re-test on a prod-data scratch host before the live run.

### Pre-flight checklist

Run all of these on dev405 (Moodle 4.5 LTS, prod-equivalent) before scheduling either prod site.

- [ ] `git status` clean on `main`; CI green on the commit you intend to ship.
- [ ] `php admin/cli/jailbreak_test.php --courseid=2` → 25/25 PASS.
- [ ] i18n parity audit shows 0 missing keys across all 45 non-en files.
- [ ] `php admin/cli/check_database_schema.php` on dev405 — zero discrepancies after upgrade.
- [ ] BUS101 smoke passes on dev405.
- [ ] Cloudflare Worker reachable (skip if Grok voice will not be enabled in prod).
- [ ] Prod DB backup taken within the last 24 hours, restorable to a scratch host.
- [ ] `mysqldump --single-transaction` of `mdl_local_ai_course_assistant_*` tables specifically, retained ≥ 30 days.
- [ ] Maintenance window scheduled, communicated, confirmed.

### Staged rollout sequence

Saylor recommendation: **Degrees first**, soak 7 days, then Learn. Smaller blast radius if anything regresses on the smaller catalogue.

| Phase | Site | Window | Decision gate |
|---|---|---|---|
| 1 | dev405 (final regression) | Day 0 | Pre-flight checklist all green |
| 2 | Degrees | Day 1 (low-traffic window) | dev405 stable for 24h |
| 3 | Soak | Days 2–7 | No P1/P2 tickets attributed to SOLA |
| 4 | Learn | Day 8 (low-traffic window) | Degrees stable for 7 days |
| 5 | Soak | Days 9–14 | Week-1 monitoring (audit log, Spend Guard, Worker error rate, provider cost) |

### Rollback plan

Trigger conditions (any one is sufficient):

- Migration fails partway through (Moodle's `version` row left mid-state).
- Site cannot render the dashboard within 10 minutes post-deploy.
- Conversation save errors in `mdl_local_ai_course_assistant_msgs` exceed 1% of writes in a 5-minute window.
- Spend Guard or Token Cost throws a fatal that blocks chat.

Procedure:

1. `php admin/cli/maintenance.php --enable`.
2. Restore the SOLA tables from the pre-migration mysqldump.
3. `rsync` the prior plugin version (v3.4.x) over `local/ai_course_assistant/`.
4. Force the version row back: `php admin/cli/cfg.php --component=local_ai_course_assistant --name=version --set=<old version code>`.
5. `php admin/cli/purge_caches.php`.
6. `php admin/cli/maintenance.php --disable`.
7. Smoke test: load BUS101, open SOLA, send one message.

Total rollback time: ~10 minutes if backups are ready.

Caveat: any chat messages written between the upgrade and the rollback are lost when the table is restored from the pre-migration dump. Acceptable in an emergency, not as a planned action.

## v3.9.x → v4.0 — the small delta

For sites already on v3.9.x (typically the dev fleet, not Saylor production), v4.0 adds:

- **M1 — Adaptive quiz mode** (already in v3.9.33) — no admin work required; appears automatically when objectives exist.
- **M2 — Focus-next starter** (already in v3.9.33) — no admin work; appears automatically when objectives exist on a mastery-enabled course.
- **M3 — Learner weekly digest** (already in v3.9.34) — soft opt-in chip + `learner_weekly_digest` scheduled task. Default off; per-learner opt-in via the chip on first visit.
- **M6 — Bootstrap-switch consistency** (already in v3.9.33) — visual cleanup on `course_settings.php`. Same form contract; no DB change.
- **M4 — Mastery decay model** — landing in v4.0 with feature flag default *off*.
- **M5 — Mastery-tagged flashcards** — landing in v4.0 with one new column on the flashcards table.
- **M7 — Wiki + narrative** (this page, plus the new Adaptive-Learning-Engine and Mastery-Tracking pages) — informational.

Sites running v3.9.x can upgrade to v4.0 with no admin action required. Existing toggles, providers, and customizations carry forward unchanged.

## Deprecations and breaking changes

Kept short and intentional. v4.0 is not a "rewrite everything" release.

- **PHP 7.x compat removed.** `$plugin->requires` stays at Moodle 4.5 (PHP 8.1+). Already required in v3.9.x; this is just the formal v4.0 line.
- **Bootstrap switches removed from `course_settings.php`** (v3.9.33 / M6). The form contract is unchanged — same `name=` and `value=` on the inputs — so saved values are not affected. Anyone scraping the page DOM by `.custom-control-input` selector will need to update.
- **Per-toggle `save_*` POST params** (`save_socratic`, `save_flashcards`, `save_sandbox`, `save_essay`, `save_we`, `save_digest`) — already gone in v3.9.31; mentioning here for the v4.0 cumulative list.
- **Legacy binary `.ppt` files** — RAG ingestion does not handle the legacy format. Re-save as `.pptx`.

## Open coordination items for the v4.0 production rollout

These are decisions that need a human before the cut:

- **Confirm exact prod baseline.** Memory note from 2026-04-13 says v3.4.5; verify with `php admin/cli/cfg.php --component=local_ai_course_assistant --name=version` on each prod host before scheduling.
- **Cloudflare Worker account ownership.** Currently on Tom's personal account; for prod, decide whether to migrate to a Saylor-owned Cloudflare account so the Worker survives staffing changes.
- **Legal sign-off on default privacy notice text**, or supply override HTML.
- **Pre-set Spend Guard caps** on each prod site — don't accept defaults.
- **Confirm prod DBA has table-level dump scripted and tested.**
- **Decide whether to backport any feature flags to default-on for Saylor** (consent banner is mandatory; everything else can stay off).
- **Prepare learner email + KB article** for the consent banner.
- **Prepare instructor email** summarising new optional features (mastery tracking, weekly digest, Socratic mode, etc.).
- **Mastery decay default** — keep off in v4.0 launch; flip default-on in v4.1 after we have data.

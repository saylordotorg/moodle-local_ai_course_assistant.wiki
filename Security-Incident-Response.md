# Security Incident Response

The runbook for SOLA when something goes wrong in production. Linear, prescriptive, no commentary. Every step has a single owner and a hard time bound.

## Triggers

Any of the following starts the runbook:

- A vulnerability is reported via responsible disclosure (`security@saylor.org`, GitHub Security Advisory, partner ticket).
- Audit log shows credential leak, prompt-injection success, or PII echo (validators 36/36 should catch first; this is a spot-check failure).
- Spend dashboard shows a runaway cost spike not consistent with traffic.
- An LLM provider returns harmful content not blocked by the runtime guard.
- Any plugin behaviour that risks learner safety or learner trust.

## Time-bound response

| Step | Owner | Bound | What |
|------|-------|-------|------|
| 1 | On-call admin | 5 min | Acknowledge the trigger and decide scope. Full kill or subsystem? See Decision tree below. |
| 2 | On-call admin | 10 min | Run the emergency disable CLI on every affected production site. Capture stdout. |
| 3 | On-call admin | 30 min | Pull the audit log for the trigger window. Forward to triage channel. |
| 4 | Triager | 4 hr | Reproduce on dev or staging. Identify scope (which learners, which courses, which providers). |
| 5 | Triager | 24 hr | Patch. Ship as a hotfix release. Run the full test suite locally before tag. |
| 6 | On-call admin | 2 hr after patch | Re-enable subsystems with `--restore`. Verify on a single site before the rest. |
| 7 | Triager | 1 week | Post-mortem document in `.drafts/incident-YYYY-MM-DD-<short>.md`. Include: trigger, scope, root cause, fix, prevention. |

## Decision tree — what to disable

Walk top-down; first match wins.

- **Suspected credential leak (API key, JWT, learner PII in output)**  
  → `php admin/cli/emergency_disable.php` (full kill, default).

- **Misbehaving LLM provider (jailbreak success, harmful response)**  
  → For chat: `php admin/cli/emergency_disable.php --chat --reason="<provider>: <signature>"`. For voice: `--voice`.

- **Runaway cost / spend spike**  
  → `php admin/cli/emergency_disable.php --chat`. The `spend_cap_site=0` path returns "budget paused" to learners cleanly. Investigate cause before re-enabling.

- **RAG returning wrong / cross-course content**  
  → `php admin/cli/emergency_disable.php --rag`. Chat continues without retrieved context.

- **Outreach email loop / wrong recipient**  
  → `php admin/cli/emergency_disable.php --outreach`. Stops streak / digest / milestone sends. Chat continues.

- **Unsure of blast radius**  
  → Default `--all`. Cheaper to take the whole system down for 30 minutes than to spend 30 minutes deciding.

## Step 2 — Run the disable CLI

Every Saylor production site listed in `deploy_dev.py --target` (read-only here for the production list — Catalyst manages prod):

```bash
ssh <host>
cd <moodle-dir>
php admin/cli/emergency_disable.php --reason="<one-line reason>"
```

The CLI:

- Sets `enabled=0` (master switch) — chat widget stops rendering, SSE rejects, scheduled tasks short-circuit.
- Sets `voice_active_realtime=''` (after stashing prior value).
- Sets `rag_enabled=0` and `rag_auto_reindex_drifted=0`.
- Sets `outreach_master_enabled=0`.
- Writes an audit row keyed `emergency_disable` with the reason + flags + invoker.
- Purges all caches so the change is immediate on the next request.

To narrow to one subsystem add the relevant flag (`--voice`, `--rag`, `--outreach`, `--chat`).

## Step 3 — Pull the audit log

```bash
mysql -e "SELECT timecreated, action, userid, courseid, ipaddress, details
          FROM mdl_local_ai_course_assistant_audit
          WHERE timecreated >= UNIX_TIMESTAMP() - 3600
          ORDER BY timecreated DESC
          LIMIT 200" > /tmp/sola-incident-$(date +%s).tsv
```

Adjust the window and `LIMIT` to the trigger time. The audit table records every `message_sent`, `runtime_validator_fail`, `consent_given`, `data_download_self`, `admin_export_learner_data`, `sse_error`, `model_fallback`, and now `emergency_disable` event.

## Step 5 — Patch and ship

The hotfix path follows `CLAUDE.md` release-process steps with one extra: **the patch must include a regression test or static-analysis gate that would catch the same bug class in CI**. No exception.

If the bug is in a partner plugin or upstream Moodle, file a GitHub Security Advisory on the relevant repo and link it in the post-mortem.

## Step 6 — Re-enable

After the patch is deployed and verified on one site:

```bash
php admin/cli/emergency_disable.php --restore   # re-enables everything that was disabled
```

To re-enable just one subsystem, repeat the same flags you used to disable it:

```bash
php admin/cli/emergency_disable.php --restore --voice
```

## Step 7 — Post-mortem

`.drafts/incident-YYYY-MM-DD-<short>.md` template (paste in, fill out):

```markdown
# Incident YYYY-MM-DD — <one-line title>

## Trigger
What surfaced the issue and at what time?

## Scope
Which learners / courses / providers / sites were affected?

## Timeline
HH:MM — trigger fired
HH:MM — emergency disable run (which flags?)
HH:MM — root cause identified
HH:MM — patch landed (link to commit)
HH:MM — re-enable

## Root cause
What was actually wrong. Single paragraph.

## Fix
What changed. Link the diff or the merged PR.

## Prevention
What test, gate, or runbook step would have caught this earlier? Did it ship as part of the fix?

## Open follow-ups
Anything not in the patch but on the list to address.
```

## Disclosure channel

Report a SOLA security issue to `security@saylor.org` or open a GitHub Security Advisory on the [saylordotorg/moodle-local_ai_course_assistant](https://github.com/saylordotorg/moodle-local_ai_course_assistant) repo. The team aims to acknowledge within 1 business day and patch HIGH or CRITICAL within 7 days.

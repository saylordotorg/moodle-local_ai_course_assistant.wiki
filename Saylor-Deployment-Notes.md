# Saylor Deployment Notes

This page collects the operational notes that are specific to the original Saylor University deployment. Other institutions do not need any of this; it is preserved here as a reference for the Saylor team and as an example of one way to run the plugin at scale.

The plugin itself is fully institution agnostic: everything described below can be swapped out for your own hosts, courses, scripts, and allowlists.

## Origin

The plugin was originally built by Tom Caswell and David Ta at Saylor University, open-sourced under GPLv3 for any institution to deploy and brand. See [CREDITS.md](https://github.com/saylordotorg/moodle-local_ai_course_assistant/blob/main/CREDITS.md) for details.

## Saylor hosting topology

| Environment | Host | Notes |
|---|---|---|
| dev (default) | `dev.sylr.org` | Primary dev target. Used for day to day integration testing. |
| dev405 | `dev405.sylr.org` | Moodle 4.5 parity environment. |
| dev500 | `dev500.sylr.org` | Moodle 5.0 parity environment. |
| dev501 | `dev501.sylr.org` | Moodle 5.0.1 parity environment. |
| Production (Learn, Degrees) | Managed by Catalyst IT Canada | Deployed through the Catalyst change window. |

Learn and Degrees production hosting is managed by Catalyst IT Canada. Production deploys go through the scheduled Catalyst change window rather than the `deploy_dev.py` pipeline below.

## `deploy_dev.py` script

`deploy_dev.py` at the repo root packages the plugin as a tarball, uploads it to S3, and extracts it onto one or more Saylor dev hosts via rsync.

- `deploy_dev.py --target dev` (default): deploys to `dev.sylr.org` only.
- `deploy_dev.py --target 405` | `500` | `501`: deploys to the matching parity environment.
- `deploy_dev.py --target all`: deploys to dev, dev405, dev500, and dev501 in sequence using one tarball and one S3 upload. The tarball is extracted into a per-target scratch directory so parallel rsync runs do not collide.
- Includes an upgrade safety net: re-checks for pending upgrades after the main loop.
- Includes a version verification step that confirms the deployed version matches what was expected.

### AppleDouble fix

The Saylor plugin source lives in Dropbox, which means macOS metadata files (`._*` AppleDouble companions to every real file) can sneak into a tarball built on a developer's Mac. When those `._*` files end up inside `local/ai_course_assistant/amd/src/`, Moodle's AMD aggregator tries to parse them as JavaScript and the entire AMD bundle for the site fails to build, which bricks the widget until cache purge.

`deploy_dev.py` excludes `._*` files from its tarball to prevent this. If you see AMD failures after a deploy, confirm no AppleDouble files reached the plugin directory on the target host.

## BUS101 smoke test

BUS101 "Introduction to Business" on `dev.sylr.org` is the canonical smoke test course. After every dev deploy:

1. Open BUS101 as a test student.
2. Confirm the chat widget opens, greets by first name, and streams a reply to a simple question.
3. Run one practice quiz end to end (setup panel -> answer -> score summary).
4. Toggle voice mode on and off to confirm the Realtime token endpoint responds.
5. Check the Analytics dashboard -> By Course and confirm the new message appears in BUS101's row.

This catches regressions that do not surface in unit tests (hook injection, SSE streaming, provider token flow, analytics ingestion) before a release moves to production.

## Cloudflare allowlist for `resources.saylor.org`

Saylor's transcript assets live on `resources.saylor.org`, which sits behind Cloudflare. When the RAG indexer fetches transcripts:

- Cloudflare's bot-fight rules can serve a challenge page instead of the transcript body.
- The plugin detects challenge pages and skips them so they never pollute the embedding store.
- For reliable fetches at scale, Saylor allowlists the indexer's source IP range in Cloudflare (Rule -> Skip managed challenge for specific IPs).
- The indexer also sends a full Chrome-desktop request header set (Accept, Accept-Language, Accept-Encoding, Sec-Fetch-*, Sec-Ch-Ua-*, Upgrade-Insecure-Requests, DNT, Priority) and auto-decodes gzip/br as defence in depth. The IP allowlist is still the actual bypass.

Other institutions hosting transcripts behind a WAF should adopt a similar allowlist for their indexer source IP, or fetch transcripts from a host that does not challenge server-to-server requests.

## Saylor branding defaults

For Saylor deployments, set the Branding & UI admin page to:

- Institution Name: `Saylor University`
- Institution Short Name: `Saylor U`
- Assistant Display Name: `Saylor Online Learning Assistant`
- Assistant Short Name: `SOLA`
- RAG Transcript URL Pattern: `resources\.saylor\.org/transcripts/[^"'\s>]+`

Fresh installs now ship with generic placeholders (`Your Institution`, `Online Learning Assistant`, `Assistant`) so other institutions can customize without sifting through Saylor-specific defaults. Existing Saylor sites keep their DB-saved values across upgrades.

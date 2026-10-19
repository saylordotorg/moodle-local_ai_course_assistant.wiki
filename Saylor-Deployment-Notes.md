# Saylor Deployment Notes

This page collects the operational notes that are specific to the original Saylor University deployment. Other institutions do not need any of this; it is preserved here as a reference for the Saylor team and as an example of one way to run the plugin at scale.

The plugin itself is fully institution agnostic: everything described below can be swapped out for your own hosts, courses, scripts, and allowlists.

## Origin

The plugin was originally built by Tom Caswell and David Ta at Saylor University, open-sourced under GPLv3 for any institution to deploy and brand. See [CREDITS.md](https://github.com/saylordotorg/moodle-local_ai_course_assistant/blob/main/CREDITS.md) for details.

## Saylor hosting topology

| Environment | Host | Notes |
|---|---|---|
| dev | `dev.sylr.org` | Moodle 4.5. Runs as a container since 2026-10-06. Day to day integration testing. |
| alpha | `alpha.sylr.org` | Moodle 5.3. Runs as a container since 2026-10-06 (`dev503.sylr.org` redirects here). |
| Production (Learn, Degrees) | Managed by Catalyst IT Canada | Deployed through the Catalyst change window. |

Learn and Degrees production hosting is managed by Catalyst IT Canada. Production deploys go through the scheduled Catalyst change window, not the dev deploy described below.

## Deploying to the dev sites

Since 2026-10-06 `dev.sylr.org` and `alpha.sylr.org` run as containers with the plugin baked into the image. The earlier parity sites (dev405, dev500 and dev501) were retired in that move.

- Deploy the **published GitHub release zip**, not a checkout of the repo. The zip leaves out dev-only files such as source maps, the `cdn/` build tooling and scripts.
- Use the container deploy tool the Saylor IT team keeps outside this repository (it holds account details). Run its `--dry-run` first, then deploy one site at a time. It archives the previous plugin bundle, rebuilds the image, switches the service, runs the Moodle upgrade, and checks the plugin's build number in the site database. It also takes a deploy lock so two people cannot deploy at once.
- `deploy_dev.py` at the repo root is **retired** for these sites. It only reaches the old servers, and its smoke test hits the public hostname, so it can report success while changing nothing. It refuses to run unless `--legacy-ec2` is passed.

### AppleDouble fix

The Saylor plugin source lives in Dropbox, which means macOS metadata files (`._*` AppleDouble companions to every real file) can sneak into a tarball built on a developer's Mac. When those `._*` files end up inside `local/ai_course_assistant/amd/src/`, Moodle's AMD aggregator tries to parse them as JavaScript and the entire AMD bundle for the site fails to build, which bricks the widget until cache purge.

The container deploy tool refuses a release zip or plugin bundle that contains `._*` files. If you see AMD failures after a deploy, confirm no AppleDouble files reached the plugin directory in the image.

## BUS101 smoke test

BUS101 "Introduction to Business" on `dev.sylr.org` and `alpha.sylr.org` is the canonical smoke test course. After every dev deploy:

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

For Saylor deployments, set the Essentials admin page (Branding section) to:

- Institution Name: `Saylor University`
- Institution Short Name: `Saylor U`
- Assistant Display Name: `Saylor Online Learning Assistant`
- Assistant Short Name: `SOLA`
- RAG Transcript URL Pattern: `resources\.saylor\.org/transcripts/[^"'\s>]+`

Fresh installs now ship with generic placeholders (`Your Institution`, `Online Learning Assistant`, `Assistant`) so other institutions can customize without sifting through Saylor-specific defaults. Existing Saylor sites keep their DB-saved values across upgrades.

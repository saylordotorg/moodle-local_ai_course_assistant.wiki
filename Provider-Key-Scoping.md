# Provider Key Scoping

Concrete guidance on the minimum permissions an SOLA admin should grant the API keys SOLA stores. Pasted to admins as part of the v5.4.5 production-readiness hardening.

The general rule: **every key SOLA holds is a fingerprint waiting to leak.** If the worst-case is "an attacker exfiltrates this key from `mdl_config_plugins` via SQLi or a backup leak," the impact should be bounded by the key's permissions, not by SOLA's runtime guards.

## OpenAI

Use a **project-scoped** API key, not a user-level one. Console: API keys → Create new secret key → Permissions: Restricted.

| Permission | Setting |
|------------|---------|
| Models | Read & Write |
| Realtime | Write (only if voice mode is enabled) |
| Audio | Write (only if TTS / STT is enabled) |
| Embeddings | Write (only if RAG is enabled) |
| Threads / Files / Vector stores | **None** |
| Fine-tuning | **None** |
| Assistants | **None** |
| Batch | **None** |
| Project Admin | **None** |

Set a project-level monthly spend cap that matches your `spend_cap_site` setting in SOLA admin × 1.2 — the SOLA cap is enforced at request time but the OpenAI cap is the safety net if SOLA's tracker drifts.

Rotate quarterly or when staff with access turns over.

## Anthropic (Claude)

Use a **workspace-scoped** API key. Console: Settings → API Keys → Create Key.

- Workspace: a dedicated workspace for SOLA, separate from any other Saylor project.
- Spend limit: set on the workspace, not the key.
- IP allowlist: enabled, restricted to your Moodle outbound IPs and the Cloudflare Worker (if `xai_proxy_url` is also routed through Anthropic in your config — usually it is not).

Rotate quarterly.

## Google AI Studio (Gemini) / Vertex AI

Use a Vertex AI **service account** with a single role: `roles/aiplatform.user`. Do not use API keys — service accounts have IP allowlisting and audit logging that API keys don't. Generate a JSON key, paste into SOLA's `apikey` field as a single line.

For projects without Vertex AI access (rare): a Google AI Studio API key is acceptable but you lose IP allowlist; rely on the SOLA-side spend cap.

## xAI (Grok)

xAI does not offer scoped keys — the master key has full account access. **Mitigation**: SOLA never embeds the xAI key in browser-reaching code. The Cloudflare Worker at `services/xai_rt_proxy/` holds the key (`wrangler secret put XAI_API_KEY`) and validates per-session HMAC tokens before opening the upstream WebSocket. SOLA's database stores only the proxy URL and the JWT signing secret, not the xAI key itself.

If you operate xAI directly without the proxy: keep the key in `apikey` config and accept that the key has full account scope. Set an account-level spend cap as the safety net.

## Mistral / Cohere / Together / OpenRouter / Minimax / DeepSeek

These providers either don't offer scoped keys or the scoping options are minimal. Mitigations:

- Hold one key per project; never reuse a key across products.
- Set a provider-level monthly spend cap if available.
- Rotate every 90 days regardless.
- Monitor the SOLA spend dashboard weekly and confirm against the provider's billing console at month end.

## Local / self-hosted (Ollama, custom)

For self-hosted backends: SOLA's `apikey` field is a shared secret between SOLA and your inference server, not a third-party token. Treat it like an internal service password — at least 32 random characters, rotated when staff turns over, never written to logs.

## Embedding provider (RAG)

The embedding key is usually the same OpenAI / Anthropic / Google key as the chat provider. If you use a separate provider for embeddings (e.g., a smaller / cheaper model), apply the same scoping above. The embedding endpoint typically does not need Realtime, Audio, or Fine-tuning permissions.

## Voice provider

Realtime voice always reaches a third-party WebSocket. Two patterns:

- **Direct (`provider=openai` voice mode)**: SOLA mints an OpenAI ephemeral client secret (~60s lifetime) and hands it to the browser. Master key stays server-side. Required: OpenAI master key with Realtime: Write only.
- **Proxied (`provider=xai`)**: SOLA mints a JWT scoped to (user, course, voice, nonce) and embeds it in the proxy URL. Cloudflare Worker validates and forwards. Master xAI key never leaves the Worker.

Voice TTS (the non-realtime spoken responses) uses the OpenAI Audio: Write permission only.

## Validation

After setting up keys, confirm scoping with:

```bash
# OpenAI: should respond with the model list
curl -s https://api.openai.com/v1/models -H "Authorization: Bearer $KEY" | head -5

# Should NOT respond — fine-tuning is intentionally denied
curl -s https://api.openai.com/v1/fine_tuning/jobs -H "Authorization: Bearer $KEY" | head -5
# Expect: {"error": {"message": "You exceeded your current quota..." OR "Permission denied" — depending on plan}
```

If a denied endpoint actually responds, the key is over-scoped. Rotate immediately.

## Key rotation cadence

| Trigger | Action |
|---------|--------|
| 90 days elapsed | Rotate. |
| Staff with access leaves Saylor | Rotate same day. |
| Vulnerability reported affecting key handling | Rotate before re-enable in the incident runbook. |
| Provider issues a security advisory | Rotate. |
| You discover a key on a laptop, in a Slack message, or in a doc | Rotate now. Audit how it got there. |

Rotation in SOLA: paste the new key into the admin settings UI, save. The change is immediate — `base_provider::create_from_config` reads the config row on every instantiation, no cache. The old key works until you revoke it on the provider side; rotate-and-revoke as one step where supported.

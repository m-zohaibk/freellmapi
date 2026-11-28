# freellmapi-live — what this fork changes

A personal fork of [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) (MIT), made for one reason:

## The problem

FreeLLMAPI's model catalog is a signed document served from `api.freellmapi.co`. The app polls it every 12 hours, but **the server decides what you get by license**:

- Premium license → the "live" tier, refreshed every 2–3 days
- Free (no license) → a **monthly snapshot**

So on the free plan, a model a provider launches today can take **up to ~30 days** to appear in your dashboard — the app reports the models as synced ~30 days late. No client setting can change this: the snapshot itself is only republished monthly, and responses are Ed25519-signed (a fake catalog is rejected by design).

## The fix: ask the providers directly

Your providers already know their current model lists — every OpenAI-compatible API serves `GET /models`. FreeLLMAPI even ships a discovery engine (`server/src/services/builtin-model-discovery.ts`), but upstream restricts it to two catalog-less platforms (`longcat`, `siliconflow`), manual mode by default, because the signed catalog is meant to stay authoritative.

This fork turns that engine into **live discovery**:

- **On by default** (`LIVE_MODEL_DISCOVERY` unset = on; `=off` restores exact upstream behavior).
- At boot (~30s in) and then **every hour** (`LIVE_DISCOVERY_INTERVAL_MS`), the server asks **every platform you hold a key for** what it serves right now, and registers anything new immediately. New model today → in your router today, usually within the hour. Adding a key also triggers a pass for that platform.
- Covers all OpenAI-compatible built-ins (Groq, OpenRouter, Mistral, Cerebras, Requesty, OpenCode Zen, and the rest), plus **Google AI Studio** and **Cohere** through their OpenAI-compatible `/models` endpoints (discovery-only shims; chat traffic still uses the native adapters).
- Not covered: Cloudflare Workers AI (its `/models` URL embeds the account id, which lives inside the stored key — no static shim works) and native-only providers without a compatible `/models`.

## Safety — the catalog still wins

- Registration is **INSERT-only** with `source='discovered'`: a discovered row never overwrites or outranks a catalog or user row; if the signed catalog later adopts the model, it takes over the row.
- Models you delete stay deleted (catalog tombstones are honored by every pass).
- The free-only filter still applies: models the provider prices above free are skipped when `CUSTOM_MODEL_SYNC_FREE_PATTERNS` is set, and non-chat models (embeddings, image, audio…) are never auto-registered.
- Discovery only ever surfaces models **your own provider key** can already call. Nothing is unlocked that the provider doesn't serve to your account.

## Knobs

| Env var | Default in this fork | Meaning |
|---|---|---|
| `LIVE_MODEL_DISCOVERY` | `on` | `off` = upstream behavior |
| `LIVE_DISCOVERY_INTERVAL_MS` | `3600000` (1h) | Poll cadence |
| `BUILTIN_MODEL_DISCOVERY` | `auto` (via live mode) | `manual`/`off` still respected |

## Changed files

- `server/src/services/builtin-model-discovery.ts` — live mode, eligibility, shims, hourly + boot scheduling
- `.env.example` — documented the new vars
- `FORK.md` — this file

Everything else is untouched upstream code. The catalog sync itself is unchanged (still 12h, still signed) — it just stops being the only way new models arrive.

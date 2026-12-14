# Changelog

## [1.2.0] - 2026-12-14

- Footer now displays running cache hit-rate alongside the TTL countdown: `⏳ cache 12:34 · hit 97%`.
  - Hit rate is computed from session usage data (`cacheRead / (input + cacheRead)`).
  - Color-coded: green ≥90%, yellow ≥50%, red <50%.
  - Recomputed on every render tick so new responses are picked up immediately.
  - Seeds from existing session entries on `session_start` for resume support.

## [1.1.0] - 2026-12-14

- Added `/cache-stats` command: cache hit-rate statistics from session usage data.
  - `/cache-stats` — current session only.
  - `/cache-stats N` — scan the last N session files (globbed from `~/.pi/agent/sessions/`), newest first.
  - Shows overall hit rate, hit rate by request-gap bucket (<30s / 30s-2m / 2m-10m / 10m-30m / 30m-1h / 1h-3h / 3h+), and top-5 models by token volume.
  - Helps diagnose whether misses are caused by TTL expiry vs LRU eviction vs context rewrites.
- README updated with `/cache-stats` usage and example output.

## [1.0.0] - 2026-11-24

Initial release.

- Footer countdown for provider prompt-cache expiry: green / yellow (<5 min) / red (expired), refreshed every second and reset on every provider request.
- Layered TTL resolution (first match wins): session override (`/cache-ttl 90m`) → `PI_CACHE_TTL_SECONDS` env → model `promptCache` declaration → per-provider measured table → unknown.
- Three display modes matching real cache mechanisms: `fixed` countdown, `LRU idle` age (deepseek / local models, no fixed expiry), and gray `idle ·TTL?` when the provider does not publish a TTL.
- Built-in provider table with measured/documented values (xiaomi ≈2h measured, anthropic 5min/1h, openai ~10min estimate, deepseek LRU, siliconflow/relay unknown).
- Resume-aware: seeds the countdown from the last assistant message in the session file.
- Re-resolves the profile on `/model` switches.
- `/cache-ttl` command: show status and TTL source, set a session override (`90 | 90s | 90m | 2h`), clear it with `auto`.
- Zero cost: no network requests, no LLM calls; reads local session state only.

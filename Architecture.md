# Architecture

## Diagrams

![schema](https://raw.githubusercontent.com/sudo-adduser-jordan/ztripwire/main/assets/schema.svg)

![architecture](https://raw.githubusercontent.com/sudo-adduser-jordan/ztripwire/main/assets/architecture.svg)

Regenerate with `task diagram`. Needs ffmpeg + Playwright Chromium + migrated dev DB.

## Request path

```
Browser -> Bandit :4000 -> Endpoint -> Router
  /health -> HealthController (no session, no repo, no ESI)
  / -> HomeController
  /dashboard, /:system_name -> DashboardLive + map/signatures/system/notes/navigation/settings components
  /auth/* -> AuthController (browser pipeline + auth rate limit)
```

Security headers per request: CSP with nonce, `connect-src 'self'` + request-derived LiveView socket origin (never bare `ws:`/`wss:`), `frame-ancestors 'none'`, COOP `same-origin`, permissions-policy, `DENY` framing. CSRF state around OAuth callback, signed cookies, `secure` in prod, 1 MB body cap, IP rate limit on `/auth`.

Files: `lib/ztripwire_web/endpoint.ex`, `router.ex`, `plugs/client_ip.ex`, `plugs/rate_limit.ex`, `plugs/wide_event.ex`.

## Contexts

| Area | Files |
|---|---|
| Accounts, SSO/JWT, Vault | `lib/ztripwire/accounts.ex`, `sso.ex`, `sso/jwt.ex`, `vault.ex`, `ecto_types/encrypted_binary.ex` |
| Mapping, wormholes, systems | `mapping.ex`, `mapping/schemas.ex`, `mapping/links.ex`, `wormholes.ex`, `wormhole_systems.ex`, `systems.ex`, `systems/stores.ex`, `data.ex` |
| Signatures | `signatures.ex`, `signatures/parsed.ex` |
| Masks | `masks.ex`, `masks/schemas.ex` |
| Tracking + ESI | `tracking.ex`, `tracking/presence.ex`, `tracking/poller.ex`, `esi.ex`, `esi/client.ex`, `rate_limit.ex`, `sync_server.ex` |
| SDE | `sde.ex`, `sde/schemas.ex`, `sde/sync.ex`, `mix/tasks/ztripwire.sync_sde.ex`, `build_wormhole_systems.ex`, `backfill_system_data.ex` |
| Demo | `demo.ex`, `demo/fixture.ex`, `demo/support.ex` |
| Settings/layouts/favorites | `settings.ex`, `layouts.ex`, `favorites.ex`, `markdown.ex`, `eve_images.ex`, `zkill.ex`, `ev_escout.ex` |
| LiveView | `live/dashboard_live.ex`, `map/signatures/system/notes/navigation/settings/*_component.ex`, `live/log.ex` |

## Key decisions

- SQLite via `ecto_sqlite3`. Single node: rate-limit counters, ESI caches and refresh serialization are node-local. Run one instance.
- Cloak `EncryptedBinary` for per-character ESI refresh tokens. Two acknowledged Cloak advisories (CVE-2026-95105 AES-CTR, CVE-2026-94206 PBKDF2) do not apply — neither cipher/field is used here.
- ESI client caches per subject with ETag revalidation, enforces per-source rate budgets.
- `GET /health` stays session/repo/ESI free. Docker `HEALTHCHECK` and `serve-prod` poll it.
- Migrations encode domain fixes: reset tracked characters, purge EVE-Scout imports, delete unconnected Jita, gate-signature permanence + backfill, detached map systems. See `priv/repo/migrations/`.

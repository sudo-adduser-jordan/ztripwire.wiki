# Configuration

## Environment variables

| Variable | Purpose |
|---|---|
| `EVESSO_CLIENT_ID` | EVE application client id; required for SSO. Demo mode works without it. |
| `EVESSO_CLIENT_SECRET` | EVE application secret (alias `EVESSO_SECRET_KEY`). |
| `EVESSO_CALLBACK_URL` | Overrides request-derived callback. Dev default is `http://localhost:4000/auth/evesso/callback`. Set public HTTPS URL behind a proxy. |
| `COMMIT_HASH` | Deployment SHA recorded in every log event (`env.commit_hash`). Docker sets via `--build-arg COMMIT_HASH=$(git rev-parse HEAD)` (alias `GITHUB_SHA`). |
| `ZTRIPWIRE_CLOAK_KEY` | Cloak key for encrypted ESI refresh tokens. Stored at `priv/secrets/<env>/cloak_key`. |
| `PHX_SECRET_KEY_BASE` | Phoenix secret. Stored at `priv/secrets/<env>/phx_secret_key_base`. |

Example `.env`:

```sh
export EVESSO_CLIENT_ID=
export EVESSO_CLIENT_SECRET=
export EVESSO_CALLBACK_URL=https://tripwire.example.com/auth/evesso/callback
```

## Secrets layout

- `priv/secrets/dev/` and `priv/secrets/prod/`, files mode 0600, dirs 0700.
- `.env` mode 0600.
- `task secrets TARGET_ENV=dev|prod` is idempotent: keeps existing files, stores env override if present, generates otherwise.
- Prod guard: if `priv/db/ztripwire-prod.db` exists but `priv/secrets/prod/cloak_key` is missing, `task secrets` refuses to generate a new key. Stored refresh tokens would become unreadable. Restore the original key or the secrets dir.

## SSO callback

- Dev: `http://localhost:4000/auth/evesso/callback` must match the EVE application registration.
- Prod behind TLS proxy: set `EVESSO_CALLBACK_URL` to the public HTTPS URL. Proxy must forward `x-forwarded-proto`, `x-forwarded-host`, `x-forwarded-port`.
- Routes: `GET /auth/:provider`, `GET /auth/:provider/callback`, `POST /session/mask/:id`, `POST /session/:eve_id`, `DELETE /logout`. Auth routes rate-limited to 30 (`ZtripwireWeb.Plugs.RateLimit`, bucket `:auth`).

## Runtime config

See `config/config.exs`, `dev.exs`, `prod.exs`, `runtime.exs`. Prod reads secrets and env at boot. Docker mounts volumes at `/app/priv/db` and `/app/priv/secrets`.

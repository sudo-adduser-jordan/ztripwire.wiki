# Installation

Onboarding for a new contributor or self-hoster. Goal: running dev server in under 5 minutes after dependencies exist.

## Prerequisites

- Elixir + Mix, Node + npm, curl
- ffmpeg + Playwright Chromium only for `task diagram`
- Port 4000 free. Browse `http://localhost:4000`, not `127.0.0.1` — SSO callback is registered for `localhost`.

## First-time setup

```sh
task setup
```

What it does, in order:

1. `task install` — `mix deps.get`, `mix assets.setup`, `npm ci --prefix assets`
2. `task secrets TARGET_ENV=dev` — generates `priv/secrets/dev/cloak_key` and `phx_secret_key_base` (0600)
3. `mkdir -p priv/sde logs/test logs/errors`, `chmod 600 .env priv/db/*.db`
4. Downloads SDE zip in strict mode, runs `mix ztripwire.build_wormhole_systems`
5. `mix ecto.setup`, `mix ztripwire.sync_sde`, `mix assets.build`

## Daily dev loop

```sh
task dev
# open http://localhost:4000
```

Runs: `task stop`, secrets, SDE refresh (warn mode), `mix ecto.migrate`, `mix ztripwire.sync_sde`, `mix phx.server`.

## Migrate and test

```sh
task migrate
mix test
mix test path/to/file_test.exs
task test:parallel PARTITIONS=4
mix precommit
```

`task migrate` migrates dev + test, runs `backfill_system_data` and `sync_sde`. `mix precommit` is format + warnings-as-errors + tests.

## Troubleshooting

| Symptom | Fix |
|---|---|
| SDE download fails in `dev` | Continues with existing SDE; gate neighbours unavailable. `setup` uses strict mode and fails instead. |
| Port 4000 busy | `task stop` kills `mix phx.server` bound to this checkout. |
| DB locked | Stop other servers from this checkout, retry `mix ecto.migrate`. |
| Missing secrets | `task secrets TARGET_ENV=dev` recreates. Prod path is stricter — see [[Configuration]]. |

See also: [[Configuration]], [[Deployment]], [[Operations]].

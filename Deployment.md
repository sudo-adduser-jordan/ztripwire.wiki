# Deployment

Runbook for prod release and reboot.

## When to use

First prod start, new release, host reboot, SDE refresh with migrations.

## Prerequisites

- Volumes/files: `priv/db/ztripwire-prod.db`, `priv/secrets/prod/` (0600). Back both up before first start — tokens need the original Cloak key.
- Env: `EVESSO_CLIENT_ID`, `EVESSO_CLIENT_SECRET`, `EVESSO_CALLBACK_URL` (public HTTPS), `PHX_SECRET_KEY_BASE`, `ZTRIPWIRE_CLOAK_KEY` or files on disk.
- TLS proxy must set `x-forwarded-proto`, `x-forwarded-host`, `x-forwarded-port`.
- One instance only (node-local ESI cache + rate limits + refresh lock).

## Procedure: bare metal

```sh
task start
# polls http://localhost:4000/health, tails logs/prod.log on failure
```

Steps inside: `task stop`, SDE refresh, `MIX_ENV=prod mix ecto.migrate`, `backfill_system_data`, `sync_sde`, `tailwind --minify`, `esbuild --minify`, `phx.digest`, detached `mix phx.server`.

DB-only:

```sh
task migrate:prod
```

Stop:

```sh
task stop
```

## Procedure: Docker

Image `ghcr.io/sudo-adduser-jordan/ztripwire:0.0.1` and `:latest`. Build pins Elixir 1.19.4 / Erlang 28.5 / Node 24, verifies SDE SHA256, runs as `10001:10001` with volumes `/app/priv/db` + `/app/priv/secrets`.

```sh
task docker:start
# http://localhost:4000
task docker:stop
task docker:remove
```

`docker:start` runs detached with `--restart unless-stopped -p 4000:4000`, passes through `PHX_SECRET_KEY_BASE`, `ZTRIPWIRE_CLOAK_KEY`, `EVESSO_*`. Entrypoint `task docker:serve` migrates + backfills + syncs + serves.

Pull pinned release:

```sh
docker pull ghcr.io/sudo-adduser-jordan/ztripwire:0.0.1
```

## Verify

- `curl -fsS http://localhost:4000/health` returns `{"status":"ok"}` with `cache-control: no-store`.
- Container `HEALTHCHECK` polls `http://127.0.0.1:4000/health` every 30s.
- Check `logs/prod.log` tail on boot failure.

## Rollback

1. `task stop` or `task docker:stop`.
2. Restore `priv/db/ztripwire-prod.db` and `priv/secrets/prod/` from backup. Do not rotate Cloak key alone.
3. Restart prior image tag or checkout prior commit + `task start`.

First start applies migrations that reset `characters.tracked`, purge legacy EVE-Scout imports and backfill gate signatures. See [[Changelog]] Upgrading.

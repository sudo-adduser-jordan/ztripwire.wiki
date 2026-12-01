# Operations

## Logging

One wide event per request per service via `Ztripwire.Log` (`info`/`error` only, JSONL in `logs/`).

Canonical fields: `event`, `request_id`, `outcome` (`success`/`client_error`/`error`), `duration_ms`, `status_code`, `eve_id`, `source`, plus `env` (`environment`, `version`, `commit_hash`).

- HTTP: `ZtripwireWeb.Plugs.WideEvent` starts the event; handlers add context with `WideEvent.put/2`, no extra lines.
- ESI hops emit `esi_request` / `esi_cache_hit`; failures set `outcome: error` sharing `request_id`.
- Rendered 5xx logs the exception behind the error.
- Tests clear global ETS ESI cache + quota counters; log tests must not write to real `./logs/`.

Code: `lib/ztripwire/log.ex`, `lib/ztripwire_web/plugs/wide_event.ex`, `lib/ztripwire_web/live/log.ex`.

## Audit

```sh
task audit
```

Runs `mix hex.audit` + `mix sobelow --skip`. Review Sobelow findings. Known: two Cloak advisories are acknowledged in `mix.exs` (`CVE-2026-95105`, `CVE-2026-94206`) and do not apply here.

## Diagrams

```sh
task diagram
# assets/demo.gif, assets/schema.svg, assets/architecture.svg
```

Needs: `npm` + `ffmpeg` + `assets/node_modules/.bin/mmdc` + Playwright Chromium (`npx playwright install chromium` in `assets/`), migrated dev DB (boots temp dev server).

## Tests

```sh
mix test
task test:parallel PARTITIONS=4
```

CI pins versions — see `.github/workflows/ci.yml`.

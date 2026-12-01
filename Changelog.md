# Changelog

Source of truth is [`CHANGELOG.md`](https://github.com/sudo-adduser-jordan/ztripwire/blob/main/CHANGELOG.md) on `main`. This page is an index — do not duplicate entries here.

## Current

- `0.0.1 — 2026-11-30`: first release. Chain mapping, localized sig parser, permanent gate sigs, notes, ESI tracking, EVE SSO with Cloak tokens, masks + branding, demo mode, system widget, settings/layouts, wide-event logging, Task automation, Docker `ghcr.io/sudo-adduser-jordan/ztripwire:0.0.1`.
- Unreleased: Common theme section in Settings → Themes (Nord, Dracula, Gruvbox, Tokyo Night, Catppuccin, OneDark, Solarized Dark, Everforest).

## Upgrading to 0.0.1

1. Back up `priv/db/ztripwire-prod.db` and `priv/secrets/prod/` — refresh tokens need the original Cloak key.
2. First start resets `characters.tracked`, purges legacy EVE-Scout imports, backfills gate signatures.
3. Run one instance.
4. Docker: pull pinned tag, mount `/app/priv/db` + `/app/priv/secrets`, set `EVESSO_*` + `EVESSO_CALLBACK_URL`, ensure TLS proxy forwards `x-forwarded-*`.

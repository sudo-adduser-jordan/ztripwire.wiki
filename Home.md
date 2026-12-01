# zTripwire Wiki

Wormhole chain mapping for EVE Online: maps, signatures, notes and live character tracking over ESI.

![demo](https://raw.githubusercontent.com/sudo-adduser-jordan/ztripwire/main/assets/demo.gif)

Elixir port of the PHP Tripwire: https://bitbucket.org/daimian/tripwire

## Start here

- New to self-hosting: [[Installation]]
- Configuring SSO and secrets: [[Configuration]]
- Mapping and scanning: [[User-Guide]]
- How it fits together: [[Architecture]]
- Going live: [[Deployment]]
- Logs, audit, diagrams: [[Operations]]
- What changed: [[Changelog]]

## Quick start

```sh
task start
# open http://localhost:4000
```

Demo mode works without EVE SSO credentials. For first-time setup see [[Installation]].

## Stack

Elixir ~> 1.19 / Phoenix ~> 1.8 / LiveView / Ecto + SQLite (`ecto_sqlite3`) / Bandit / Cloak / Ueberauth EVE Online.

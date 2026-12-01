# User-Guide

For the wormholer: chain mapping, scanning, notes, tracking.

## Masks

Personal, public, corporation and alliance chains plus branding. Switch active mask via `POST /session/mask/:id`. Corp/alliance masks gate on SSO scopes before access is granted.

Code: `lib/ztripwire/masks.ex`, `lib/ztripwire/masks/schemas.ex`.

## Chain map

- Mask-scoped maps, multiple views per mask, tree layout.
- Loop closure, branch collapse, placeholders for unmapped holes.
- `/:system_name` URL resolves even on empty chain; switching to empty mask/map clears stale path.
- Empty maps no longer seed Jita.
- Off-chain systems materialize as detached roots.

Code: `lib/ztripwire/mapping.ex`, `lib/ztripwire/mapping/links.ex`, `lib/ztripwire_web/live/map_component.ex`, `navigation_component.ex`.

## Signatures

- Paste parser localized for en/fr/de/ja/ko/ru.
- Captures wormhole type, leads, life and mass, stale detection.
- Bulk select/copy/delete, per-system undo/redo.
- Works on any catalog system including W-space and off-chain — no `Select a system first` flash.
- Permanent gate signatures link stargate neighbours; off-chain k-space promotes onto map via bounded gate route.

Code: `lib/ztripwire/signatures.ex`, `lib/ztripwire/signatures/parsed.ex`, `lib/ztripwire/systems.ex`, `signatures_component.ex`.

## Notes

Per-system Markdown notes with pinning, inline editing and composer.

Code: `notes_component.ex`, `lib/ztripwire/markdown.ex`.

## Character tracking

- Presence, ship and location over ESI.
- Per-character map visibility flag; topbar follows logged-in character.
- Automapper labels jumps; destination and open-in-game actions.
- Characters in off-chain systems keep occupant badge when Known space renders view-only node.

Code: `lib/ztripwire/tracking.ex`, `tracking/presence.ex`, `tracking/poller.ex`, `lib/ztripwire/esi.ex`, `esi/client.ex`, `dashboard_live.ex`.

## System widget

Kill/jump charts, gate-neighbour navigation, favourites capped at 10 with jump-distance leaves, blue loot prices.

Code: `system_component.ex`, `lib/ztripwire/favorites.ex`, `lib/ztripwire/zkill.ex`, `lib/ztripwire/ev_escout.ex`.

## Settings and layouts

- Themes: Nord, Dracula, Gruvbox, Tokyo Night, Catppuccin, OneDark, Solarized Dark, Everforest. Native overlays follow light/dark mode.
- Fonts, map geometry, widgets, layouts, chart preferences.
- Three layout presets plus per-character saved layouts. Presets keep map + signatures visible.

Code: `lib/ztripwire/settings.ex`, `settings/user_settings.ex`, `lib/ztripwire/layouts.ex`, `settings/*_component.ex`.

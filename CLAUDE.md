# CLAUDE.md: greedometer-data

Notes for Claude Code sessions. Start with [README.md](README.md) for the file formats.

- **This repo is generated. Never edit, commit or push here by hand.** Run `python -I tools/publish_data.py --push` in the private `wow-forever-data` repo, which sits beside this folder.
- **What a publish does:**
  1. Writes the rows-only JSONs, `icons.json` and `updated.json` (publish time and newest scan, for the site's footer).
  2. Copies this README and CLAUDE.md in from `wow-forever-data/site/data-repo/`. Edit them there, not here, or the next publish undoes your change.
  3. Makes one fresh orphan commit and force-pushes it.
- **The force-push is by design.** This repo holds only the latest data and never grows. The full history is the append-only scan archive in `wow-forever-data/ah-history/`, which must never be deleted or rewritten.
- **When to publish:** it happens by itself (since 2026-12-10). The Windows scheduled task "Greedometer auto-publish" runs `wow-forever-data/tools/auto_publish.py` every 5 minutes; when the game has saved new scans it runs these three, and they still work by hand:
  1. `lua5.1 tools/sync.lua --no-push` archives new scans and re-exports.
  2. `python -I tools/icons.py --fetch` adds icons for new items (uses `cache/ManifestInterfaceData.csv`).
  3. `publish_data.py --push`.

  Its log is `wow-forever-data/logs/auto_publish.log`.

  GitHub Pages serves the new files about a minute later. The site repo (`greedometer`) is never touched by a data update. See its CLAUDE.md for the site and the local dev server, which also reloads when files here change.
- **Privacy: this repo is public.** The exports' `meta` block holds the export script's text, which includes names and local paths, so `publish_data.py` strips it. Never publish `meta`, emails, paths or account details.
- **The `wow-forever-data` repo itself stays local and is never pushed.**

# WINTER site

Static copy of the WINTER Project website, served by GitHub Pages.

- `index.html` - interface picker
- `download.html`, `winfy.html`, `winhop.html`, `auto-chess.html`, `bot-token.html`, `mouse.html` - download pages
- `winter-client.html` - Winter Client (Minecraft 1.21.11 Fabric client), coming soon
- `wiki.html` - profile / wiki (TH + EN)
- `join.html` - Discord invite
- `404.html` - fallback, same as home
- `updates/` - signed launcher auto-update feed (`stable.json` + per-version `app.asar` and `WINTERUpdate.exe`)

Installers are **not** in this repository. Every download button points to a GitHub Release asset under `releases/download/v1/`; verify files with `SHA256SUMS.txt` from the same release. The launcher's auto-updater reads `https://winter-leake.github.io/winter-site/updates/stable.json` (RSA-SHA256 signed; see the launcher repo's `build/update-manifest.js`).

## Open source

Policy: every downloadable WINTER app must have public source code under [WINTER-LEAKE](https://github.com/WINTER-LEAKE), linked from its download page ("Source code" in the meta row, or beside the Horizon row on `download.html`). New downloadable builds follow the same rule. The source map and release checklist are in `OPEN-SOURCE.md`.

- `download.html` - [winter-launcher](https://github.com/WINTER-LEAKE/winter-launcher) (MIT), [horizon](https://github.com/WINTER-LEAKE/horizon) (LGPL-3.0)
- `winfy.html` - [winfy](https://github.com/WINTER-LEAKE/winfy) (MIT)
- `winhop.html` - [winhop](https://github.com/WINTER-LEAKE/winhop) (MIT)
- `auto-chess.html` - [chess-auto](https://github.com/WINTER-LEAKE/chess-auto) (GPL-3.0)
- `bot-token.html` - [winter-client](https://github.com/WINTER-LEAKE/winter-client) (GPL-3.0)
- `mouse.html` - [mouse](https://github.com/WINTER-LEAKE/mouse) (MIT installer, public-domain cursor art)
- `winter-client.html` - coming soon, no build or download yet
- WinSec was removed from the site (page, home tile, release asset); its source was deleted.
- WinCode was removed from the site (page, home tile); it had no build or download.

## Rebuild

The site is generated from `../dist/worker-sec.js`:

    node ../export-static.mjs      # renders pages + pulls installers from KV
    # then copy site-export\*.html + winter-w.png here and run:
    powershell -File ../deploy-github.ps1

`../deploy-github.ps1` rewrites `downloads\<file>` links to release URLs, pushes `main`, uploads the installers to release `v1`, and enables Pages.

**Warning:** `../worker-sec.js` / `../dist/worker-sec.js` still render Launcher 2.10 (2.32 download page), while this folder is the live 2.41 site with the Horizon row and source links. Do not overwrite these pages from `site-export` until the generator is updated; copy only the files that changed.

## Notes

- Discord auto-join needs a server-side OAuth exchange; on Pages the button opens the server invite instead.
- The admin terminal talks to the Worker at `https://winterclient-api.ohmygodtaaa.workers.dev` (same KV as before).
- No analytics is bundled.
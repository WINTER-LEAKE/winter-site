# Open-source release policy

Every WINTER app offered for download on the WINTER site ships with public source code.
A new downloadable build is not published until its source is public and linked from the
download page.

## Source map (current site)

| App on site | Public source | License |
| --- | --- | --- |
| WINTER Launcher 2.41 (`download.html`) | https://github.com/WINTER-LEAKE/winter-launcher | MIT (WINTER's own patches/build/setup/update; the SKLauncher base is not redistributed) |
| Horizon 1.21.11 — Winter Edition (`download.html`, More downloads) | https://github.com/WINTER-LEAKE/horizon | LGPL-3.0 (fork of Cha0sCollective/Horizon) |
| WinFy (`winfy.html`) | https://github.com/WINTER-LEAKE/winfy | MIT (bundled Spicetify marketplace files keep their MIT notice) |
| WinHop (`winhop.html`) | https://github.com/WINTER-LEAKE/winhop | MIT (upstream Avatar / ShadowySphinX attribution preserved) |
| Auto Chess 1.1.1 (`auto-chess.html`) | https://github.com/WINTER-LEAKE/chess-auto | GPL-3.0 (python-chess / Stockfish) |
| WINTER Client 3.10.7-v2, Bot Token Login (`bot-token.html`) | https://github.com/WINTER-LEAKE/winter-client | GPL-3.0 (fork of aiko-chan-ai/DiscordBotClient) |
| WINTER Mouse 1.0.0 (`mouse.html`) | https://github.com/WINTER-LEAKE/mouse | MIT (installer/build); cursor art public domain (Night Diamond by 10240rtm, white recolor) |

## Removed from the site

- **WinSec** — removed 2026-12-21 after its source was deleted. `winsec.html`, the home-grid
  tile, the `Winsec.exe` release asset, and its `SHA256SUMS.txt` entry were removed. No
  `WINTER-LEAKE/winsec` repository exists.
- **WinCode** — removed 2027-01-02. It had no build, download, or release asset;
  `wincode.html` and the home-grid tile were removed.

The `DiscordBotClient-3.9.3.exe` portable alternative on `bot-token.html` is an upstream
third-party binary, not a WINTER release; its source is the upstream project.

## Site link rule

Each download page carries a plain "Source code" link in its meta row pointing at the public
repo. `download.html` links the Launcher in its meta row and the Horizon source directly
below the Horizon download row. Keep the link visible, minimal, and inside the existing
black/white styling (no new badge style, no accent colors).

## Release checklist

1. Create or update the public repo under `WINTER-LEAKE` with the matching `LICENSE` and
   third-party notices (MIT for original code, LGPL-3.0 for Horizon, GPL-3.0 for
   GPL-derived apps).
2. Confirm the repo does not contain installers, build outputs, `node_modules`, virtualenvs,
   caches, logs, third-party proprietary binaries, personal path leaks, or secrets/keys.
3. Add the "Source code" link on the download page in `winter-site/` and update the source
   map above.
4. Rebuild only from the up-to-date generator source. `worker-sec.js` / `dist/worker-sec.js`
   still render Launcher 2.10, while `winter-site/` is the live 2.41 site; do not overwrite
   `winter-site/` with `site-export/` until the generator matches.
5. Page-only deploy:

       powershell -ExecutionPolicy Bypass -File deploy-github.ps1 -SkipRelease

   Run a full deploy with release assets only when installers actually changed.
6. Verify every live download page shows a working source link and the repository is public.

## Exceptions and notes

- Horizon upstream CI files under `.github/workflows/` are omitted from the mirror because
  the publishing token lacks GitHub's `workflow` scope; they remain in the upstream repo.
  All source and license files needed to build the binary are present.
- WinSec was released before this policy existed; its source was deleted and the app was
  removed from the site on 2026-12-21 (page, tile, release asset and checksum line).
- **Winter Client (Minecraft)** — `winter-client.html` is a coming-soon page only: no build,
  download, or release asset is published yet.
- Global `AGENTS.md` is not edited for this policy (protected by the secret-code gate);
  the rule lives in this document and `README.md`.

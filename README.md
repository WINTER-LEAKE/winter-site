# WINTER site

Static copy of the WINTER Project website, served by GitHub Pages.

- `index.html` - interface picker
- `download.html`, `winfy.html`, `winhop.html`, `auto-chess.html`, `winsec.html`, `bot-token.html` - download pages
- `wincode.html` - WinCode (OpenCode Edition), coming soon
- `wiki.html` - profile / wiki (TH + EN)
- `join.html` - Discord invite
- `404.html` - fallback, same as home

Installers are **not** in this repository. Every download button points to a GitHub Release asset under `releases/download/v1/`; verify files with `SHA256SUMS.txt` from the same release.

## Rebuild

The site is generated from `../dist/worker-sec.js`:

    node ../export-static.mjs      # renders pages + pulls installers from KV
    # then copy site-export\*.html + winter-w.png here and run:
    powershell -File ../deploy-github.ps1

`../deploy-github.ps1` rewrites `downloads\<file>` links to release URLs, pushes `main`, uploads the installers to release `v1`, and enables Pages.

## Notes

- Discord auto-join needs a server-side OAuth exchange; on Pages the button opens the server invite instead.
- The admin terminal talks to the Worker at `https://winterclient-api.ohmygodtaaa.workers.dev` (same KV as before).
- No analytics is bundled.
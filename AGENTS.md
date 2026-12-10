# labs-site

The public site of Broudy Labs, Julian's studio, at https://labs.broudy.io. Today the studio makes games. Each game has a page, a privacy policy and terms of use here. Google Play, AdMob and the games link to these pages.

Run `otm context --project labs-site` before you work here. Rules, decisions and tasks live in otm.

## How it goes live

1. GitHub Pages publishes branch `main`. A push to `main` changes the live site in about a minute.
2. Do not push to `main` without Julian's OK.
3. The legal pages must never break. A game in a store links to them.

## Change a page

1. Edit the HTML file.
2. Run `node scripts/check-links.mjs`. It must pass. The same check runs on GitHub on each push.
3. When the data use of a game changes, change its privacy page and the date at its top.

`README.md` tells the rules of the pages: relative links only, no outside scripts, fonts or trackers.

## Files

| File or folder | What it is |
|---|---|
| `index.html` | The home page: one card for each game |
| `<game>/` | The game page, `privacy/` and `terms/` |
| `app-ads.txt` | The AdMob seller line |
| `assets/` | Fonts, icons and screenshots |
| `scripts/` | `check-links.mjs` and `publish-redirects.sh` |
| `PHASE2.md` | An old plan from 21 Nov 2026. Its paths are old. Keep it as history. |

## History

Moved on 10 Dec 2026 from the old otium folder to the broudy group, with its full history.

# lockifylabs.com

The Lockify Labs studio site, served by GitHub Pages at https://lockifylabs.com (custom domain in `CNAME`, no Jekyll: `.nojekyll`). Plain HTML, CSS and JS, no build step.

| Path | What |
|---|---|
| `/` | Studio home: all four apps (CastNMirror and Alarmission "Coming soon"), studio, news, contact |
| `/neon-mania/` | Neon Mania page with a playable mini board |
| `/neon-mania/privacy/` | Neon Mania privacy policy (the URL in the app and Play Console) |
| `/neon-mania/updates/` | News page, rendered from `dev-updates.json` |
| `/neon-mania/dev-updates.json` | The feed the game's Lockify Labs screen reads (`AppLinks.DEV_UPDATES_URL`) |
| `/castnmirror/` | CastNMirror: the code page and the app's page |
| `/castnmirror/updates/` | News page, rendered from `castnmirror/dev-updates.json` |
| `/castnmirror/dev-updates.json` | The feed CastNMirror reads: news and `minVersionCode` (debug twin: `dev-updates-debug.json`) |
| `/alarmission/` | Alarmission's page (coming soon), with a small maths-mission demo |
| `/alarmission/privacy/` | Alarmission's privacy policy (the URL for the app and Play Console) |
| `/alarmission/updates/` | News page, rendered from `alarmission/dev-updates.json` |
| `/alarmission/dev-updates.json` | The feed Alarmission will read, CastNMirror's format with `minVersionCode` (debug twin: `dev-updates-debug.json`) |
| `/press/` | Press kit: facts, blurbs, logos, icons |
| `/distribution-tool/privacy/` | The in-house Distribution Tool's policy (the URL for its Meta app); not linked from `/privacy/` |
| `/privacy/` | Links to every app's policy |
| `/app-ads.txt` | AdMob publisher line (must stay at the domain root) |

## News feed

Edit `neon-mania/dev-updates.json` and **raise `contentVersion`** with every change, or the game will not show the new post. Newest post first, at most 20. Fields: `id` (unique, never reused), `date`, `badge`, `icon` (star, gift, daily, crown, levels, tutorial, shop, music, games), `title` (≤ 256 chars), `body` (≤ 1024), optional `link` (https) and `i18n` (`{"pt-BR": {"title", "body"}}`). A new `contentVersion` lights the Settings dot and shows a one-time popup in the game.

## CastNMirror news and the minimum version

`castnmirror/dev-updates.json` is what the app reads (debug builds read `castnmirror/dev-updates-debug.json`, so try a change there first). The same fields as Neon Mania's, icons `star`, `feature`, `fix`, `improvement`, `announcement`, `security`, `gift`, plus:

- **A new post:** add it at the top and **raise `contentVersion`**. The app then shows a one-time popup on its home screen and a dot on Help.
- **Force an update:** set `minVersionCode` to the lowest versionCode that may still run (0 = none). Builds below it get an "Update required" prompt they can't dismiss, but only while Google Play offers them an update, so set it once that release is fully rolled out. No `contentVersion` change is needed; set it back to 0 to stop forcing.
- Every 10 or more versionCodes behind Play is forced anyway; anything less is an optional prompt, at most once a day.

## Shared code

- `assets/css/site.css`: studio styles, used by every page. `assets/css/neon-mania.css`: the Neon Mania world on top.
- `assets/js/site.js`: nav, scroll reveals, news rendering.
- `assets/js/board.js`: the mini puzzle engine (the game's channels, flood and Mixer rules) and the site's puzzles.

## Preview locally

```bash
node ../preview/serve.js
```

Then open http://localhost:4173. Paths are root-relative, so open the site through the server, not as files.

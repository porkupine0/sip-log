# Sip Log
An offline drink and water counter for a cruise, for up to 6 people on one phone. `rain/` is a separate app, Cabin Rain, with its own source, build and README.

## Never edit the built files
`index.html`, `Sip-Log.html`, `sw.js` and `manifest.webmanifest` in the root are output. Edit `source/src/` (`app.js` is sectioned with `// ---------- NAME ----------`), then rebuild:
```
cd source
mkdir -p dist/web test/shots && cp ../*.png dist/web/     # the build embeds the icons
SITE_URL="https://porkupine0.github.io/sip-log/" node build.js
NODE_PATH=$(npm root -g) node test/run.js                 # also: edge, migrate, portions, sandbox, two, update, web
cp dist/web/* .. && cp dist/Sip-Log.html ..
git push origin main main:gh-pages                        # the live site is gh-pages: push both
```
Don't commit `source/dist/` or `source/test/shots/`: this repo has no `.gitignore`.

## Rules that must hold
- The log is saved only on the phone, under keys that start with `siplog.`. Old logs and backup codes must keep loading; `test/migrate.js` checks it.
- People sit in stable slots, so old entries keep their owner. Removing someone hides them and keeps their history.
- A cruise day runs from the cutoff hour to the cutoff hour the next morning, not midnight to midnight.
- Merging a backup from another phone matches people by name and never replaces entries.
- It works with no signal: no network calls, no fonts or scripts from other sites, no API key.
- `source/catalog.txt` comes from Sip & Sail. The build uses the saved copy, unless Sip & Sail's `source` folder sits next to this one as `sip-and-sail`; then it rewrites it.
- Cabin Rain is cached and built on its own. Changing one app never needs the other rebuilt.

# Fightborne 0.9.2.1 — mobile web preview

Upload index.html, sw.js, web-app.js, manifest.webmanifest and both PNG icons to the root of a public GitHub repository. In Settings > Pages choose Deploy from a branch, main, / (root). The .nojekyll file is optional but included. Open the published HTTPS URL. On iPhone use Safari > Share > Add to Home Screen; Android Chrome offers Install when eligible. Visit online first to cache the app. Offline support is for gameplay only, not cloud sync.

Export your existing career as JSON and import it at the new URL. Browser storage is origin-specific and not a backup. Never publish your career JSON. Export periodically. Safari and installed web apps may have separate storage; import in the app you intend to use.

For future builds use a development branch and only copy tested files to main. Change the CACHE version in sw.js on every release. The waiting worker activates only when the player accepts the update or old tabs close. No cloud backend or authentication is configured.

Local testing: run `python -m http.server 8000` in this directory, then open http://localhost:8000. Do not use file:// for PWA testing.

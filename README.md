# Project 52 – iPhone training tracker

A small, dependency-free, open-source-style Progressive Web App (PWA) built with plain HTML, CSS and JavaScript.

## What it does
- Logs each set independently; any rep count is allowed.
- Tracks monthly quotas for five compounds and five ancillary movements.
- Plans compound progression from the supplied January baselines.
- Deadlift quota falls by 10 reps per month (200 in January to 90 in December); planned load rises by 5 kg per month.
- Tracks cardio against a six-hour weekly minimum.
- Stores entries in browser local storage and supports JSON export/import.

## Important setup note
For a reliable iPhone home-screen app with offline caching, serve these files from an HTTPS website. A simple free option is GitHub Pages:
1. Create a GitHub account and a new public repository.
2. Upload `index.html`, `manifest.json`, and `service-worker.js` to the repository root.
3. In repository Settings → Pages, enable deployment from the `main` branch and `/ (root)`.
4. Open the published HTTPS address in Safari on your iPhone.
5. Tap Share → Add to Home Screen.

You can also open `index.html` directly to test it, but service-worker/offline installation requires HTTPS.

## Data and privacy
Training data stays in local browser storage on that device. It is not synced to a server. Use **History & backup → Export backup** regularly. Restore the JSON backup on the same app on another device if needed.

## Training logic
- Compound planned loads: bench 80 kg, Pendlay row 70 kg, OHP 40 kg, squat 50 kg, deadlift 100 kg.
- Monthly progression plan: +2.5 kg for bench, row, OHP and squat; +5 kg deadlift.
- Ancillary targets: biceps 800, triceps 800, calves 400, lat pulldown 400, KB swings 400 at 24 kg.
- Compound monthly reps: bench/row/OHP/squat 400 each; deadlift 200 minus 10 each month.
- Cardio: at least 6 hours per week.

Planned progression is a projection, not medical or training advice and not an instruction to force increases. Hold or modify loads when technique, pain or recovery warrants it. OHP should be especially conservative given the user's shoulder history.

# MIA - Market Intelligence AI

Static dashboard hosted on GitHub Pages. NSE + BSE, Upstox, live analysis + paper trading.

- `index.html` is the whole frontend (no build step).
- Paper trades and the signal log are stored in your browser (localStorage).
- Sample signals are DEMO data. Live signals need a backend that exposes `GET /api/signals`, `GET /login` (Upstox OAuth) and runs the token exchange server-side.
- Never put the Upstox API secret in this repo. GitHub Pages is public and static.

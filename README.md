# Pomodoro Focus Timer

A clean, single-page Pomodoro timer. No build step, no backend, no account.
Open `index.html`, hit Start.

## Run locally

Just open `index.html` in a browser, or serve the directory:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Keyboard shortcuts

- `Space` — Start / Pause
- `R` — Reset
- `S` — Skip to next phase
- `M` — Mute / Unmute

## Features

- Focus / short break / long break cycle (configurable)
- Audible chime + title flash on completion (works with tab in background)
- "Sessions today" counter (rolls over at local midnight)
- Settings and progress persist in `localStorage`
- Drift-resistant: uses `Date.now()` so backgrounded tabs stay accurate
- Accessible: ARIA live announcements, focus rings, respects `prefers-reduced-motion`

## Test mode

Append `?fast=1` to the URL to use seconds instead of minutes (smoke test the cycle).

## Deploy

Static. Drop on any host. `vercel.json` configures clean URLs and security headers
(CSP, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) for Vercel.

```bash
vercel --prod
```

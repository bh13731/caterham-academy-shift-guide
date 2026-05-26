# Caterham Academy 2026 — Shift Point Guide

A single-page static site explaining optimal upshift points per gear for the Caterham Seven Academy car (HORSE HR13 1.3 turbo, 130 BHP @ 5700 rpm, 6500 rpm limiter) and why flat-shifting is a bad idea in this specific car.

## View locally

```sh
python3 -m http.server -d . 8080
# then open http://localhost:8080
```

## Files

- `index.html` — the page
- `style.css` — Caterham-yellow-on-dark theme, mobile-friendly table

## Deploy

Drop the folder on any static host (GitHub Pages, Netlify, Cloudflare Pages, S3). No build step.

## Source data

Numbers come from the official 2026 HORSE Academy Technical Guide (v1.0): gear ratios, final drive, power/torque peaks, rev limiter. Speeds are theoretical on ~1.63 m rolling circumference (typical Avon ZZS 13").

## Disclaimer

Not an official Caterham publication. Defer to current Academy regulations and Caterham Motorsport for anything that matters on the day.

# Bangkok Neighborhood Map

An interactive map to compare Bangkok districts when choosing where to live or stay. The interface is in French.

## Features

- 11 districts drawn as polygons, each with a rating, price range, pros and cons, activities and a "best for" summary
- Filters by tag (nightlife, expat-friendly, culture, budget-friendly, foodie, hipster, family) and by budget
- Side-by-side comparison of up to 3 districts
- Toggleable layers: BTS and MRT lines and stations, the river, points of interest (coworking, hospitals, supermarkets, street food, gyms, nightlife)
- Fuzzy search on district names, plus address geocoding through Nominatim
- Dark and light themes
- Feedback form posted to a Vercel serverless function that forwards to Telegram, with rate limiting

## Stack

- Vite 7 and TypeScript 5.9 in strict mode
- Leaflet 1.9 for the map
- Vanilla DOM and CSS, no UI framework
- Deployed on Vercel with strict security headers (CSP, `X-Frame-Options`, `Permissions-Policy`); all dynamic content goes through an HTML escaping helper

## Run locally

```bash
pnpm install
pnpm dev
```

`pnpm build` type-checks and builds, `pnpm preview` serves the build.

The feedback function needs two server-side variables, listed in `.env.example`: `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. The map works without them.

## Project layout

```
src/
├── main.ts     map setup, loads UI modules and layers
├── data/       districts, POIs, transit lines and stations, river
├── layers/     Leaflet layers
├── ui/         panel, controls, search, compare, feedback, theme, category bar
├── utils/      geo helpers (haversine, point-in-polygon), fuzzy match, sanitize
└── styles/
api/feedback.ts Vercel function: feedback to Telegram
```

All data is static. To add a district, edit `src/data/districts.ts`.

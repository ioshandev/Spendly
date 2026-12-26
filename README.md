# Spendly — Blue Mobile Banking Redesign

A complete mobile-first personal finance app inspired by the supplied three-screen banking reference. The visual system uses a blue palette, locally bundled illustrated avatar characters, consistent outline SVG icons, compact mobile typography, account cards, spending analytics and a bottom tab bar.

## Run locally

Open `index.html` in a browser. For PWA/service-worker support, serve this folder over HTTP (for example `python -m http.server 8000`) and open `http://localhost:8000`.

## Features

- Home dashboard with account cards, monthly budget progress, contact avatars, spending donut, quick actions and recent activity.
- Cards and local account management.
- Analytics with weekly spending bars, category breakdown and monthly summary.
- Local transfer flow with preset amounts, selectable contacts and balance checks. This does **not** send real bank payments.
- Searchable and filterable transaction history.
- Monthly/category budgets, savings goals and recurring bills.
- Profile, dark mode, currency selection, JSON export/import and reset.
- Local illustrated avatar assets and offline PWA caching.

## Existing Spendly data

The app reads the original `spendly_v2_data` and `spendly_v2_settings` localStorage keys. Transactions are retained and displayed in the new interface; other settings and extra app modules are stored separately under `spendly_blue_extra`.

## Notes

This is a client-side demo. Data is stored in the browser on this device. A local transfer is recorded as a transaction and changes the selected account balance; it is not a banking/payment integration.

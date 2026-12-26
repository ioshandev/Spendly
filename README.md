# Spendly 2.0

A complete, responsive personal finance dashboard rebuilt in vanilla HTML, CSS and JavaScript.

## Run locally
Open `index.html` in a modern browser. For PWA installation and offline caching, serve the folder over HTTPS or localhost (for example, `python -m http.server 8000`).

## Features
- Premium responsive dashboard inspired by the supplied lavender/purple banking reference
- Income and expense transactions, categories, search and delete
- Weekly cash-flow chart and spending analytics
- Payment cards / account records
- Local transfer recording (does **not** send real bank payments)
- Overall and category budgets
- Savings goals with contributions
- Recurring bills with mark-paid / undo and transaction logging
- Profile, currency, light/dark theme
- JSON backup export and import
- PWA manifest and offline service worker
- One-time migration of previous Spendly `spendly_v2_data` and `spendly_v2_settings` localStorage data

## Data & privacy
Data is stored in the browser's localStorage on the current device and browser profile. Export a JSON backup before clearing browser data. No bank connection or real payment processing is included.

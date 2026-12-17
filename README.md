# Savings projection

Single-page savings planner: deposits, month-end interest, income-goal steps, and charts. No build step — open `index.html` locally or use the hosted copy.

**Live site (GitHub Pages):** [https://mamokin.github.io/savings-projection/](https://mamokin.github.io/savings-projection/)

## Run locally

1. Clone this repository.
2. Open `index.html` in a browser (double-click or “Open with Live Server” is optional).
3. Plan data autosaves in **IndexedDB** in that browser profile.

## Hosting

Static files only:

| File | Role |
|------|------|
| `index.html` | Entire app (HTML, CSS, JS) |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |

Pushes to `master` deploy via [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

To self-host elsewhere, upload `index.html` (and `.nojekyll` if the host uses Jekyll). Chart.js loads from jsDelivr CDN; an internet connection is required for charts unless you vendor those scripts.

## License

Use and fork as you like unless you add a separate license file.
# Savings projection

Single-page savings planner: deposits, month-end interest, income-goal steps, and charts. No build step — open `index.html` locally or use the hosted copy.

**Live site (GitHub Pages):** [https://mamokin.github.io/savings-projection/](https://mamokin.github.io/savings-projection/)

## Run locally

Open `index.html` in a browser. Plan data autosaves in IndexedDB on this device.

## Hosting

Static files only:

| File | Role |
|------|------|
| `index.html` | Entire app (HTML, CSS, JS) |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |

GitHub Pages serves the `master` branch root (`index.html`); push to `master` to update the live site.

To self-host elsewhere, upload `index.html` (and `.nojekyll` on Jekyll hosts). Charts load Chart.js from jsDelivr (needs network).

## License

Use and fork as you like unless you add a separate license file.
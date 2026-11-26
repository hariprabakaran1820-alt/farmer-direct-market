# Farmer Direct Market — Quantum Minds

A responsive front-end demonstration project showing how farmers and consumers can connect directly.

## Project files

- `index.html` — all website sections and forms
- `style.css` — responsive green agriculture design
- `script.js` — product search/filter/sort, price calculator, demo forms and navigation

## Modules included

1. Home / project introduction
2. Product marketplace with search, category filter and price sorting
3. Farmer registration (demo saves registration in browser localStorage)
4. Price comparison calculator (quantity × farmer price vs quantity × retail price)
5. About / benefits
6. How it works
7. Contact form (demo response only)

## Run locally

1. Download and extract the ZIP.
2. Open the `farmer-direct-market` folder.
3. Double-click `index.html` to open it in a browser.

Internet is needed for the remote Google Fonts and Unsplash sample photos. The website layout and functions work without them, but remote images/fonts may not load offline.

## Publish using GitHub Pages

1. Sign in at https://github.com/.
2. Click **New** (or the `+` menu → **New repository**).
3. Name the repository `farmer-direct-market`.
4. Choose **Public**, then click **Create repository**.
5. In the new repository, choose **Add file → Upload files**.
6. Upload `index.html`, `style.css`, and `script.js` from this folder. Upload the files themselves to the repository root, not an extra nested folder.
7. Enter a commit message such as `Add Farmer Direct Market website`, then click **Commit changes**.
8. Open **Settings → Pages**.
9. Under **Build and deployment**, set Source to **Deploy from a branch**.
10. Select branch **main** and folder **/(root)**, then click **Save**.
11. Wait a few minutes, refresh the Pages settings screen, and open the published URL. It normally looks like:
    `https://YOUR-GITHUB-USERNAME.github.io/farmer-direct-market/`

Official guide: https://docs.github.com/en/pages/quickstart

## Important demo limitations

This is a static front-end project. GitHub Pages can host it, but it does not provide a secure database or server-side processing. Farmer registration uses the current browser's localStorage only. The contact form does not send email, product enquiries are simulated, and no real checkout/payment or order management is connected. Do not enter real personal information into this demo. To launch a real marketplace, add a secure backend/database, authentication, validation, privacy policy, and payment/delivery integrations.

## Price calculator logic

- Farmer total = quantity × farmer direct price per unit
- Retail total = quantity × retail price per unit
- Potential savings = retail total − farmer total
- Savings percentage = (potential savings ÷ retail total) × 100

The values are user-entered examples, not verified market rates or guaranteed farmer profit/savings.

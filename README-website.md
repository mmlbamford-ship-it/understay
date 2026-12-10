# Understay website

Static site, no build step and no external requests (no fonts, scripts, cookies or analytics). Same structure as the LetsLog site.

Files: `index.html`, `support.html`, `privacy.html`, `terms.html`, `legal.html`, `site.css`, `media/` (films, posters, icon).

## Publish on GitHub Pages
1. Create a public repository named `understay` under the account `mmlbamford-ship-it`.
2. Upload every file in this folder, keeping the `media` folder.
3. Repository Settings → Pages → Deploy from branch → `main`, folder `/ (root)`.
4. Custom domain `understay.app` (the CNAME file is in the root). DNS at the registrar: the 4 GitHub A records for the bare domain plus a `www` CNAME to `mmlbamford-ship-it.github.io`. Tick "Enforce HTTPS" (.app domains only work over HTTPS). Forward understay.co.uk to https://understay.app.
5. The app should link to /privacy and /support.

## Before publishing
- Privacy policy and terms show "last updated 8 December 2026": change the date whenever the text changes.
- Have the terms, privacy policy and legal notice checked by a lawyer; they were drafted without legal review.
- The three feature cards tagged "EES Proof" describe features that are not finished in the app yet. Do not replace the "Coming soon" pill until they are, or remove those cards.
- Prices (£19.99 a year, £59.99 lifetime, one week free) are the planned ones: confirm them in App Store Connect.
- When the app is live, replace the "Coming soon · iPhone" pill with the App Store link.
- Shared trip links: `trip.html` shows a trip sent from the app. For the link to open the app directly, the files `.well-known/apple-app-site-association` and `.nojekyll` must be uploaded too (they are hidden files: upload the whole folder, not a selection). Check after publishing that https://understay.app/.well-known/apple-app-site-association opens.

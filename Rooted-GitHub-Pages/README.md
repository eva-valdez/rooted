# Rooted
Mental wellness that grows with you. A responsive, dependency-free web prototype using the refined Quiet Earth visual identity.

## Run locally
Open the folder in your IDE and run `python3 -m http.server 8000` in its terminal. Visit http://localhost:8000. No package installation or build step is necessary.

## Deploy to GitHub Pages
1. Create a new public GitHub repository named `rooted` (do not initialize it if uploading via Git).
2. Extract the ZIP. Upload the **contents** of the rooted folder to the root of the repository, not the folder itself. Ensure index.html is at the root. Commit to main.
3. In repository Settings > Pages, choose Deploy from a branch, main, / (root), Save.
4. When deployment succeeds, open the URL shown in Settings > Pages, typically `https://YOUR-USERNAME.github.io/rooted/`.

Alternatively from the extracted folder:
```sh
git init
git add .
git commit -m "Launch Rooted wellness prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/rooted.git
git push -u origin main
```
Then configure Pages as above. GitHub Pages uses HTTPS. All asset paths are relative and all app routes use URL fragments, so no rewrite rules are needed.

## Features
- Public homepage and local onboarding with name and optional goals.
- Rhythm: multiple emotions, energy, time, need, previous activity feedback; a deterministic activity ranking and duration budget.
- Compass: situation-specific reflections with adjustable time and journal saving.
- Blueprint: counts of reported emotions, helpfulness ratings, and activity history.
- Three five-lesson starter journeys, private browser journal, activity toolkit, quiet mode.
- Export and delete local data, disable adaptive accent colors, mobile navigation.
- Web app manifest and service worker for basic offline access after an initial successful online visit. Installation behavior varies by browser.

## Important boundaries
This is an educational, nonclinical prototype for adults. Content is not professionally reviewed. Do not advertise as treatment or crisis monitoring. No account, backend, encryption by the app, payments, or cross-device sync. All wellness data is kept in browser localStorage, which can be read by someone with access to that browser profile. Do not use sensitive real data on shared devices. GitHub may process ordinary hosting request information. Exported JSON is unencrypted. All features are free; Plus is a concept only. Rooted is a working name and has not been trademark-cleared. Before a public beta, review privacy, security, content, accessibility and legal requirements. A public GitHub Pages deployment is not a private beta; use fictional data for demonstrations.

## Files
- index.html — entry point
- styles.css — responsive design system
- app.js — UI, navigation, recommendation rules and local data
- icon.svg, manifest.webmanifest, sw.js — basic PWA assets
- docs/PRODUCT.md — initial product requirements and roadmap
- docs/TESTING.md — manual acceptance checklist

For updates to cached static assets, increment the cache version in sw.js. Never commit exported personal data or credentials.

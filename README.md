# Super Plumber Bros. — iOS Landscape PWA

Self-contained Progressive Web App (PWA) ready for GitHub Pages and iPhone (iOS 27+) landscape & offline play.

## Contents

- `index.html` — Complete game with iPhone landscape orientation handling, safe-area inset support (Dynamic Island / notch & Home Indicator), smooth touch controls (D-pad thumb sliding, tap-to-start/resume), and Service Worker registration.
- `manifest.webmanifest` — Web App Manifest (`display: standalone`, `orientation: landscape`, relative paths for GitHub Pages).
- `sw.js` — Offline-first Service Worker that precaches the game and all icons for 100% offline play after the first load.
- `icons/` — Pixel-art app logos (`icon-180.png` for `apple-touch-icon`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, and `favicon.svg`).

## Deploy to GitHub Pages

1. Push the contents of this `ios-pwa/` folder to a GitHub repository (either as the repo root or in `/docs` or `/ios-pwa`).
2. In your repository on GitHub, open **Settings → Pages**, select your branch and folder, and click **Save**.
3. Open the published `https://<username>.github.io/<repo>/` URL in **Safari** on your iPhone.

## Install on iPhone (Add to Home Screen & Offline Play)

1. Open the GitHub Pages URL in **Safari** on iPhone (once while online so the Service Worker caches all files).
2. Tap the **Share** button (`↑`) → **Add to Home Screen** → **Add**.
3. Launch **Plumber Bros** from your Home Screen with its custom pixel-art logo, rotate your iPhone to **landscape**, and play — even in Airplane Mode / offline.

## Automatic Updates

When a new deployment is pushed to GitHub Pages, the installed PWA checks for updates automatically whenever the app is resumed from the background, reconnects to the internet, or every 5 minutes while open (checking both `sw.js` and `index.html` headers with cache bypass). When a new version is detected, a **NEW UPDATE READY** banner appears at the top of the screen so you can tap **UPDATE** to reload into the latest build without losing a run mid-level.

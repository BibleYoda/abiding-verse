# Abiding Verse

An installable Progressive Web App (PWA) for Bible reading, speech, multilingual verses, and Abiding Radio.

## Deploy

The repository includes a GitHub Actions workflow that deploys the app to GitHub Pages when changes are pushed to `main`.

1. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
2. Push to `main` or run **Deploy PWA to GitHub Pages** from the **Actions** tab.
3. Open the published HTTPS URL on your device.

The PWA requires HTTPS (GitHub Pages provides it) or `localhost`. Bible text comes from `api.midvash.com` and radio streams from Abiding Radio, so those features require an internet connection. The app shell is cached for offline launch; scripture content is not bundled or cached.

## Install

- **Android / desktop Chrome or Edge:** open the published site and select **Install app** (or the browser's install option).
- **iPhone / iPad:** open the site in Safari, tap **Share**, then **Add to Home Screen**.

The install option appears when the browser supports the install prompt. The service worker caches the app shell but does not cache API responses or radio audio.

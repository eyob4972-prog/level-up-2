# LEVEL UP 2.0

A mobile-first personal growth workspace that runs as a website and can be installed on Android as a Progressive Web App (PWA).

## Included in this first version
- Overview dashboard and daily progress
- Study planner with subjects, dates, completion, editing and filters
- Skills tracker with progress controls
- Daily habit checklist
- Goals with progress tracking
- Offline starter learning assistant (built-in guidance, not live AI)
- Local profile, JSON export/import and reset
- PWA manifest and service worker for installation/offline caching

## Project structure

```text
level-up-2/
├── index.html
├── styles.css
├── app.js
├── manifest.webmanifest
├── sw.js
├── assets/
│   ├── icon.svg
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## Run locally
Open `index.html` in a browser for a quick preview. PWA install and service-worker offline features require a secure HTTPS website (or localhost).

## Publish using GitHub Pages from an Android phone
1. Sign in to GitHub in Chrome.
2. Create a new public repository named `level-up-2`.
3. Upload the project files and the `assets` folder (keep the same folder structure).
4. Open the repository's **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your website address will look like `https://YOUR-USERNAME.github.io/level-up-2/`.
7. Open that address in Chrome on Android. Use Chrome's menu and choose **Install app** or **Add to Home screen**.

## Android app note
This package is a PWA: it installs to the Android home screen and opens in an app-like window, using the same project as the website. It is not a signed APK. A native APK/AAB can be produced later by wrapping this web project with Capacitor and building it with Android tooling.

## Data and privacy
- Data is saved in this browser's local storage on this device.
- No account system, server database, cloud synchronization or live AI API is connected in this starter.
- Export a JSON backup before clearing browser data or changing devices.
- Do not store passwords or sensitive personal information in this prototype.

## Next development milestones
1. Add secure cloud accounts and database.
2. Connect a real AI assistant through a protected backend (never expose API keys in browser code).
3. Add cross-device synchronization and analytics.
4. Create a signed Android app package with Capacitor.

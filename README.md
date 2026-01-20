# Kid Typing Practice

Single-page typing practice for kids (React via CDN) with local storage, PWA support, and analytics.

## Features
- Two-panel typing practice (read + type)
- Accuracy options: accents, case, whitespace
- Start/stop timer with completion popup
- Results history (latest 100) with details
- Per-device ID for analytics
- PWA-ready (manifest + service worker)

## Run Locally
Open `index.html` directly in a browser.

For best results (favicon/PWA), serve from a static host:
- Upload all files to a static site
- Access via HTTPS

## Deployment Checklist
Make sure these files are deployed at the site root:
- `index.html`
- `manifest.json`
- `sw.js`
- `icon-192.svg`
- `icon-512.svg`
- `favicon.ico`

## Analytics (GA4)
GA4 is embedded in `index.html` with tracking ID `G-YPF9ZLPGS0`.
Custom events:
- `typing_start` (when clicking Start)
- `typing_stop` (when clicking Stop)
- `typing_complete` (auto complete)
- `results_view` (view results)

## Local Storage Keys
- `kidTypingFontScale`
- `kidTypingLineCount`
- `kidTypingAccuracyUseAccents`
- `kidTypingAccuracyUseCase`
- `kidTypingAccuracyUseWhitespace`
- `kidTypingResults`
- `kidTypingSession`
- `kidTypingKidName`
- `kidTypingDeviceId`

## Notes
- The app is plain HTML + inline React (Babel in browser).
- For PWA, reload once after deploy so the service worker caches assets.

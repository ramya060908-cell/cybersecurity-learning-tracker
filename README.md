# Cybersecurity Learning Tracker

## What's included
- `index.html`: complete tracker and curriculum
- `manifest.webmanifest`: installable web-app metadata
- `sw.js`: offline cache
- `icon-192.png`, `icon-512.png`: app icons

## Install on Android
For a proper installable home-screen app, serve this folder from an HTTPS website (for example, GitHub Pages). Android Chrome does not reliably install a PWA directly from a `file://` URL.

1. Upload the contents of this folder to a GitHub repository.
2. In the repository, open Settings → Pages.
3. Set deployment to deploy from the `main` branch and `/ (root)`, then save.
4. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Chrome on Android.
5. Open Chrome's menu (⋮) → Install app or Add to Home screen.
6. Launch it from the new home-screen icon. Open it once while online so the offline cache is installed.

## Progress and backup
Progress is saved in browser local storage on that device/browser. Use Export backup regularly. Import a previous JSON backup to restore progress. Clearing browser storage can erase progress.

## Local preview on Windows
Open PowerShell in this folder and run:
`py -m http.server 8000`
Then visit `http://localhost:8000` in your browser. This is for preview; Android installation requires HTTPS hosting.

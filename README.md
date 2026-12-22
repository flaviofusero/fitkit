# FitKit

A free, cat-themed workout log that runs in your phone's browser. It is inspired by the Android app FitNotes. There is no account, no ads, no workout limit, and no server: your data stays on your device.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | Lets the page be added to the Home Screen as an app |
| `sw.js` | Service worker, so the app works offline |
| `icon.png` | Home Screen icon |

## Install on iPhone

1. Open the address in **Safari**: https://flaviofusero.github.io/fitkit/
2. Tap **Share → Add to Home Screen**.

## Your data and backups

- Everything is stored in the browser on your phone, not in the repository.
- iOS can clear browser storage (for example when space is very low). The in-app daily snapshots live in the same storage, so they do not protect against that.
- **Save a full backup regularly** (Settings → Data → Save full backup) and keep the file in Files or iCloud. Restore it with **Restore backup**.

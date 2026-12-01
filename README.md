# Odisha Heritage Judgement — Spatial UI

## Files
- `index.html`: Complete responsive app, CSS, and JavaScript
- `manifest.json`: PWA install metadata
- `sw.js`: Offline cache service worker

## Deploy to GitHub Pages
1. Create/open your repository.
2. Upload these three files to the repository root.
3. Commit changes.
4. Enable GitHub Pages from Settings → Pages → Deploy from branch → main → /(root).
5. Open the published HTTPS website in Chrome on Android and choose menu → Add to Home screen / Install.

## Notes
- Scores and history are stored locally in the browser using localStorage.
- This is a standalone two-team score tracker. It does not assume or implement a particular official Judgement scoring rule.
- For offline PWA caching, the service worker requires HTTPS (GitHub Pages provides HTTPS).
- Browser testing in a real Android device is still recommended before sharing.

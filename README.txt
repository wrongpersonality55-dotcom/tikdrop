# Afterglow — TikTok Media Utility (PWA)

A single-page HTML application packaged as an installable Progressive Web App.

## Run locally
Service workers and install prompts require a secure context: HTTPS or localhost.
Do not open `index.html` directly with `file://` if you want PWA installation.

With Python installed, open a terminal in this extracted folder and run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000 in Chrome or Edge.

## Install
- **Android (Chrome):** open the hosted app, then browser menu → Install app / Add to Home screen.
- **iPhone/iPad (Safari):** open the hosted app → Share → Add to Home Screen.
- **Windows/macOS/Linux (Chrome or Edge):** open the hosted app and choose the install icon in the address bar, or browser menu → Install Afterglow.

For installation on other devices, host the extracted folder on an HTTPS static host (for example, your own web hosting). The app must remain available at the hosted URL.

## Included
- `index.html` — complete app UI, CSS and JavaScript
- `manifest.webmanifest` — PWA metadata
- `service-worker.js` — caches the app shell for offline reopening
- `icons/` — 192px, 512px PNG icons and editable SVG source

## API configuration
Open `index.html` and edit the `API_CONFIG` object near the beginning of the script. The default parser endpoint is `https://www.tikwm.com/api/`. Third-party API availability, CORS rules, and response formats may change. If the browser blocks a parser request, a small server-side proxy may be required; do not place private API keys in client-side code.

## Notes
- The offline cache stores the app shell only. Fetching TikTok data and downloading media require an internet connection.
- Browser download prompts and cross-origin media restrictions vary by platform.
- Use only content you own or have permission to save, and respect creator rights and platform terms.

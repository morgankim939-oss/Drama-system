# AISDS iPad Safe Web App Runtime V1.0

## Important
This PWA must be served over HTTPS (or localhost for testing). Opening `index.html` directly with `file://` does not enable the Service Worker.

## Recommended deployment
- Cloudflare Pages
- GitHub Pages
- Netlify
- An internal HTTPS web server

Upload the contents of this folder without changing the relative paths.

## iPad installation
1. Open the deployed HTTPS address in Safari.
2. Tap Share.
3. Tap Add to Home Screen.
4. Enable Open as Web App when shown.
5. Launch AISDS from the Home Screen icon.

## Local network test
From this folder on a computer:
`python -m http.server 8080`

Open the computer's LAN address from iPad Safari. Service Worker features may require HTTPS depending on the browser context; use this mainly for layout and connectivity testing.

## Data safety
- The included application still supports JSON export/import.
- IndexedDB and storage diagnostics are available under “iPad Runtime”.
- Keep periodic JSON backups outside Safari storage.

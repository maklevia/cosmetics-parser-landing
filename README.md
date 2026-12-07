# Cosmetics Parser — landing page

A self-contained static landing page for the Cosmetics Parser live demo. No build step, no dependencies, no framework.

It stays online on GitHub Pages independently of the app server. The page checks the API `/health` endpoint and shows whether the demo is reachable. The demo button is a normal link, disabled while the demo is offline.

## Files

```
index.html
styles.css
app.js
assets/
  cinzel-600.woff2
  CINZEL-LICENSE.txt
  logo.webp
  product-details.webp
.nojekyll
```

The Cinzel font is licensed under the SIL Open Font License 1.1; the license is included in `assets/`.

## Local preview

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

On localhost, `app.js` automatically points at:

- app: `http://localhost:5173/`
- health: `http://localhost:3001/health`

The health endpoint is public and allows any origin, so no extra CORS configuration is needed.

## Configure

Edit the `CONFIG` block at the top of `app.js`:

```js
const CONFIG = {
  appUrl: "https://cosmetics-price-tracker.pavlop.dev/",
  healthUrl: "https://cosmetics-price-tracker.pavlop.dev/api/health",
  timeoutMs: 3000,
};
```

### Health endpoint

Inside the API, `/health` is mounted before the credentialed CORS middleware and allows any origin. It exposes no data, just the status, and the rest of the API stays restricted to `FE_ORIGIN`.

The health endpoint returns:

- `200 {"status":"ok"}` when the API and Postgres respond
- `503 {"status":"unavailable"}` when the database is unreachable
- `Cache-Control: no-store`, no authentication

The health URL must be publicly reachable over **HTTPS**. GitHub Pages is HTTPS-only, so a plain `http://<server-ip>:3001/health` URL will be blocked by the browser as mixed content. On the current deployment the API is mounted under `/api`, so the public URL is `https://cosmetics-price-tracker.pavlop.dev/api/health`.

Do not point the check at `/health` on the app domain: that path is handled by the SPA fallback, returns `index.html` with a 200 status and has no CORS headers, so the browser blocks the cross-origin response and the card reports the demo as offline.

## Deployment

This repository is the standalone landing site, served by GitHub Pages from the `main` branch root:

1. Repository Settings → Pages → Deploy from a branch → `main` / `(root)`.
2. The URL is `https://maklevia.github.io/cosmetics-parser-landing/`.
3. Update `CONFIG` in `app.js` with the real app and health URLs.

## Testing the offline state

Stop the API (or point `healthUrl` at a closed port) and reload. After the 3-second timeout the status turns amber, the explanation appears above the button, and the demo link becomes disabled. The check runs again when the tab becomes visible, or when **Check again** is clicked.

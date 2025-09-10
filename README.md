# Gold Exchange — Static Site

This folder contains the exact **working template** you provided (`index.html`) prepared for **GitHub Pages**.

> Built from your uploaded file: `gold_exchange_live_single_stamp_plainjs.html`

## Quick Deploy (GitHub Pages)

1. Create a **new GitHub repository** (public or private).
2. Add these files to the repo **root** (not a subfolder):
   - `index.html`
   - `.nojekyll`
   - `README.md`
3. Commit and push.
4. In your repo, go to **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / **folder**: `/ (root)` → **Save**.
5. Wait 1–2 minutes. Your site will be live at:
   - `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`

> Tip: If you name the repo `<YOUR_USERNAME>.github.io`, the site will publish at the root: `https://<YOUR_USERNAME>.github.io/`.

## How to Verify Live Pricing

- Under the three pricing cards, you’ll see: `Source: ... | Updated HH:MM:SS`.
- **Expected**: `Source` becomes `Yahoo (1m)` (or `Yahoo (5m)` / `Stooq (m)`) within ~60s.
- If you see **baseline**, that means a live quote wasn’t fetched yet (often due to ad/tracker blockers). See Troubleshooting.

### Update Frequency
Open `index.html` and find:
```js
const UPDATE_MS = 60 * 1000; // 1 minute
```
- For hourly: `60 * 60 * 1000`

## Troubleshooting

**Blank page locally (but OK on GitHub Pages):**
- Don’t use `file://` to open the file. Serve it via HTTP.
  - macOS/Windows: `python3 -m http.server 8000` → `http://localhost:8000/`
- Browser extensions (privacy/ad blockers) can block third‑party scripts/APIs. Try an incognito window or temporarily disable blockers.

**Still seeing “baseline” after publish:**
- Ensure the page is loaded over **HTTPS**.
- Whitelist these domains in any blocker:
  - `query1.finance.yahoo.com` (Yahoo Finance charts API)
  - `stooq.com` (fallback quote source)
- Hard refresh: `Ctrl+F5` (Windows) / `⌘⇧R` (macOS).

**Performance build (optional):**
- Your file uses React dev builds for convenience. If you want smaller downloads, swap to production builds:
  ```html
  <!-- React -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <!-- ReactDOM -->
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  ```
- Keep the rest of the file unchanged.

## Notes

- No bundlers or build steps needed—**static HTML only**.
- `.nojekyll` prevents GitHub Pages from applying Jekyll rules that can interfere with static assets.
- If you later want a custom domain, add a `CNAME` file with your domain (`example.com`) and point DNS to GitHub Pages.

---

If you want this packaged as a release ZIP on GitHub or want a **multi‑CDN bootstrap** version (for even more resilience against blocked CDNs), say the word and I’ll include it.
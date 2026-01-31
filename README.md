# Prime Health install_site

Static splash and install page for the Prime Health Chrome extension.

## Deploy as a static site

The site is **standalone and deployable** without Node.js:

- **Bootstrap** and **Bootstrap Icons** are copied into `assets/` (CSS, JS, fonts).
- **index.html** references `assets/css/` and `assets/js/` only — no `node_modules` needed at runtime.
- Deploy the **entire `install_site` folder** (or its contents) to:
  - **GitHub Pages** — push to a branch, set Pages source to that branch (or use Actions). The `.nojekyll` file is included so Jekyll does not process the site.
  - **Any static host or CDN** — Netlify, Vercel, Cloudflare Pages, S3, etc. Use the folder as the site root.

Do **not** deploy `node_modules/` — it is only used for local development and for copying assets.

## Local development

To work on the site locally (optional):

```bash
npm install
npm run copy-assets   # copy Bootstrap + Icons into assets/ (required before first run)
```

Then serve the folder (so relative paths work):

```bash
npx serve .
# or
python3 -m http.server 8080
```

Open the URL shown (e.g. `http://localhost:3000`) in your browser.

## Updating bundled assets

If you upgrade Bootstrap or Bootstrap Icons via npm, re-copy into `assets/`:

```bash
npm run copy-assets
```

## Edit

- **index.html** — Two-column layout, Prime Health branding, download card.
- Replace `YOUR_EXTENSION_ID` in the install button script with your Chrome Web Store extension ID when you publish.

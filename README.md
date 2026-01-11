# Dreams Compassion Website (Static)

A modern, nonprofit-focused static site for **Dreams Compassion**.

## Run locally

From the project root:

```bash
cd public
python3 -m http.server 8080
```

Open `http://localhost:8080`

## Customize

### Email address
Update `info@dreamscompassion.org` to your real email in:
- `public/*.html` (search/replace)

### Donate buttons
Set your real donation links in:
- `public/donate.html`

(Replace the placeholder `href="#"` buttons with your PayPal / Donorbox / Stripe links.)

### Logo kit
All logo assets are in `public/assets/`:

- `logo-mark.png` – icon-only (recommended for the navbar + favicon source)
- `logo-mark-mono.png` – one-color version (good for print)
- `logo-full-transparent.png` – full logo with transparent background
- `favicon.ico`, `favicon-32x32.png`, `apple-touch-icon.png`, etc.
- `social-card.png` – OpenGraph share image

## Deploy

### Cloudflare Pages
- **Build command:** *(leave empty)*
- **Output directory:** `public`

### Cloudflare Worker (optional)
If you want to deploy as a Worker serving static assets:

```bash
npm i -g wrangler
wrangler deploy
```

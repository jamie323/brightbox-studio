# Brightbox Studio — Website

Static site for the studio. No build step, no framework. Just HTML + CSS + a logo.

## Files

```
site/
├── index.html       — landing page + apps grid
├── privacy.html     — consolidated privacy policy (covers all Brightbox apps)
├── support.html     — consolidated support page
├── styles.css       — single stylesheet
├── assets/
│   ├── logo.png     — brightbox cube logo (1024×1024, generated via gpt-image-1)
│   └── apps/        — app icons
└── README.md        — this file
```

## Deploy

### Option 1 — GitHub Pages (free, recommended for now)

```bash
cd /tmp/brightbox/site
git init
git add .
git commit -m "Initial site"
git remote add origin git@github.com:jamie323/brightbox-studio.git
git push -u origin main
# Then on GitHub: Settings → Pages → Source: main → / (root) → Save
```

After ~1 min: live at `https://jamie323.github.io/brightbox-studio/`

### Option 2 — Custom domain (when ready)

Buy `brightboxstudio.com` (Namecheap / Google Domains / Cloudflare). Add a `CNAME` file:

```bash
echo "brightboxstudio.com" > CNAME
git add CNAME && git commit -m "Custom domain" && git push
```

In your DNS:
- `A` records pointing apex (@) to GitHub's IPs:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
- `CNAME` for `www` → `jamie323.github.io`

GitHub Pages auto-issues an HTTPS cert via Let's Encrypt within an hour.

### Option 3 — Vercel / Netlify (also free, faster setup)

```bash
# Push to GitHub first, then:
# Vercel: import the repo → it auto-detects static → deploys at brightbox.vercel.app
# Netlify: drag-and-drop the site/ folder → instant URL
```

## URLs to use in App Store Connect

Once deployed, add these URLs to every app:

| App Store field | URL |
|---|---|
| Privacy Policy URL | `https://brightboxstudio.com/privacy.html` |
| Support URL | `https://brightboxstudio.com/support.html` |
| Marketing URL | `https://brightboxstudio.com/` |

If using GitHub Pages without a custom domain:
- Privacy: `https://jamie323.github.io/brightbox-studio/privacy.html`
- Support: `https://jamie323.github.io/brightbox-studio/support.html`

## Updating

Adding a new app to the showcase:
1. Drop the icon into `assets/apps/<name>.png`
2. Open `index.html`, copy an existing `<a class="app-card">` block, edit
3. Open `privacy.html`, add the app to the bullet list under "It applies to all Brightbox apps"
4. Open `support.html`, add an app-specific FAQ section
5. Commit + push

Privacy policy revisions:
- Update the `Last updated:` date at the top
- Add a note in the email signature if it's a material change

## Tech notes

- **No JS framework** — `<script>` tag is intentionally absent. Faster load, easier maintenance.
- **No analytics** — keep it simple. If we want metrics later, drop in [Plausible](https://plausible.io) or [Fathom](https://usefathom.com) — both privacy-friendly and don't change the privacy policy.
- **No tracking pixels** — for the same reason.
- **Mobile-first** — tested on iPhone widths from 320px up. Desktop is the upgrade path.
- **Dark mode only** — fits the indie game studio vibe. Light mode is a future polish.

# michal-giza-site

Personal landing page aggregating ~14 active projects. Pure static
HTML + CSS, no build step, deployed on Cloudflare Pages.

## Quick edit guide

Everything is in `public/`:

- `public/index.html` — content. Project cards, articles, services.
- `public/style.css` — design tokens at the top (`:root`). Tweak the
  orange accent or font in one place.
- `public/_headers` — security + cache headers (Cloudflare reads this).
- `public/robots.txt` + `public/sitemap.xml` — SEO.

To preview locally:

```bash
cd public && python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy to Cloudflare Pages

This repo is wired the same way `bike-news-room` is — push to GitHub,
connect Cloudflare Pages via the dashboard. No `wrangler.toml`
required for static sites.

### First-time Cloudflare setup

1. Cloudflare dashboard → **Workers & Pages** → **Create** →
   **Pages** → **Connect to Git**.
2. Select `michal-giza/michal-giza-site` (push it to GitHub first).
3. Build settings:

| Setting | Value |
|---|---|
| Production branch | `main` |
| Framework preset | None |
| Build command | (empty) |
| Build output directory | `public` |
| Root directory | (empty) |

4. Save & deploy. First build is ~10 seconds.

### Custom domain

In **Pages → your project → Custom domains**, add `michal-giza.com`
(or whatever you bought). Cloudflare auto-issues the cert. Update DNS
records if the domain isn't already on Cloudflare.

## Adding a new project card

Open `public/index.html`, find the relevant section
(`#live` or `#in-progress`), copy an existing card block, paste,
edit the title/summary/badges. That's it. Push, Cloudflare rebuilds.

## License

Code: MIT. Content: CC-BY-SA 4.0.

# Veratek Design website

Website for [veratekdesign.com](https://veratekdesign.com): plain HTML and CSS with no build step, served by Cloudflare as static assets.

```
public/              The website (served as-is)
  index.html           Home
  about-us.html        About Us
  contact-us.html      Contact Us
  css/style.css        Shared styles
  images/              Logo, favicon and photos
  _redirects           Old addresses (/home.html, *.html) → clean URLs, 301
  robots.txt           Search engine rules
  sitemap.xml          Page list for search engines
wrangler.jsonc       Cloudflare Worker configuration
```

Pages are linked without `.html` (`/about-us`), and `https://veratekdesign.com` is the main address (see the canonical link in each page).

## Local preview

Needs [Node.js](https://nodejs.org):

```bash
npx wrangler dev
```

Then open http://localhost:8787.

## Deployment

The site runs as a Cloudflare Worker with static assets only (no Worker code). In the Cloudflare dashboard go to **Workers & Pages → Create → Import a repository**, pick this repo, and keep the default deploy command (`npx wrangler deploy`). Every push to `main` then deploys automatically. Add the custom domain under the Worker's **Settings → Domains & Routes**.

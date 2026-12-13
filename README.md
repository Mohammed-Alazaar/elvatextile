# ÉLVA TEXTILE — coming soon page

Static site (plain HTML/CSS). Vercel deploys it with zero config: no build command, output directory = root.

## Swap the hero photo
Replace `assets/hero.jpg` with your own landscape photo (about 2400px wide, JPG under ~400 KB).
Keep the same file name. Optionally regenerate `assets/og-image.jpg` (1200×630) for social previews.

## Email
The "Notify me" button and footer use `mohammedalazaar@elvatextile.com`. Create that mailbox (or change the address in `index.html`).

## Files
- `index.html` — page, SEO meta, Open Graph/Twitter, JSON-LD (Organization + WebSite)
- `styles.css` — brand styles (ivory / sand / taupe / charcoal; Cormorant Garamond + Montserrat)
- `robots.txt`, `sitemap.xml`, `site.webmanifest`, `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`
- `vercel.json` — caching + basic security headers

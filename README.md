# KUKI Pens Static Site

This Astro project packages the current marketing site for **kukipens.com**. It is structured for easy static deployment, with SEO-ready content, a sitemap, and localized assets in the `public/` folder.

## Project Setup

```bash
npm install
npm run dev          # start dev server at http://localhost:4321
npm run build        # produce static files in ./dist
npm run preview      # preview the production build
```

## Key Directory Overview

- `src/pages/`: Astro routes (home, blog, products, contact, custom solutions, etc.).  
  - `blog/` contains the listing, dynamic `[slug]`, and paginated indexes.
  - `products/` holds product group pages plus detailed subroutes that reuse shared assets from `public/images/products`.
- `src/layouts/Layout.astro`: Base layout that injects canonical URLs, OG metadata, and wraps each page with the shared header, footer, and modals.
- `src/components/`: Shared UI pieces like `Header`, floating WhatsApp, and inquiry modal.
- `src/data/blogPosts.js`: Centralized blog data; each entry supplies metadata, hero image, and ~1000-word HTML content.
- `public/`: Static assets served as-is (images, favicon, robots.txt). Images referenced inside blog content now come from `/images/products/...`.

## Static Site Readiness

1. **Canonical + Metadata** – The layout sets canonical links and Open Graph/Twitter meta tags using the configured site `https://kukipens.com`, keeping every page ready for search indexing.
2. **Sitemap + Robots** – `@astrojs/sitemap` auto-generates `sitemap.xml` at build time thanks to `site: "https://kukipens.com"` in `astro.config.mjs`, and `public/robots.txt` points crawlers to that sitemap.
3. **Local Assets** – All in-content imagery (blog and product stories) uses files under `public/images/` so the static build can serve them without external requests.

## Build & Deploy Notes

- Use `npm run build` to generate optimized static files in `dist/`.  
- Deploy the contents of `dist/` to your static host (Netlify, Vercel, etc.) and map the domain `kukipens.com`.  
- The sitemap (`/sitemap.xml`) and robots (`/robots.txt`) are included in the `dist/` output for search engines.

## Next Steps for Production

1. Review `/dist/robots.txt` and `/dist/sitemap.xml` after the build to ensure paths match your hosting setup.  
2. Keep `src/data/blogPosts.js` updated with new posts; the blog routes are fully static, so updating this file + rebuilding refreshes the entire blog section.  
3. After deployment, run a quick [Lighthouse](https://developers.google.com/web/tools/lighthouse) check to verify SEO, performance, and accessibility for the keb site.

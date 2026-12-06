# yashmathur.com

Personal portfolio: React 19 + TypeScript + Vite, prerendered to static HTML and hosted on GitHub Pages.

## Develop

```bash
npm install
npm run dev
```

## Build and deploy

```bash
npm run build    # type-check, client build, SSR build, then prerender every route
npm run deploy   # publishes dist/ to the gh-pages branch
```

`scripts/prerender.mjs` writes one static HTML file per route (plus redirects, `404.html`, `sitemap.xml`
and `robots.txt`) so each page is indexable and shareable. Per-route titles, descriptions, social images and
JSON-LD live in `src/seo/routes.ts`.

## Layout

- `src/pages/HomePage.tsx`: the home page. Work, experience and testimonial copy lives here.
- `src/data/projects.ts`: independent project data used by the home page and case-study pages.
- `src/pages/<project>/`: one themed, prerendered page per product.
- `src/components/Wow`, `Delight`, `SiteShell`: shared home-page pieces.
- `src/utils/config.ts`: domain, email and social links.

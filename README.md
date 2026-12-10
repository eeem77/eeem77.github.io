# eeem77.github.io — Portfolio 2027

Personal portfolio of Ernesto Escobar Márquez: Web Solutions Architect · AI Automation & Agents · SEO/GEO/AEO.
Concept: **Built for people. Legible to machines.**

## Layout

This repository holds **both** the Astro source and the built output, because GitHub Pages currently serves from the `main` branch root:

- `src/pages/index.astro` — page source (edit this)
- `public/` — `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml` (copied to root on build)
- `package.json`, `astro.config.mjs` — Astro project (`site: https://eeem77.github.io`)
- `index.html`, `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml` at repo root — **built output served by GitHub Pages** (do not hand-edit; regenerate)

## Rebuild & redeploy

```bash
npm install
npm run build        # outputs dist/
cp dist/index.html dist/llms.txt dist/llms-full.txt dist/robots.txt dist/sitemap.xml .
git add -A && git commit -m "deploy: portfolio update" && git push
```

GitHub Pages picks up the new root files automatically (`.nojekyll` must stay).

## Future option

Switch Pages source to **GitHub Actions** (Settings → Pages → Source: GitHub Actions) with the official Astro deploy workflow, then the built output at root can be removed and only source remains. Until that switch is made, keep committing the built output as above.

# Agent guide

## The one rule

**This repo contains exactly one app: the Astro site in `src/`. Whatever you change, that is what ships.**

`elijahlopez.ca` is built by `.github/workflows/deploy-pages.yml`, which runs `pnpm build` →
`astro build` → uploads `dist/`. The build reads only:

- `src/` — pages (`src/pages/*.astro`), layouts, components, styles
- `static/` — images, CSS, fonts (copied to `public/static/` by `scripts/sync-static.mjs`)
- `public/` — files served at the site root (`CNAME`, `.nojekyll`, `robots.txt`, `sitemap.xml`)
- `astro.config.mjs`, `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `scripts/`

## There is no Flask app anymore

The old Flask backend (`app.py`, `templates/`, `blueprints/`, `modules/`, `requirements.txt`,
`Dockerfile`, `Procfile`, `gunicorn.conf.py`, the ghcr.io image workflow) was **deleted**. It had not
served the public site since the Astro migration, and its server-side features now live on
`lenerva.com/api`.

Its final state is preserved as git tag **`flask-final`** (browsable at
`https://github.com/elibroftw/website/tree/flask-final`) purely as a reference for old code samples.
Nothing in the working tree depends on it.

**Consequence:** if you ever find yourself writing Jinja syntax (`{% extends %}`, `{{ }}`), a
`render_template()` call, or a new `templates/*.html`, something has gone wrong — this repo has no
templating layer. Every page is `src/pages/<route>.astro`, and the homepage is
`src/pages/index.astro`.

If a page must change, edit that `.astro` file. If someone asks for "the homepage HTML", it is
`src/pages/index.astro` and nothing else.

## Conventions in this repo

- Use `withBase()` from `$lib/paths` for every internal URL and every `/static/...` asset, because the
  site can be deployed under a sub-path (`BASE_PATH`). Skip it only for external URLs.
- `trailingSlash: 'always'`: internal links end with `/` (e.g. `/software/`).
- Navigation lives in `src/layouts/BaseLayout.astro` and is duplicated (mobile + desktop navs) — add a
  new page to **both**.
- Reuse the existing visual language from `static/css/base.css` (`light.css` / `dark.css` are the theme
  source of truth). The homepage showcase uses `.showcase-grid`, `.showcase-card`, `.card-kicker`,
  `.card-title`, `.card-desc` on top of `.featuresGrid` / `.polaroid` / `.feat-link`.
- Files in `public/static/` are generated from `static/` and git-ignored. Add assets to `static/`, never
  to `public/static/`.
- Dependency pins/overrides live in `pnpm-workspace.yaml` (`overrides:`), not in `package.json`.
- `pnpm dev` and `pnpm build` run `sync:static` first, so a fresh clone works without extra steps.
- `ib_economics.py` is a standalone script kept as a code sample; it is not part of the site build.

## Checks before claiming something works

```sh
pnpm build   # 34 pages, must succeed
pnpm check   # astro check, must stay at 0 errors
```

Do not report a UI change as done without a build, and do not assume a change is live until it is
committed and pushed to `master` (that is what triggers the Pages deploy).

## Environment

`.env` is required for local dev and is git-ignored. See the README for the variables
(`PUBLIC_TOOLS_API_BASE`, `PUBLIC_GOOGLE_MAPS_API_KEY`, `BASE_PATH`, `SITE_URL`). Never commit secrets.
Server-side features (PDF tools, QR codes, album art, RBHS, WLU pool schedule) are hosted on
`lenerva.com/api`, not in this repo.

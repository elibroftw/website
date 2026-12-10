# Website

My personal website: a static [Astro](https://astro.build) + [Svelte](https://svelte.dev) site with
Tailwind/shadcn-svelte available for new work, deployed to GitHub Pages.

> [!IMPORTANT]
> **This repo has one app: the Astro site in `src/`.** `.github/workflows/deploy-pages.yml` runs
> `pnpm build` → `astro build` → publishes `dist/`. Every page is `src/pages/<route>.astro` — the homepage
> is `src/pages/index.astro`. See [AGENTS.md](AGENTS.md) for conventions.

## Stack

- **Astro** for static page generation and routing
- **Svelte** for interactive pages (PDF tools, QR generator, album art search, pool schedule, map, etc.)
- **Tailwind CSS v4** + a shadcn-svelte-compatible `components.json`
- The original `static/css/base.css`, `light.css`, and `dark.css` remain the visual source of truth
- Server-side features live on [lenerva.com](../lenerva.com) under `/api`: PDF split/combine, QR codes,
  Spotify album art, RBHS announcements, and the WLU pool schedule

## What it contains

- My prominent software projects
- An aesthetic version of my resume
- Album art search
- Articles I have written
- Prettified WLU pool schedule
- Useful software I use
- Resources for learning
- Socials
- QR code generator, PDF splitter, and PDF combiner

## Local development

```sh
pnpm install
pnpm dev
```

Astro copies the Flask-era `static/` directory to `public/static/` before dev/build (it is git-ignored), so there
is still one source of truth for assets.

## Environment variables

Create a `.env` file:

```env
# Server API. Optional: local dev already defaults to production lenerva.com.
PUBLIC_TOOLS_API_BASE=https://lenerva.com

# Optional: Google Maps key for /skateboarding-toronto/
PUBLIC_GOOGLE_MAPS_API_KEY=

# Optional: use /<repo>/ when deploying as a GitHub Pages project site
# BASE_PATH=/website
# SITE_URL=https://elibroftw.github.io
```

## Build and preview

```sh
pnpm build
pnpm preview
```

## Deploying to GitHub Pages

`.github/workflows/deploy-pages.yml` builds the site and publishes `dist/` using GitHub Actions. Enable
**Settings → Pages → Source: GitHub Actions** in the repository.

The workflow uses these repository variables (all optional):

| Variable | Default | Purpose |
| --- | --- | --- |
| `BASE_PATH` | `/` | Set to `/<repo>/` for a project site without a custom domain |
| `SITE_URL` | `https://elijahlopez.ca` | Used for canonical URLs/sitemap |
| `PUBLIC_TOOLS_API_BASE` | `https://lenerva.com` | Server-side tools API |
| `PUBLIC_GOOGLE_MAPS_API_KEY` | empty | Enables the Toronto skate map |

`public/CNAME` contains `elijahlopez.ca`. Remove it if you deploy without that custom domain.

## History: the old Flask app

The site used to be a Flask app (`app.py`, `templates/`, `blueprints/`, `modules/`, `requirements.txt`,
`Dockerfile`, `Procfile`, `gunicorn.conf.py`). It stopped serving the public site when the site moved to
Astro, and its server-side features (PDF tools, QR codes, album art, RBHS, WLU pool schedule) now live on
`lenerva.com/api`. It was **deleted**; its final state is kept as the git tag [`flask-final`][flask-final]
for reference by old code samples.

[flask-final]: https://github.com/elibroftw/website/tree/flask-final

Do not reintroduce Jinja templates or `render_template()` into this repo — there is no templating layer.
`static/` was kept because Astro also uses it (it is copied to `public/static/` before every dev/build).

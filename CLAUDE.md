@AGENTS.md

# Claude Code

Repo guidance lives in [AGENTS.md](AGENTS.md) and is imported above. The short version:

- This repo has one app: the Astro site in `src/`, deployed by `.github/workflows/deploy-pages.yml`.
- The old Flask backend was deleted (see git tag `flask-final`). There is no `templates/` directory,
  no Jinja, and no `render_template` — the homepage is `src/pages/index.astro`.
- Verify with `pnpm build` and `pnpm check`.

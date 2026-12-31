# AGENTS.md

This repository is the static Coming Soon holding page for `benalloway.com`.

- Static assets only. Edit `public/index.html`; keep it self-contained (inline
  CSS, no scripts, no external fonts, no build step).
- Keep `public/favicon.ico`, `public/favicon.svg`, and
  `public/fonts/instrument-serif-italic-latin.woff2` at their current paths,
  and keep the `noindex` meta tag and visual design intact.
- `wrangler.jsonc`: Worker `benalloway-dot-com`, assets directory `./public`,
  SPA fallback for unknown paths, apex/www custom domains, no bindings,
  `workers_dev` and `preview_urls` false. Do not add KV or server code.
- Merges/pushes to `main` deploy production via CI with existing Cloudflare
  repository secrets. Never read, commit, or expose secrets. Do not run a
  production deploy without explicit authorization.
- Production changes need a Change / Verify / Rollback entry in `CHANGES.md`.
- Local checks: `npm run dev` then request `/`, `/movies`, `/recipes`,
  `/favicon.ico`, `/favicon.svg`, and
  `/fonts/instrument-serif-italic-latin.woff2`; also run
  `npx wrangler deploy --dry-run`.

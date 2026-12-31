# CHANGES — production log

What is live. One entry per production deploy, newest first, in the same
commit that changes production. Change / Verify / Rollback. Older app-era
entries remain in git history.

---

## 2026-12-31 — Static assets-only cutover

Change: Replaced the Astro SSR app and repo process with a static
assets-only Worker. The existing Coming Soon holding page is now
`public/index.html` with the same visual design, self-hosted Instrument
Serif italic woff2, B.A. monogram favicons, and `noindex`; `wrangler.jsonc`
serves `./public` with SPA fallback for unknown paths (`/movies`, `/recipes`,
etc.), keeps the apex/www custom domains, and contains no KV/Worker bindings
(`workers_dev` and `preview_urls` false). Removed Astro/Tailwind/UI source and
dependencies, content, docs, plans, Forge/Sandcastle tooling, agent skills,
issue/PR templates, Forge/Review workflows, and the `SESSION` KV binding.
Git history is intact. CI now runs only `npm ci` and `wrangler deploy` on
`main` using the existing `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`
repository secrets.

Verify: Clean `npm ci` from the regenerated Wrangler-only lockfile;
`npx wrangler deploy --dry-run` reads `./public` (0.31 KiB upload, no
bindings); local `wrangler dev` returns 200 `text/html` with the holding
page for `/`, `/movies`, `/recipes`, and `/deep/path` (SPA fallback), 200 with
byte-matching `favicon.ico`, `favicon.svg`, and woff2 font, and 307 `/index.html`
to `/`. Production checks after deploy: `https://benalloway.com` and
`https://www.benalloway.com` plus `/movies` and `/recipes` show “Coming Soon”,
favicon/font 200, and `noindex` present. CI run `53036784980` succeeded;
Cloudflare settings show zero bindings.

Retirement cleanup: removed the Recipes route/redirect/custom domain/DNS and
the `recipes` Worker, D1 `recipes-db`, empty R2 `recipes-media`, empty KV
`recipes-session`; removed the orphan `draftkit` Worker/subdomain/DNS and the
now-empty `benalloway-session` KV. `recipes.benalloway.com` and
`draftkit.benalloway.com` no longer route; `benalloway.com/recipes` falls
through to the static holding page. Verified private backups exist before
deletion.

Rollback: `npx wrangler rollback` restores only the previous Worker code
version; the deleted KV namespace, Recipes resources, routes, and DNS must be
recreated separately if a full app rollback is ever required. Revert the
commit to restore repo files.

---

## 2026-12-21 (later) — B.A. monogram favicon

Change: Replaced the old photo `public/favicon.ico` with a custom black-and-white
“B.A.” monogram (16/32/48 frames) and added `public/favicon.svg` (primary).

Verify: Local preview and production `/favicon.svg` / `/favicon.ico` return 200
with correct image types.

Rollback: `git revert <this commit>` and push to `main` (or
`npx wrangler rollback`).

---

## 2026-12-21 — Coming soon holding page (site taken down)

Change: benalloway.com serves only a minimal holding page: white background,
black Instrument Serif italic “Coming Soon” (self-hosted
`public/fonts/instrument-serif-italic-latin.woff2`), no nav/footer/scripts,
`noindex`, catch-all route for any path.

Verify: Local preview shows the page at `/` and old paths; font and favicon 200.

Rollback: `git revert <this commit>` and push to `main` (or
`npx wrangler rollback`).

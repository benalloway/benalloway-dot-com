# CHANGES — production log

What is live. One entry per production deploy or schema change, newest first,
in the same PR/commit that changes production. Keep it terse: Change / Verify / Rollback.

Verify uses: `production = https://benalloway.com`.
Rollback for a bad worker deploy: `npx wrangler rollback` (immediately reverts to
the previous version).

---

## 2026-12-21 (later) — B.A. monogram favicon

Change: Replaced the old photo `public/favicon.ico` with a custom black-and-white
“B.A.” monogram: black rounded square, white Playfair Display SemiBold Italic
initials converted to outlines (free SIL OFL 1.1 font). Added
`public/favicon.svg` (primary) and a multi-size `public/favicon.ico`
(16/32/48); `ComingSoon.astro` links both.

Verify: `npm run check` + `npm run build` green; local preview and production
`https://benalloway.com/favicon.svg` / `/favicon.ico` return 200 with the
correct image types and the ICO contains 16/32/48 frames; old photo favicon is
no longer served.

Rollback: `git revert <this commit>` and push to `main` (or
`npx wrangler rollback`).

---

## 2026-12-21 — Coming soon holding page (site taken down)

Change: benalloway.com now serves only a minimal holding page: white
background, black Instrument Serif italic “Coming Soon” (self-hosted
`public/fonts/instrument-serif-italic-latin.woff2`), no nav/footer/scripts.
All previous routes (`/movies*`, `/articles*`, `/draftkit`, `/api/*`) and
public assets (`/images/*`, league rules PDF) were removed; a catch-all route
renders the holding page for any path. Unused app source remains in the repo
(unrouted) for future work. Owner-directed exception to ADR-0004 / the
`@benalloway/ui` design system: the holding page is intentionally
self-contained and black/white instead of Oatmeal/Tailwind/UI primitives
(same precedent as the documented `/draftkit` exception).

Verify: `npm run check` + `npm run build` green; local `npm run preview` shows
the page at `/` and on old paths (`/movies`, `/draftkit`, `/api/health`), font
and favicon 200, removed assets not served; production `https://benalloway.com`
and `https://www.benalloway.com` show only “Coming Soon” after CI deploy.

Rollback: `git revert <this commit>` and push to `main` (or
`npx wrangler rollback` for an immediate previous-version revert).

---

## 2026-10-18 (later) — `/draftkit`: Go-live mode + serverless sync link

Change: Header gains “Go live” toggle (persists in state/backups) — `body.live`
hides budget summary, guide, board, all side panels, notices and footer, leaving
only the sticky budget strip, bid guide and header tools; phone thumb-nav hides
too since its targets are gone. Header also gains “Copy sync link”: full draft
state (sales, notes, stops, picks, names, selected player) base64url-encoded
into the URL hash — opening it on another device imports via the existing
backup validator, then strips the hash. No server, no account, offline-safe.
Guide documents both. No ledger/pricing logic touched.

Verify: 27/27 logic tests, 23/23 browser scenarios (live-mode hide/persist/exit;
sync copy → second-page import with cash cross-check + hash cleanup + damaged
link rejection). Production `https://benalloway.com/draftkit` 200,
byte-identical to kit source, live toggle + sync copy exercised on the live
page.

Rollback: `npx wrangler rollback`.

---


Change: Removed the Player Board's internal scroll container (board renders
full-height in the page scroll, like the side panels). Sticky table header now
rides directly beneath the sticky budget strip (`top: var(--pin-offset)`),
measured live by the existing ResizeObserver. Required `border-collapse:
separate` + `border-spacing: 0` on the board table (visually identical;
Chromium ignores `position: sticky` on `th` under `collapse`) and
`.table-scroll { overflow: visible }` + `.board-panel { overflow: clip }` to
kill the nested scrollport.

Verify: 25/25 logic tests, 21/21 browser scenarios (new assertions: board inner
overflow 0 at desktop widths; stuck `th` y == pin offset). Production
`https://benalloway.com/draftkit` 200 with sha256 matching
`final-draft-kit/5-live-desk.html` (`c2ee1905…`), inner overflow 0, stuck `th`
y 72 on the live page.

Rollback: `npx wrangler rollback`.

---


Change: Added `src/pages/draftkit.ts` serving the Fantrax basketball auction
draft desk at `https://benalloway.com/draftkit`, byte-identical to
`final-draft-kit/5-live-desk.html` (copied verbatim to
`src/assets/draftkit/5-live-desk.html`, imported with Vite `?raw`). Trailing
slash `/draftkit/` 308s to `/draftkit`. League rules PDF copied verbatim to
`public/` so the page's relative link resolves at the apex. Static route only —
no nav/header changes, no schema change. Owner explicitly directed apex-path
placement in-conversation; supersedes ADR-0005 subdomain placement for this
single page (a separate `draftkit` subdomain Worker was deployed first and is
being retired).

Verify: `npm run check` + `npm run build` green; `npm run preview` → `/draftkit`
200 with sha256 matching the source desk file, `/draftkit/` → 308, rules PDF →
200; production checks below.

Rollback: `npx wrangler rollback` (adds one route + two static files; no
schema/config change). Then remove `src/pages/draftkit.ts`,
`src/assets/draftkit/`, and `public/Fantasy Basketball Keeper Rules - Google
Docs.pdf`.

---


Change: Removed the Recipes CTA card from the home page (`/`) so it focuses
on bio + photo strip + articles (left column) + `Movies We Own` shelf snapshot
(right column); header/footer nav unchanged (`Movies` + `Articles`). Adopted
the subdomain-app architecture (ADR-0005): apex subpaths stay content-only
(`/movies`, `/articles`, this worker), the signed-in Recipes app lives at
`recipes.benalloway.com` (`benalloway/recipes` repo), and
`benalloway.com/recipes*` 301s to the subdomain (zone redirect rule
`apex-path consolidation`, ref `recipes-subdomain-to-apex-path`; human applies
in dashboard). This supersedes the earlier apex-path plan (Recipes entry at
`/recipes`), which never shipped — its redirect direction is reversed.

Verify: `npm run check` + `npm run build` green; `/` 200 with no recipes CTA,
`/movies` + `/articles` 200.

Rollback: `npx wrangler rollback` (home-page content + docs only; no schema change).

---

## 2026-10-15 — Centralized `@benalloway/ui` design system + Docker-free / GitHub Actions Sandcastle (ADR-0001, ADR-0004)

Change: Consolidated all design standards (typography, buttons, badges, links,
cards, description lists, inputs, filter chips, stats, disclosures) into
`@benalloway/ui` (`v0.2.0`) and vendored into `src/components/ui/` +
`src/styles/global.css` via `scripts/sync-ui.sh`; extracted `MovieCard`,
`MovieArtwork`, and `MovieShelfCard` components; refactored all pages and
layouts to compose `src/components/ui/*` primitives. Upgraded `.sandcastle/main.ts`
to run Docker-free by default (`noSandbox()` + git worktrees) and added
`.github/workflows/sandcastle.yml` (`npm run sandcastle:gh` / `Sandcastle` +
`ready-for-agent` label trigger) for running Sandcastle on GitHub Actions.

Verify: `npm run check` + `npm run build` + `npm run sandcastle` green; live
200s across `/`, `/movies`, `/movies/the-fellowship-of-the-ring`, `/articles`,
`/articles/favorite-movies`, `/api/movies.json`, and `/api/health`.

Rollback: `npx wrangler rollback` (UI component refactor + automation only; no schema change).

---

## 2026-10-15 — Oatmeal reskin + two-item nav (ADR-0004)

Change: Reskinned visuals/elements only to Oatmeal olive-instrument
(olive tokens, Instrument Serif display + Inter, rounded-full pill buttons,
tonal badges, sticky olive navbar, full-screen olive mobile menu; layouts,
routes, and Plex data untouched). Reduced header + footer nav to exactly
`Movies` (`/movies`) + `Articles` (`/articles`).

Verify: `npm run check` + `npm run build` green; Playwright desktop + mobile
screenshots of `/`; `curl` 200s for `/`, `/movies`,
`/movies/the-fellowship-of-the-ring`, `/articles`,
`/articles/favorite-movies`, `/api/movies.json`.

Rollback: `npx wrangler rollback` (visuals + nav config only; no schema change).

---

## 2026-10-15 — M0: initial launch of benalloway.com

Change: Scaffolded `benalloway-dot-com` from `benalloway/recipes` framework
(Astro 7 SSR + `@astrojs/cloudflare` + Tailwind CSS v4 + Sandcastle + Pocock
skills); ported Tailwind Plus Spotlight layout/typography + Catalyst UI Kit
badges/buttons/description-lists with MD3 mobile touch targets (`min-h-11` /
`min-h-12` + `TouchTarget` expansion) and plain-TS islands (`header-nav.ts`,
`movie-filter.ts`); shipped About home page (`/`), Plex-portable movie
collection (`/movies`, `/movies/[slug]`, `/api/movies.json`), Markdown wiki &
articles (`/articles`, `/articles/favorite-movies`,
`/articles/how-this-wiki-works`), and `/api/health`. Custom domains `benalloway.com` and `www.benalloway.com` attached; Cloudflare zone `always_use_https` enabled (301 HTTP → HTTPS redirect).

Verify: `npm run check` + `npm run build` green; `curl -s https://benalloway.com/api/health` → `{"ok":true,...}`; `/`, `/movies`, `/movies/the-fellowship-of-the-ring`, `/articles`, `/articles/favorite-movies`, and `/api/movies.json` all return 200.

Rollback: `npx wrangler deployments list` → `npx wrangler rollback`.

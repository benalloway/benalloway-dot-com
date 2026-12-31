# benalloway.com

Static “Coming Soon” holding page for `https://benalloway.com` and
`https://www.benalloway.com`, deployed as a Cloudflare Workers static-assets-only
Worker. There is no build step, Worker script, or runtime binding.

## Files

- `public/index.html` — self-contained page (inline CSS, self-hosted Instrument
  Serif italic, `noindex`, favicons)
- `public/favicon.ico`, `public/favicon.svg`
- `public/fonts/instrument-serif-italic-latin.woff2`
- `wrangler.jsonc` — assets directory `./public`, SPA fallback, custom domains,
  `workers_dev` and `preview_urls` disabled

Any path without a matching static asset (for example `/movies` or `/recipes`)
serves `public/index.html`.

## Local development

```sh
npm install
npm run dev       # wrangler dev (serves ./public)
npm run deploy    # wrangler deploy (production)
```

## Deploy

Pushes to `main` deploy production via `.github/workflows/ci.yml` using the
existing repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
Manual production deploys require an authenticated Wrangler session.

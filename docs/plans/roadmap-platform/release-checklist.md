# Release checklist — StackPath

Use this for every preview or production deployment. Branch:
`feature/roadmap-platform`.

## Before deploying

- [ ] `pnpm install --frozen-lockfile` succeeds from a clean checkout.
- [ ] `pnpm lint`, `pnpm typecheck`, `pnpm i18n:check`, `pnpm content:check`.
- [ ] `pnpm test:coverage` passes the configured thresholds.
- [ ] `pnpm build` with `VITE_SITE_URL` set to the exact deployment origin.
- [ ] `pnpm site:check` passes: 157 pages, 157 sitemap URLs, initial JS ≤150 KiB.
- [ ] `pnpm e2e` passes all checks with 0 console errors.
- [ ] `docs/plans/roadmap-platform/phase-8-report.md` records the content and
      link sweep results.
- [ ] Cloudflare repository variables set: `CLOUDFLARE_PAGES_PROJECT`,
      `SITE_URL` (production origin only). Secrets set: `CLOUDFLARE_API_TOKEN`,
      `CLOUDFLARE_ACCOUNT_ID`.

## Deploy

- [ ] Run the `Deploy` workflow manually (`workflow_dispatch`). Never enable a
      push trigger without explicit approval.
- [ ] Use `preview` from a feature branch; use `production` from `main` only.
- [ ] Set `VITE_SITE_URL` to the final origin before the build step; canonicals,
      sitemap and OG URLs are baked into static output at build time.
- [ ] Record the returned deployment URL and the commit SHA.

## After deploying

- [ ] Open `/`, `/roadmaps/frontend/`, a topic and `/search/?q=html5` at
      390 / 768 / 1440; no overflow, 0 console errors.
- [ ] Verify a custom 404 (`/not-a-route`) shows the StackPath "Off the map"
      page, not the Cloudflare default.
- [ ] Verify canonical, OG URL and `sitemap.xml` use the deployed origin.
- [ ] Run Lighthouse on the four key routes: all four categories ≥95.
- [ ] Check that progress saved in one browser session survives a reload.
- [ ] Attach the screenshots from `docs/plans/roadmap-platform/screenshots/`.

## Rollback

Cloudflare Pages keeps prior deployments.

1. Open the Cloudflare Pages project → **Deployments**.
2. Pick the last known-good deployment and choose **Rollback to this
   deployment**.
3. Confirm the origin serves the previous build; re-run the four Lighthouse
   routes and the 404 check.
4. If the release introduced bad generated content, fix the Markdown, run
   `pnpm content:build` and commit the regenerated JSON with the fix.
5. Record the rollback, its cause and the follow-up issue in the phase report.

No rollback command is wired into CI: restoring shared state must be an
explicit human decision.

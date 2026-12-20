# Launch note — StackPath

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## What is ready

StackPath turns the repository's 397 Markdown files into a navigable learning
site: a home page with a route picker, an index of all 12 domains, three fully
mapped roadmaps (frontend, backend, DevOps), one page per topic, offline search,
and local-first progress with import/export. All 157 public pages are
prerendered as static HTML.

- Visual identity: Field Atlas — warm paper / blueprint themes, numbered stops,
  contour motifs and a route-line progress visual. Original design, not a
  roadmap.sh copy.
- Content: Markdown is the only source. `pnpm content:check` fails on drift;
  1,584 generated resource links across 215 domains are all HTTPS. All source
  lives in `packages/content/`: the 12 numbered domains in `domains/` and the
  graph-only extras in `extra/`, both covered by the corpus scan.
- Performance: 138.9 KiB gzip initial JS; LCP 0.9 s, CLS ≤0.008;
  Lighthouse 100/100/100/100 locally on four key routes.
- Accessibility: axe 0 WCAG 2.0/2.1 A+AA violations at 390 / 720 / 1440;
  skip-link-first tab order; reduced-motion and live progress announcements.
- Delivery: `pnpm build` produces a static site with sitemap, robots, SEO meta,
  structured data, OG images, favicons and a custom 404.

## How to run

```bash
pnpm install
pnpm content:build
pnpm dev
```

Production verification:

```bash
pnpm lint
pnpm typecheck
pnpm i18n:check
pnpm content:check
pnpm content:links
pnpm test:coverage
pnpm build
pnpm site:check
pnpm e2e
```

## Deploying

The `Deploy` GitHub Actions workflow is manual only. It builds with the exact
`VITE_SITE_URL`, runs the gates above, then deploys `apps/web/build/client` to
Cloudflare Pages. Required repository variables: `CLOUDFLARE_PAGES_PROJECT`,
`SITE_URL` (production). Required secrets: `CLOUDFLARE_API_TOKEN`,
`CLOUDFLARE_ACCOUNT_ID`. Follow `release-checklist.md` for verification and
rollback.

Nothing has been committed, pushed, merged or deployed. Publishing requires
explicit approval.

## Proposed next steps

1. Commit `feature/roadmap-platform` after approval, push it and confirm CI is
   green.
2. Manually dispatch a preview deploy, review at 390 / 768 / 1440, then run
   Lighthouse against the deployed origin.
3. Dispatch a production deploy from `main` when the preview is signed off.
4. Post-v1: accounts/sync, question bank, best-practice tracks, and full graphs
   for the nine outline domains.

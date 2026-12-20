# Phase 7 report — Tests, CI and deployment readiness

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

Every local gate is now runnable with one command sequence, encoded in a CI
workflow, and repeatable against a production build by the E2E harness. A
manual-only deployment workflow and release/rollback checklist complete the
delivery path without publishing anything automatically.

## What was built

### Automated E2E and preview

- `tools/preview-server.mjs` — small static server for
  `apps/web/build/client`. Resolves prerendered directories to `index.html`,
  serves `404.html` with a 404 status for unknown paths, uses an ephemeral port
  by default so it never collides with a running dev server.
- `tools/e2e-check.mjs` — portable Chrome DevTools Protocol harness (no
  Playwright dependency). Covers discovery, skip-link order, graph node count
  and arrow-key traversal, mark complete + header chip + localStorage, reload
  persistence, `/progress` listing, JSON import restore, search deep link,
  390 px overflow, custom 404 and console errors. `CHROME_PATH` works on macOS
  and Linux.
- Scripts `pnpm preview` and `pnpm e2e`.

### Static-host 404

- `/404` is now prerendered; `tools/prepare-static.mjs` copies it to
  `apps/web/build/client/404.html` after the web build so Cloudflare Pages
  serves the StackPath 404 instead of its own.
- `tools/check-site.mjs` excludes the 404 page from sitemap parity and verifies
  its canonical. `tools/generate-site-assets.mjs` discovers Chrome via
  `CHROME_PATH` / Linux paths so OG images can be regenerated on CI.

### CI and deployment

- `.github/workflows/ci.yml` — checkout → pnpm 9.15.4 → Node from `.nvmrc` →
  Chrome → frozen install → lint → typecheck → i18n → content drift → coverage
  → build → site check → E2E, then a Lighthouse job on four key routes with
  ≥95 in all categories, LCP ≤2 s and CLS ≤0.05.
- `lighthouserc.json` — assertions used by the Lighthouse job.
- `.github/workflows/deploy.yml` — **manual `workflow_dispatch` only**, with
  `preview`/`production` choice, Cloudflare Pages deploy, and the same build
  gates. No push or scheduled trigger is enabled.
- `docs/plans/roadmap-platform/release-checklist.md` — preflight, deploy,
  post-deploy verification and rollback via Cloudflare's prior deployment.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass — 0 warnings |
| `pnpm typecheck` | pass — all 3 workspace projects |
| `pnpm test:coverage` | pass — 59 tests; 98.45% lines, 88.01% branches, 100% functions |
| Coverage thresholds | pass — parser files 95.76–100% lines, functions 100% |
| `pnpm i18n:check` | pass — 171 keys |
| `pnpm content:check` | pass — generated files match Markdown |
| `pnpm build` | pass — 157 pages plus `404.html` |
| `pnpm site:check` | pass — 157 sitemap URLs, 184 internal targets, 138.9 KiB initial JS |
| `pnpm e2e` | pass — 15/15 checks, 0 console errors |
| Workflow/YAML syntax | `ci.yml` and `deploy.yml` parse; `lighthouserc.json` is valid JSON |
| Lighthouse on local build | 100/100/100/100 on all four routes (Phase 6 evidence, unchanged) |

## Known limits

- The GitHub Actions workflows have **not been run on GitHub**: nothing was
  pushed. Their commands are the exact local commands that pass here.
- No Cloudflare account variables/secrets are configured in this repo, and no
  preview or production URL exists yet. Deployment requires an explicit manual
  dispatch after approval.
- Lighthouse CI is configured but only exercised via the local Lighthouse CLI
  in Phase 6; the action itself runs on GitHub.
- All content changes remain local and uncommitted on `feature/roadmap-platform`.

## Next step

Phase 8 performs the final content/link/copy QA and launch docs. After explicit
approval, commit the branch, push it, let CI go green, then manually dispatch a
preview deploy and review it at 390 / 768 / 1440.

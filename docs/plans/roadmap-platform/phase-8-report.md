# Phase 8 report — Content QA, link sweep and launch

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

The v1 acceptance criteria pass locally. Content has no parser issues, every
generated resource URL is HTTPS, UI copy has a singular-result fix, the README
explains how to run the site, and final screenshots exist at three widths. All
Markdown now lives under `packages/content/` — the 12 domains in `domains/` and
the graph-only extras in `extra/` — with every reference updated and generated
output byte-identical after the move. All Phase 7/8 work remains local and
uncommitted.

## What was done

### Content QA

- `pnpm content:check` — generated files are byte-identical to a fresh parse of
  the 397 Markdown files, including the relocated set below. Content report:
  12 roadmaps, 0 issues, 1,289 extracted resource links, 565 unique URLs.
- `pnpm content:links` (`tools/check-content-links.mjs`) — 1,584 generated
  resource links across 215 unique domains, all HTTPS with valid hosts. Added
  to both CI and deploy workflows. External HTTP status checking stays with the
  existing weekly `markdown-link-check` workflow.
- Flagship gates unchanged: frontend 13 nodes / 69 resources, backend 23 / 43,
  DevOps 11 / 74.

### Markdown corpus relocation

The repository root now contains only `apps/`, `docs/`, `packages/`, `tools/`
and the top-level config/docs files. All Markdown source lives under
`packages/content/`.

- Moved the 12 numbered domain folders (`01-Frontend-Development` …
  `12-Tools-Setup`) from the repo root into `packages/content/domains/`.
- Moved the three folders referenced by `extraNodes` into a single
  `packages/content/extra/` directory:
  `frontend-exercises/`, `frontend-projects/` and `terraform/` (including its
  `Books/`, `Projects/` and `Videos/` children) — six Markdown files total.
- Added an optional `contentDir` argument to `generateRoadmap` in
  `packages/content/src/generate.ts` so `config.folder` stays the stable
  `sourceFolder` value while paths resolve from the new corpus directory;
  `buildHeadingNodes` uses the same directory for its domain resource pool.
- Pointed `packages/content/src/cli.ts` at `packages/content/domains/` and added
  `packages/content/extra/` to the corpus scan, so `content-report.json` still
  counts all 397 Markdown files and both trees stay covered by `content:check`.
- Updated `extraNodes` paths, 24 root `README.MD` links, the repository tree
  diagram, the quick-start paths and the two extra-folder links in
  `packages/content/domains/01-Frontend-Development/README.md`. The one
  cross-domain link between Data Science and AI/ML still resolves because both
  folders moved together. A full relative-link sweep of all 397 markdown files
  reports 0 broken links.
- Verified `roadmaps.json`, `index.json` and `content-report.json` are
  byte-identical to the pre-move output; no topic, resource or graph changed.

### Copy pass

- `apps/web/app/i18n/en.json` — added `search.resultsTitleOne` so a single hit
  reads `1 result` instead of `1 results`; `search.tsx` selects the singular key
  by count.
- Reviewed all 172 keys: no lorem text, no mixed terminology for progress,
  roadmap or topic states. `pnpm i18n:check` passes with all keys used.

### Launch materials

- `README.MD` — added a short StackPath section with the site URL, scope of the
  three full routes and the local run/verify commands; linked from the table of
  contents.
- `docs/plans/roadmap-platform/launch-note.md` — what shipped, how to run,
  deployment prerequisites and the proposed next steps.
- `docs/plans/roadmap-platform/release-checklist.md` (Phase 7) — preflight,
  deploy, post-deploy checks and rollback.
- Final screenshots: `screenshots/phase8-*.png` for home, roadmaps index,
  roadmap graph, topic, progress and search at 390 / 768 / 1440, captured from
  the current production build. All six runs reported 0 console errors.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass — 0 warnings |
| `pnpm typecheck` | pass — all 3 workspace projects |
| `pnpm i18n:check` | pass — 172 keys, all used, none missing |
| `pnpm content:check` | pass — 0 issues |
| `pnpm content:links` | pass — 1,584 links, 215 domains, all HTTPS |
| `pnpm test:coverage` | pass — 59 tests; 98.45% lines, 87.55% branches, 100% functions |
| `pnpm build` | pass — 157 pages + `404.html` |
| `pnpm site:check` | pass — 157 sitemap URLs, 184 internal targets, 138.9 KiB initial JS |
| `pnpm e2e` | pass — 15/15 checks, 0 console errors |
| Lighthouse (local production build) | 100/100/100/100 on `/`, roadmap, topic, search deep link |
| Screenshots | 18 final Phase 8 captures at 390 / 768 / 1440, 0 console errors |

## Acceptance criteria review

All v1 acceptance criteria in `brief.md` are met locally: 12 domains, 3 full
roadmaps, topic pages, computed progress chip and counts, offline search,
local-first progress with import/export, deterministic graph, responsive at
390 / 768 / 1440, one `en.json`, generated content committed-ready, and the
performance/a11y budgets from Phase 6.

## Known limits

- No GitHub CI run, preview URL or production deploy: nothing was pushed and no
  Cloudflare credentials are configured. The workflows are local-verified
  commands only.
- External resource URLs were checked for syntax/HTTPS, not live HTTP status;
  the weekly link-checker workflow handles remote status in GitHub.
- Older phase reports and the brief describe the original root-level folder
  paths; they are historical records. The current layout is documented in
  `README.MD` and resolved by `packages/content/src/cli.ts`. All files remain in
  the repository, so the weekly markdown link checker still covers them; the
  local `content:links` gate reads generated data only.
- No commit, push, merge, PR or deployment has been made.

## Next step

With explicit approval: commit `feature/roadmap-platform`, push it, confirm CI,
manually dispatch a preview deploy, review at 390 / 768 / 1440, then dispatch
production from `main`.

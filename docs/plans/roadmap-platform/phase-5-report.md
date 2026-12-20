# Phase 5 report — Search

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

`/search` is now a real, offline-capable search over the whole library. One
query finds roadmaps, topic stops and curated resources; results are ranked,
highlighted and breadcrumbed. A global `Cmd/Ctrl+K` shortcut opens the same
search from any page, and searches can be shared with `?q=…`.

## What was built

- `apps/web/app/lib/search.ts` — pure, dependency-free index built from the
  generated roadmap data. One entry per roadmap (including outlines), plus a
  topic entry and one entry per resource for the three full roadmaps. Multi-token
  scoring requires every token to match, ranks exact title prefixes highest,
  then roadmap hits, and supports type filters and a result limit.
- `apps/web/app/lib/search.test.ts` — 6 tests covering index shape, full-only
  detail entries, usable destinations, title/resource-domain lookups, filtering
  and limits.
- `apps/web/app/features/search/search-results.tsx` — highlighted `title` and
  `detail`, type label, breadcrumb (`Roadmaps / <route> / <stop>`), internal
  links for roadmaps/topics and external links with a new-tab notice for
  resources.
- `apps/web/app/routes/search.tsx` — 200 ms debounced query, four type filters,
  recent searches (localStorage, five entries), empty/no-results states, result
  count, and `?q=` deep links. `?focus=1` focuses the input.
- `apps/web/app/components/app-shell.tsx` — global `Cmd/Ctrl+K` handler that
  navigates to `/search?focus=1`; the nav item shows a `⌘K` hint on wide screens
  and a translated tooltip.
- `apps/web/app/i18n/en.json` — filter/type/result/recent keys and the shortcut
  labels; total 171 keys.

## Behaviour verified in the browser

- `HTML5` → 1 result: `HTML5 & CSS3 Mastery` (topic), 2 highlighted marks,
  breadcrumb `Roadmaps / Frontend development / HTML5 & CSS3 Mastery`.
- `developer.mozilla.org` → 5 results, all resources; the `Resources` filter is
  the only pressed filter and the result set is unchanged.
- `zzzznotathing` → `0 results` with the `Nothing found` card.
- Submitting `React` saves the query to recent searches and to
  `stackpath:recent-searches`; the chip renders on reload.
- `Cmd+K` on `/roadmaps` navigates to `/search?focus=1` and focuses the search
  input.
- Deep link `/search?q=HTML5` applies the query in a post-hydration effect and
  renders results (Phase 6 fixed a prerender/client mismatch here).
- No console errors and no horizontal overflow at 390 / 768 / 1440.

## Review fixes

- The first draft used an i18next `resultsTitle_one` plural form; it was removed
  because this repo's single-key count convention keeps the checker's
  used/unused accounting exact.
- A literal `⌘K` in JSX was flagged by the custom i18n ESLint rule; it moved to
  `en.json` as `a11y.searchShortcutKey`.
- Added `?q=` deep links so results are shareable and can be captured in
  screenshots without scripted typing.

## Index & offline

The index is derived at module load from the same generated `@stackpath/content`
JSON the app already ships — no second artifact and no runtime fetch. The source
`roadmaps.json` is 30 KB gzip, far inside the ≤2 MB budget. After the first load,
search works from the browser cache with no network requests.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass — 0 warnings |
| `pnpm typecheck` | pass — all 3 workspace projects |
| `pnpm i18n:check` | pass — 171 keys, all used, none missing |
| `pnpm content:check` | pass — generated files match the Markdown corpus |
| `pnpm test` | pass — 56 tests in 11 files |
| `pnpm test:coverage` | pass — 98.43% lines, 87.81% branches, 100% functions |
| `pnpm build` | pass — 157 prerendered HTML pages |
| Built-output link crawl | 3,785 internal `href`s, 0 missing targets |
| Index size | 30 KB gzip (budget ≤2 MB) |
| Browser console | 0 errors at 390 / 768 / 1440 |
| Horizontal overflow | none at 390 / 768 / 1440 |

Screenshots: [`screenshots/phase5-search-*.png`](./screenshots) — results and
empty state at 390 / 768 / 1440.

## Known limits / next step

- The index is a ranked substring scorer rather than a full-text engine; typo
  tolerance and stemming are out of scope for v1.
- `/search` results are client-rendered, so only the shell is in prerendered
  HTML; crawlers reach roadmaps and topics through their own pages.
- Canonical URLs now use the build-time site URL (fixed in Phase 6).
- OG images, sitemap, robots and JSON-LD are in place (Phase 6). Lighthouse CI,
  Cloudflare deployment and a committed branch remain for Phases 7–8 and
  explicit approval.

**Next:** Phase 6 — SEO, performance and accessibility hardening: per-page
title/description/OG/Twitter meta, sitemap/robots/JSON-LD, canonical site URL,
route-level splitting, font preload, axe clean, Lighthouse thresholds.

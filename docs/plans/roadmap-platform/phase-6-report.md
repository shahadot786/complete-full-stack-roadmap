# Phase 6 report — SEO, performance and accessibility hardening

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

StackPath is now production-hardened on a static host: deterministic canonical
and social meta on every route, generated SEO assets, structured data,
self-hosted fonts, a 138.9 KiB gzip initial JS payload, and clean Lighthouse /
axe results. No content or product scope changed in this phase; the same 157
prerendered pages are faster, more discoverable and more accessible.

## What was built

### SEO and social

- `apps/web/app/lib/site.ts` + `apps/web/app/lib/meta.ts` — `SITE_URL` comes from
  `VITE_SITE_URL` or `SITE_URL` with the `https://stackpath.pages.dev` default.
  `pageMeta()` emits title, description, canonical, Open Graph and Twitter tags;
  request-derived origins are gone.
- All nine route modules emit full meta; canonical URLs are absolute and HTTPS.
- `apps/web/app/components/json-ld.tsx` — `WebSite`, `ItemList`, `Course`,
  `BreadcrumbList` and generic `WebPage` builders. Home, roadmaps index, roadmap
  and topic routes emit structured data; search, progress, about, contribute and
  404 emit `WebPage`.
- `tools/generate-site-assets.mjs` — generates `sitemap.xml` (157 URLs),
  `robots.txt`, Cloudflare `_headers`, and 13 OG images (default + 12 roadmaps,
  1200×630). Root `pnpm build` runs it before the web build; `pnpm site:assets`
  runs it alone.
- Favicons (`favicon.svg`, generated `favicon.ico`) and
  `routeDiscovery: { mode: 'initial' }` avoid 404s from a static file server.

### Performance

- `packages/content/src/schema.ts` / `cli.ts` / `validate.ts` — `index.json`
  entries now carry validated `topics` and `resources` counts. The temporary
  `totals.json` artifact was removed.
- `apps/web/app/data/catalog.ts` — lightweight index/report module. Home,
  roadmaps index and the app shell use it; full `roadmaps.json` is imported only
  by roadmap, topic, search and progress routes.
- `apps/web/app/lib/progress.tsx` — replaced the browser-side Zod validator with
  a small typed guard, keeping the same versioned localStorage shape and all
  export/import behaviour.
- Fonts are self-hosted under `apps/web/public/fonts`, declared with
  `@font-face`, and preloaded in `root.tsx`; no external font requests remain.
- `tools/check-site.mjs` (`pnpm site:check`) checks page count, sitemap parity,
  meta, JSON-LD, favicon, asset presence, internal links and the JS budget.

### Accessibility and interaction

- `aria-live="polite"` on the header progress chip and the progress summary.
- Reset-zoom button label is now `Reset zoom to {{percent}}`, so the accessible
  name includes the visible `100%`; axe's label-content-name check passes.
- `prefers-reduced-motion` is verified: 37 animated elements, maximum duration
  0.00001 s under emulated reduce.
- Search deep links moved URL/localStorage reads into effects so prerendered and
  hydrated markup match. `?q=html5` no longer throws React hydration error #418.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass — 0 warnings |
| `pnpm typecheck` | pass — all 3 workspace projects |
| `pnpm test` | pass — 59 tests in 11 files |
| `pnpm test:coverage` | pass — 98.45% lines, 88.01% branches, 100% functions |
| `pnpm i18n:check` | pass — 171 keys, all used, none missing |
| `pnpm content:check` | pass — generated files match the Markdown corpus |
| `pnpm build` | pass — 157 prerendered HTML pages |
| `pnpm site:check` | pass — 157 sitemap URLs, 184 internal targets, 138.9 KiB initial JS |
| Initial JS budget | 138.9 KiB gzip (≤150 KiB) |
| Lighthouse `/` | 100 performance / 100 a11y / 100 best practices / 100 SEO |
| Lighthouse `/roadmaps/frontend` | 100 / 100 / 100 / 100 |
| Lighthouse topic | 100 / 100 / 100 / 100 |
| Lighthouse `/search/?q=html5` | 100 / 100 / 100 / 100 |
| Core Web Vitals (local production build) | LCP 0.9 s, CLS 0–0.008, TBT 0 ms on all four routes |
| axe (WCAG 2.0/2.1 A + AA) | 0 violations at 390 / 720 / 1440 on three representative routes |
| Focus order | Skip link → wordmark → Roadmaps → Search → Progress → About |
| Reduced motion | all animation/transition durations ≤0.00001 s under reduce |
| Console | 0 errors in screenshots, axe and Lighthouse runs |
| Horizontal overflow | none at 390 / 720 / 1440 (720 = 200% zoom on 1440) |
| Progress E2E | mark complete → chip updates → localStorage persists → reload keeps state → `/progress` lists topic |
| Search E2E | `?q=html5` fills input, returns 1 result, 0 console errors |

## Review fixes made during the gate

1. The first bundle measured 150.1 KiB gzip — 73 bytes over budget. Splitting
   catalog data from full roadmap data and removing the browser Zod validator
   brought it to 138.9 KiB.
2. Lighthouse best practices started at 96 because a static server had no
   `/favicon.ico` and no React Router `/__manifest`. Added favicons and switched
   route discovery to `initial`; all routes now score 100.
3. The roadmap graph's zoom button had visible text `100%` but an accessible
   name of only `Reset zoom`; the translated label now includes the percentage.
4. `/search?q=…` hydrated with a different query than the prerendered HTML,
   causing React error #418. URL and recent-search reads now happen in effects.
5. `totals.json` duplicated index data; counts now live in the validated index.

## Artifacts

- Lighthouse JSON: [`lighthouse-home.json`](./lighthouse-home.json),
  [`lighthouse-roadmap.json`](./lighthouse-roadmap.json),
  [`lighthouse-topic.json`](./lighthouse-topic.json),
  [`lighthouse-search.json`](./lighthouse-search.json).
- Axe/focus/reduced-motion report: [`phase-6-a11y.json`](./phase-6-a11y.json).
- Screenshots: [`screenshots/phase6-*.png`](./screenshots) — home, roadmaps
  index, graph, topic, progress and search results at 390 / 768 / 1440.

## Known limits

- Canonicals point at `https://stackpath.pages.dev` until deployment sets
  `VITE_SITE_URL` / `SITE_URL` to the real origin.
- Lighthouse here runs against the local production build, not a deployed CDN;
  Lighthouse CI and Cloudflare Pages are Phase 7 work.
- Search results are still client-rendered; crawlers reach content through the
  prerendered roadmap and topic pages.
- No AI-driven features exist in v1, so no AI disclosure or generated-media
  labels are required.
- No commit, push, merge or deployment has been made; all changes remain on
  `feature/roadmap-platform` awaiting explicit approval.

## Next step

Phase 7 wires the same gates into CI and deploys a Cloudflare Pages preview:
install → lint → typecheck → `content:check` → test → build → `site:check` →
Lighthouse CI → link check, then a preview review at 390 / 768 / 1440. Phase 8
then does the final content/link sweep, README launch section and handoff.
Post-v1 candidates remain accounts/sync, best-practice tracks, a question bank
and full graphs for the nine outline roadmaps.

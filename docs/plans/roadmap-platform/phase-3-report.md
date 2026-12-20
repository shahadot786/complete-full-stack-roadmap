# Phase 3 report — Home, all-roadmaps index, route skeleton

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

The generated content is now consumed by the web app. Discovery → roadmap →
topic → mark complete → progress works end to end, with no accounts and no
network calls for progress. The map is still a deterministic route preview;
the interactive serpentine graph is Phase 4.

Building prerenders **157 HTML pages**: 6 static routes (`/`, `/roadmaps`,
`/progress`, `/search`, `/about`, `/contribute`), 12 roadmap pages and 139 topic
pages. `/404` is rendered by the error boundary rather than prerendered.

## Routes built

| Route | Count | Notes |
|---|---:|---|
| `/` | 1 | Hero, 3-question path picker, 3 featured cards, 12-domain grid, stats |
| `/roadmaps` | 1 | Search, level chips, domain chips, sort, progress rings |
| `/roadmaps/:slug` | 12 | Full roadmaps get a route preview + full itinerary; outlines get an "open source" CTA |
| `/roadmaps/:slug/:topicSlug` | 139 | Outcomes, grouped resources, prev/next, completion toggle |
| `/progress` | 1 | Overall/per-roadmap progress, completed list, export/import/reset |
| `/about`, `/contribute` | 2 | Static pages in the Field Atlas layout |
| `/search` | 1 | UI shell only — results arrive in Phase 5 |
| `/404` | — | Friendly not-found route |

## What was built

- `apps/web/app/data/roadmaps.ts` — typed access to generated JSON plus one shared
  count helper used by the map, itinerary, meta line and progress chip.
- `apps/web/app/lib/recommend.ts` — client-only scoring of the three flagship
  paths from goal, experience and weekly time; tested.
- `apps/web/app/lib/meta.ts` — `pageMeta` returns title, description, OG/Twitter
  tags and a real `<link rel="canonical">` descriptor; per-route `meta()`
  functions get their origin from the request loader.
- `apps/web/app/lib/progress.tsx` — versioned localStorage store with Zod
  validation, add/remove completion, export/import and cross-tab sync.
- `apps/web/app/components/topic-state.tsx` — one status function feeding the
  badge, left rule and map marker so every view agrees on a topic's state.
- Route modules listed above; `react-router.config.ts` prerenders every
  generated roadmap/topic path.
- `tools/capture-screenshots.mjs` — headless Chrome screenshot + console-error +
  overflow probe used for the responsive gates.

## Locked conventions verified in the running app

- Roadmap meta line: `Level · Beginner · Time · 24 weeks · 13 topics · 3 levels`.
- Topic meta line: the same counts followed by `Stop 1 of 13`.
- Header chip on `/roadmaps/frontend`: `0 of 13 · 0%`; after completing
  `html-css` it becomes `1 of 13 · 8%` and `/progress` shows `1 / 139`.
- Itinerary renders all 13 nodes, numbered `01…13` once each, in 3 groups — no
  five-row preview and no `09 → 14` jumps.
- Field Notes contains only `PREREQS`, `RESOURCES`, `ABOUT` and the source CTA;
  `LEVEL`/`TIME` appear only in the meta line.
- Outline cards on `/` and `/roadmaps` link to the repo README; only the three
  full roadmaps link to an internal graph.

## Review fixes

- Canonical was emitted as `<meta link="[object Object]"/>`; the descriptor now
  uses `tagName: 'link'` and built HTML contains real `<link rel="canonical">`.
- Generated nodes are inserted by group with contiguous `order` so numbering
  never skips or duplicates; regression test added.
- The header progress count overflowed at 768px; it is now hidden below `lg`
  while the ring remains visible.
- Non-flagship cards no longer promise an internal graph that does not exist.
- The i18n checker's quote regex no longer spans lines, removing false positives.
- Meta lines were extended with computed topic/level counts to match `brief.md`.
- `docs/` and `coverage/` are gitignored so local planning artifacts stay local.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass — 0 warnings |
| `pnpm typecheck` | pass — all 3 workspace projects |
| `pnpm i18n:check` | pass — 154 keys, all used, none missing |
| `pnpm content:check` | pass — generated files match the Markdown corpus |
| `pnpm test` | pass — 39 tests in 9 files |
| `pnpm test:coverage` | pass — 98.43% lines, 87.81% branches, 100% functions |
| `pnpm build` | pass — 157 prerendered HTML pages |
| Built-output link crawl | 4,015 internal `href`s, 0 missing targets |
| Canonical in built HTML | `<link rel="canonical" href="http://localhost/roadmaps/frontend"/>` |
| Browser console | 0 errors on all 6 routes at 390 / 768 / 1440 |
| Horizontal overflow | none at 390 / 768 / 1440 |

### Browser smoke checks

- Path picker: selecting the backend recommendation changes the featured card
  and headings; all three options are radio-accessible.
- `/roadmaps`: 12 cards initially; "Advanced" → 3, "Backend development" → 1;
  `aria-pressed` tracks the active chips.
- Topic completion: `Mark complete` → localStorage
  `{version: 1, completed: {frontend: {html-css: …}}}`, chip and button update,
  `/progress` lists the topic with a timestamp; unmark restores the empty state.
- The apparent `11 of 139` chip reading in an early probe was a **test selector
  artifact**: `header span.font-mono` matched the outer chip, concatenating the
  ring's `1` with the inner `1 of 139 · 1%`. The inner text is correct.

Screenshots: [`screenshots/phase3-*.png`](./screenshots) — home, index,
roadmap, topic, outline, progress at 390 / 768 / 1440.

## Known limits / next step

- Canonical URLs are request-derived, so prerender currently bakes
  `http://localhost` as the origin. A build-time public site URL is configured
  in Phase 6, not left pointing at localhost in production.
- The roadmap page uses a horizontal route preview rather than the interactive
  serpentine map, zoom controls and keyboard traversal — all Phase 4.
- `/search` stores recent queries but returns no results until Phase 5.
- No OG images, sitemap, robots, JSON-LD, Lighthouse CI, Cloudflare deployment
  or committed branch yet — Phases 6–8 and explicit commit approval.

**Next:** Phase 4 — deterministic serpentine graph with SVG edges, a route that
fills in as topics are completed, list-view fallback and keyboard navigation,
then the full progress dashboard.

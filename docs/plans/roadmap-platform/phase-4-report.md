# Phase 4 report — Interactive graph + progress dashboard

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

The atlas is now interactive. Every full roadmap renders a deterministic
serpentine graph with real links, SVG route edges, zoom, a list fallback,
keyboard navigation and a hover/focus preview. Completion recolours the route
and the same state appears on the progress dashboard. Outline domains keep a
generated itinerary and a source CTA instead of a drawn map.

## What was built

- `apps/web/app/lib/graph-layout.ts` — pure, deterministic layout. Fixed node
  geometry (176×76, 64px column gap, 16px row gap), group → column mapping,
  one edge per consecutive stop, edge states, and arrow-key adjacency. A second
  `buildStackedLayout` puts one group per screen section for narrow viewports.
- `apps/web/app/components/roadmap-graph.tsx` — canvas with anchor nodes, SVG
  edge layer, group labels, zoom (80/100/125%), list-view toggle, three-item
  legend, preview card on hover/focus, and arrow-key traversal with Escape.
- `apps/web/app/components/route-strip.tsx` — compact per-roadmap route used on
  the dashboard, sharing the same `statusFor` states as the graph.
- `apps/web/app/routes/roadmap.tsx` — full roadmaps render `RoadmapGraph`;
  outlines render a card with the generated itinerary and a source CTA. The
  itinerary still lists every node with the same `01…N` numbers.
- `apps/web/app/routes/progress.tsx` — route strips added to each roadmap card.
- `apps/web/app/app.css` — edge colours/dashes and the 240ms stroke draw,
  zeroed by the existing `prefers-reduced-motion` rule.
- `apps/web/app/i18n/en.json` — graph labels; total 164 keys.

## Behaviour verified in the browser

- Frontend: 13 anchor nodes numbered `01…13`, 12 SVG edges, 3 group columns at
  `x = 0 / 240 / 480`, canvas 656×508 at desktop.
- At 390px the same roadmap switches to a stacked route: every node at
  `x = 0`, tops `48 / 140 / 232 / 420 …`, canvas 176×1484, still 12 edges.
  The switch runs before paint, so prerendered HTML stays crawlable without a
  hydration mismatch or visible shift.
- Edge states after completing `html-css`, `javascript-es6` and
  `state-management`: 2 done, 1 current, 9 ahead; three success markers; chip
  `3 of 13 · 23%`. `/progress` shows `3 / 139` and a 13-segment strip with
  three green segments and one vermillion current segment.
- Keyboard: focus stop 01 → ArrowDown → stop 02; ArrowRight → stop 05 (first
  stop of the next column, clamped row). Preview card appears with focus and
  clears on Escape. Enter uses the native link.
- Zoom and list/map toggles work; list view exposes all 13 stops as links.
- Legend reads solid = done, hollow ring = current, dotted = ahead.
- Reduced motion is handled in CSS; no animation under the media query.

## Review fixes

- The first legend used a thick solid line for "current"; it now uses the
  hollow vermillion ring required by the locked state table.
- Edge construction was shared between the column and stacked layouts instead
  of duplicated, so both produce identical states and paths.
- Mobile layout selection uses a layout effect with a server-safe fallback,
  avoiding a hydration mismatch while keeping graph links in prerendered HTML.
- Outline roadmaps no longer show a drawn-map promise they cannot fulfil.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass — 0 warnings |
| `pnpm typecheck` | pass — all 3 workspace projects |
| `pnpm i18n:check` | pass — 164 keys, all used, none missing |
| `pnpm content:check` | pass — generated files match the Markdown corpus |
| `pnpm test` | pass — 50 tests in 10 files |
| `pnpm test:coverage` | pass — 98.43% lines, 87.81% branches, 100% functions |
| `pnpm build` | pass — 157 prerendered HTML pages |
| Built-output link crawl | 3,782 internal `href`s, 0 missing targets |
| Graph interaction, 4× CPU throttle | list 7.8 ms, map 7.9 ms, zoom 5.5 ms |
| Browser console | 0 errors at 390 / 768 / 1440 |
| Horizontal overflow | none at 390 / 768 / 1440 |
| Persistence E2E | 3 stops → reload → graph, chip and dashboard agree |

Screenshots: [`screenshots/phase4-*.png`](./screenshots) — graph, outline and
progress at 390 / 768 / 1440.

## Known limits / next step

- `/search` remains a UI shell with no result index until Phase 5.
- Canonical URLs still use the request origin (`http://localhost` when
  prerendered); a build-time public URL arrives in Phase 6.
- No OG images, sitemap, robots, JSON-LD, Lighthouse CI, Cloudflare deployment
  or committed branch yet — Phases 5–8 and explicit commit approval.

**Next:** Phase 5 — build a static search index from the prerendered pages (or
the Fuse.js fallback) and wire `/search` to return roadmaps, topics and
resources with filters and highlighted matches.

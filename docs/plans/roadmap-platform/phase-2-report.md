# Phase 2 report — Content pipeline

Date: 2026-11-25. Branch: `feature/roadmap-platform`.

## Outcome

Markdown remains the only source of truth. `packages/content` parses the
12 domain folders at build time, validates the result with Zod, and writes
deterministic JSON. The web app has not yet started consuming the JSON; that is
Phase 3.

## Generated artifacts

| File | Size | Purpose |
|---|---|---|
| `packages/content/generated/roadmaps.json` | 371 KB | Full roadmap, group, node, resource and edge data |
| `packages/content/generated/index.json` | 4 KB | Lightweight catalog for `/roadmaps` and discovery |
| `packages/content/generated/content-report.json` | 2 KB | Counts and skipped-item report for CI/logs |

Corpus: 397 Markdown files, 1,284 extracted resource links, 563 unique URLs,
139 topic nodes, 0 reported issues.

| Roadmap | Status | Groups | Nodes | Unique resources |
|---|---|---:|---:|---:|
| frontend | full | 3 | 13 | 69 |
| backend | full | 3 | 23 | 43 |
| devops | full | 3 | 11 | 74 |
| mobile | outline | 4 | 8 | 62 |
| data-science | outline | 3 | 7 | 60 |
| ai-ml | outline | 3 | 7 | 29 |
| databases | outline | 3 | 7 | 18 |
| cyber-security | outline | 3 | 6 | 14 |
| game-development | outline | 4 | 7 | 16 |
| blockchain | outline | 3 | 6 | 14 |
| interview-prep | outline | 4 | 40 | 161 |
| tools | outline | 4 | 4 | 30 |

All 139 summaries are unique; slugs are unique within every roadmap. The three
flagship roadmaps pass the ≥10 node / ≥40 resource gate.

## What was built

- `schema.ts` — Zod contract for roadmap, group, node, resource, edge, index
  entry and content report.
- `parse.ts` — Markdown normalisation, TOC/badge/code-block stripping, H2
  section splitting, title/summary/outcome extraction and all three observed
  link shapes (bullets, tables, `**Link:**`).
- `classify.ts` — HTTPS-only filtering, provider detection, URL normalisation,
  resource type heuristics and dedupe.
- `generate.ts` — folder/heading shape discovery, domain-level resource pools,
  override nodes, prerequisite edges and deterministic ordering.
- `validate.ts` — duplicate slug, unknown group, bad edge, cycle and flagship
  minimum checks.
- `cli.ts` — `content:build` / `content:check` with byte-identical drift guard.
- `overrides/catalog.ts` — all 12 domains, with full flagship metadata and
  stable slugs for the three flagship tracks.
- Fixture tests for shapes A/B/C/D, missing README, dedupe, DAG detection,
  index consistency, fallback summaries and collision handling.

## Review fixes

- Backend H2 topics inherit the domain-wide resource pool so the Node.js track
  clears the 40-resource gate without inventing links.
- Table links without useful anchor text fall back to the row label.
- Duplicate slugs are made deterministic instead of failing generation on
  multi-platform outline domains.
- Cycle detection checks all edges, not only explicit prerequisite edges.
- Tailwind scans `packages/ui/src`; shared numbered markers now emit their
  background colours and pass contrast checks.
- The mobile navigation button has a translated accessible name.

## Gates

| Check | Result |
|---|---|
| `pnpm lint` | pass |
| `pnpm typecheck` | pass |
| `pnpm i18n:check` | pass — 95 keys, all used |
| `pnpm content:check` | pass — generated files match corpus |
| `pnpm test:coverage` | pass — 26 tests; 97.59% lines, 86.66% branches, 100% functions |
| `pnpm build` | pass — 6 prerendered shell routes |
| Lighthouse shell a11y | 100 |
| Browser console | 0 errors on `/` and `/roadmaps` |
| Horizontal overflow | none at 390 / 768 / 1440 |

Screenshots: [`screenshots/phase2-home-*.png`](./screenshots) and
[`screenshots/roadmaps/phase2-roadmaps-*.png`](./screenshots/roadmaps).
Lighthouse report: [`lighthouse-shell.json`](./lighthouse-shell.json).

## Known limits / next step

Graph layout is still a pure data concern; the visible map and itinerary are
Phase 3/4 work. Nine non-flagship domains are intentionally outline-only and
must keep the `OUTLINE` badge. Real routes, interactive progress, search and
SEO hardening remain unbuilt.

**Next:** Phase 3 — consume `index.json` and `roadmaps.json` in the app, add
roadmap/topic routes with one shared count function, then wire local progress
before the interactive graph in Phase 4.

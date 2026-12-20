# Plan — StackPath (a roadmap.sh-class learning platform with its own design)

Companion to [`brief.md`](./brief.md). Branch: `feature/roadmap-platform`.

---

## Verified repo context

Facts checked on 2026-11-25 before planning.

| What | Where | Notes |
|---|---|---|
| Content domains | `packages/content/domains/01-Frontend-Development` … `12-Tools-Setup` | 12 numbered folders, each with a `README.md` and level/topic subfolders; relocated from the repo root at handoff |
| Markdown corpus | ~400 `*.md` files | ~1,800 links; resource lists in bullets, tables and `**Link:**` blocks |
| Contribution rules | `CONTRIBUTING.md` | Requires a README in every folder; folder-structure conventions |
| Link checking | `.github/workflows/link-checker.yml`, `link-check-config.json` | Weekly `markdown-link-check`, opens an issue on failure |
| Issue templates | `.github/ISSUE_TEMPLATE/` | Bug report, resource suggestion |
| Root README | `README.MD` | Existing marketing copy and path table (reuse as source, not as the app) |
| License | `LICENSE` | MIT — site footer must keep it |
| Existing app code | none | Greenfield app; no `package.json`, no Node tooling |

**Reused code / assets**

- Domain Markdown as the single content source (no copy-paste into the app).
- `CONTRIBUTING.md` and `LICENSE` rendered on `/contribute` and in the footer.
- Existing link-check config extended to cover generated content URLs.
- Existing emoji/heading conventions parsed, not depended on for anchors.

**Gaps that shape the plan**

- No graph data exists; edges and group order must be authored for the 3
  flagship roadmaps.
- Resource metadata (type, free/paid, duration) is implicit; inferred by parser
  heuristics with override support.
- 15 folders lack a README → parser treats missing content as "outline".

---

## Architecture decisions

### ADR-1 — React Router v7 framework mode + Vite

Matches roadmap.sh's production stack (verified from its bundles) and gives
SSR/prerender with a small client bundle. Framework mode (`@react-router/dev`)
is required so `prerender` can statically generate every roadmap/topic route at
build time.

Rejected: Next.js (equally viable, but further from the target stack), Astro
(less app-like for progress/search), SPA-only (weak SEO).

### ADR-2 — pnpm workspace

```
apps/web            React Router app
packages/content    Zod schema, Markdown parser, overrides, generated JSON
packages/ui         shadcn/ui components + tokens shared by web
```

Content generation is a package, not a script in the app, so it can be unit
tested and reused by future surfaces (docs, CLI, OG image generator).

### ADR-3 — Markdown → typed JSON at build time

`packages/content` parses the existing folder tree into `Roadmap` objects and
validates them with Zod. Output is written to `packages/content/generated/*.json`
and imported by the app. `pnpm content:check` regenerates and fails if the
output differs, so a README change without regenerating breaks CI (drift guard).

Rejected: hand-authored JSON (two sources of truth), runtime parsing (slow,
untestable), rewriting content into roadmap.sh node files (large migration, high
risk of losing content).

### ADR-4 — Deterministic HTML/SVG graph

Nodes are real anchors positioned by a pure layout function (group → column,
order → row, fixed node height). Edges are an SVG overlay computed from the same
coordinates. No DOM measurement, no canvas, no React Flow.

Why: SEO (crawlable links), accessibility (real links + arrow-key navigation),
tiny bundle, predictable mobile performance, no layout thrash.

### ADR-5 — Local-first progress

`localStorage` key `stackpath:progress:v1` with a versioned shape:
`{ version: 1, completed: Record<roadmapSlug, Record<topicId, ISOString>> }`.
Export/import JSON; migration hook for v2 accounts. No network in v1. The
browser uses a small typed guard instead of a Zod schema so the validator does
not ship in the initial bundle (Phase 6 budget fix).

### ADR-6 — Static search

Pagefind indexes prerendered HTML at build. If React Router's prerender output
does not index cleanly, fall back to a Fuse.js index generated from the same
JSON (decision recorded in phase 5; either way, no server).

### ADR-7 — i18n with one locale

`i18next` + `react-i18next`, `apps/web/app/i18n/en.json`, namespaced keys
(`common`, `nav`, `home`, `roadmaps`, `graph`, `topic`, `search`, `progress`,
`about`, `contribute`, `errors`, `a11y`). No other locale files.

### ADR-8 — Deployment

Cloudflare Pages: build `pnpm --filter @stackpath/web build`, output
`apps/web/build/client`, `_headers` for caching/security, `_redirects` for the
SPA fallback of client-only routes. Preview deployment per branch. Custom domain
configured outside the repo.

---

## Content pipeline design

```
01-Frontend-Development/README.md ─┐
01-Frontend-Development/01-Beginner/README.md ─┤
01-Frontend-Development/01-Beginner/HTML-CSS/README.md ─┤
…                                                      ├─▶ parser ─▶ Zod ─▶ generated/frontend.json
packages/content/overrides/frontend.ts ────────────────┘
```

**Parser stages**

1. **Discover** — walk the repo, map top-level folders to canonical slugs,
   collect README files and their level/topic position.
2. **Normalise Markdown** — strip TOC blocks, badges, HTML tables converted to
   structured rows, `**Link:**` blocks and bullets unified into link records.
3. **Classify resources** — URL heuristics:
   `youtube.com|youtu.be` → video; `github.com` → repo/tool; `amazon|oreilly|goodreads`
   → book; `udemy|coursera|edx|pluralsight` → course; `leetcode|hackerrank|codewars`
   → practice; `docs.*|*.dev/docs|developer.*` → doc; else tool.
4. **Build topics** — H2/H3 headings become topics; summary = first paragraph;
   outcomes = bullets under "What you'll learn"/"Learning Objectives";
   prerequisites from override or previous node in the same group.
5. **Apply overrides** — flagship files set group order, edges, featured flags,
   optional nodes, and tighten summaries.
6. **Validate** — schema + rules (below), then emit JSON with stable ordering.
7. **Report** — print counts per roadmap and a list of skipped/ambiguous items
   so content gaps are visible in CI logs.

**Validation rules (CI, hard failures)**

- Unique roadmap slugs; unique topic slugs within a roadmap.
- Topic title 3–80 chars; summary 20–200 chars.
- Every topic has ≥1 resource **or** a content body.
- Every resource URL is `https://`, not a duplicate within the topic, and not in
  the repo's ignore list.
- Every edge references an existing node; `prereq` edges form a DAG (no cycles).
- Every top-level domain folder has exactly one roadmap entry.
- `content:check` output is byte-identical to committed/generated output.

**Flagship minimums (v1 gate)**

| Roadmap | Gate | Generated result |
|---|---|---|
| frontend | ≥10 nodes, ≥40 resources | 13 nodes, 69 resources |
| backend | ≥10 nodes, ≥40 resources | 23 nodes, 43 resources |
| devops | ≥10 nodes, ≥40 resources | 11 nodes, 74 resources |

---

## Phases

Every phase ends production-ready: tests, type-check, lint and a browser check
at 390/768/1440 before the next phase starts. No phase is a stub for a later one.

### Phase 0 — Architecture & content audit — ✅ complete

**Goal:** lock the schema and prove the parser on real content before building UI.

- Inventory all 12 domains: 397 Markdown files; 981 bullet links, 153
  `**Link:**` blocks, 87 table links.
- Three content shapes documented with real paths: level-H2 (backend),
  level-folder (frontend, devops), language/platform layer (backend, mobile),
  plus flat category folders (interview, tools).
- Flagship node sets agreed against real links: frontend 13 nodes / 145 unique
  resources, backend 23 nodes / 47, devops 11 nodes / 84.
- Gate revised from ≥12 to ≥10 nodes per flagship to fit the DevOps corpus.
- Locked page conventions (counts, state colours, serpentine map, Field Notes,
  outline badges) in `brief.md` after reviewing the generated sample.

**Files:** `phase-0-audit.md` holds the measured inventory, parser consequences
and node lists; fixtures are created in Phase 1.

**Gate:** audit complete, schema shape settled, flagship lists agreed, fixture
categories defined. No application code was written.

### Phase 1 — Monorepo, tooling, design system — ✅ complete

**Goal:** a running shell with tokens and primitives, no content yet, already
wearing the Field Atlas identity (see `brief.md` → Design direction).

- `pnpm-workspace.yaml`, root `package.json`, `.nvmrc`, `tsconfig.base.json`.
- `apps/web`: React Router v7 + Vite + TS strict + Tailwind v4 + shadcn/ui.
- `packages/ui`: button, badge, card, dialog, dropdown, tooltip, progress,
  skeleton, tabs, input, sonner toaster.
- Design tokens as CSS variables for both themes (paper default, blueprint
  dark), domain tints, Instrument Serif + Geist Sans/Mono, contour motif
  component, numbered-marker component, focus ring.
- Deliberate divergence from roadmap.sh documented in `packages/ui/README.md`
  so later phases do not drift back toward the cloned look.
- `AppShell`: header (logo, nav, search trigger, progress, theme toggle, GitHub),
  footer (license, contribute), skip-link, 404 route, error boundary.
- i18n bootstrap with `en.json` and a `t()` usage lint rule (no literal JSX text).
- ESLint flat config, Prettier, Vitest, Playwright skeleton, `pnpm` scripts.

**Reused:** `LICENSE`, `CONTRIBUTING.md` links in the footer; the header carries
the StackPath wordmark, the repo is credited in the footer.

**Responsive:** header collapses to a sheet menu on mobile; content max-width
1160; no horizontal scroll at 390.

**Gate:** `lint`, `typecheck`, `test`, `build` pass; shell screenshots at
390/768/1440; dark/light toggle works; Lighthouse shell ≥95 a11y. Verified
2026-11-25: Lighthouse accessibility 100, no console errors, no horizontal
overflow at any width. Fix applied during the gate check: Tailwind now scans
`packages/ui/src`, so shared marker colours emit CSS; the mobile menu has a
translated accessible name.

### Phase 2 — Content pipeline — ✅ complete

**Goal:** all 12 roadmaps generated, 3 fully valid.

- Implement parser, classifier, overrides for `frontend`, `backend`, `devops`.
- Generate `packages/content/generated/*.json`.
- `pnpm content:build` / `pnpm content:check` scripts.
- Unit tests: fixtures, classification, dedupe, cycle detection, drift check.
- Emit `content-report.json` (counts + skipped items) for CI logs.

**Files:** `packages/content/src/{schema,parse,classify,generate,validate,cli,index}.ts`,
`packages/content/overrides/catalog.ts`, generated JSON, and fixture-driven
Vitest suites. Deterministic graph layout stays in Phase 4.

**Gate:** 3 flagship roadmaps meet the revised minimums (≥10 nodes, ≥40 unique
resources); 12 index entries; map/itinerary counts identical; `content:check`
passes; parser coverage ≥90% lines on `packages/content`. Verified 2026-11-25:
12 roadmaps / 12 index entries / 0 issues; 139 unique summaries and unique slugs
per roadmap; coverage 97.59% lines, 86.66% branches; browser smoke check at
390/768/1440 with no console errors. Details: [`phase-2-report.md`](./phase-2-report.md).

### Phase 3 — Home, all-roadmaps index, route skeleton — ✅ complete

**Goal:** users can discover paths; roadmap page exists with a static list.

- Routes: `/`, `/roadmaps`, `/roadmaps/:slug`, `/roadmaps/:slug/:topicSlug`,
  `/about`, `/contribute`, `/404`.
- Home: hero, path picker (3 questions → recommendation), featured cards,
  all-paths grid, stats, how-it-works.
- `/roadmaps`: search filter, level/domain chips, sort, cards with progress ring;
  badge is derived from `status` only — `frontend`, `backend`, `devops` are Full,
  every other domain is Outline.
- Roadmap page: header, stats, topic list (graph placeholder), related roadmaps.
  One shared count function feeds the map, itinerary, meta line and header chip;
  the chip reads e.g. `2 of 13 · 15%`, never a hardcoded percentage. `LEVEL` and
  `TIME` appear only in the meta line.
- Topic page: summary, outcomes, resources grouped, prev/next, mark complete
  (wired to the progress store early so later phases only add UI). Field Notes
  contains only `PREREQS`, `RESOURCES`, `ABOUT` and the CTA; no duplicate
  `LEVEL`/`TIME` rows.
- Unify topic states across every view: completed = green rule + check,
  in progress = vermillion rule + `#A83A22` text + peach row, not started = ink
  rule + hollow circle.
- Prerender config + per-route meta + canonical.

**Reused:** generated JSON, `CONTRIBUTING.md` for `/contribute`.

**Responsive:** cards 1/2/3 columns; roadmap header stacks on mobile.

**Gate:** all routes render for 3 flagship + 9 outline roadmaps; no dead
internal links in the built output; screenshots at 3 widths; E2E smoke
(home → roadmap → topic). Verified 2026-11-25: 157 prerendered HTML pages;
4,015 internal hrefs with 0 missing targets; canonical links present in built
HTML; 154 i18n keys; 39 tests; 98.43% line coverage; 0 console errors and no
horizontal overflow at 390/768/1440. Details:
[`phase-3-report.md`](./phase-3-report.md).

### Phase 4 — Interactive graph + progress dashboard — ✅ complete

**Goal:** the atlas becomes interactive — a clickable map with a route that
fills in as you learn, plus saved progress.

- Layout function: **serpentine** — groups → columns, order runs down each
  column then across to the next, fixed node geometry. Every node rendered once,
  numbered `01…N` with no gaps. Mobile renders one column per group with a
  continuous route down the page.
- Graph component: numbered card nodes as real anchors, SVG edges behind them,
  contour motif backdrop, zoom in/out/fit, three-item legend (solid = done,
  ring = current, dotted = ahead), states from `brief.md` → Locked page
  conventions, preview card on hover/focus.
- Route progress: completed edges solid vermillion, edge into the current node
  vermillion, remaining edges dotted ink; new completions animate the stroke
  draw (suppressed under reduced motion).
- Itinerary below the map uses the same nodes, numbers and states — never a
  truncated five-row preview.
- Keyboard: arrow keys move between nodes, Enter opens, Escape clears focus.
- List view toggle (accessible + SEO fallback), reduced-motion handling.
- Progress store: add/remove completion, versioned localStorage, export/import,
  cross-tab sync via `storage` event.
- `/progress`: overall distance travelled, per-roadmap routes, completed list,
  export/import/reset.

**Gate:** E2E: mark 3 topics complete → reload → progress persists → graph and
dashboard agree. Keyboard-only traversal works. No layout shift when toggling.
Graph interaction budget ≤100 ms on a throttled 4× CPU profile. Visual check
confirms the map reads as StackPath, not as a roadmap.sh clone. Verified
2026-11-25: 3-stop persistence E2E passes; arrow-key traversal and Escape pass;
interactions 5.5–7.9 ms at 4× CPU throttle; 50 tests; 0 console errors and no
overflow at 390/768/1440. Details: [`phase-4-report.md`](./phase-4-report.md).

### Phase 5 — Search — ✅ complete

**Goal:** find any roadmap, topic or resource in one query.

- Index generation (Pagefind on prerendered HTML; Fuse.js fallback from JSON).
- `/search`: debounced query, type filters, highlighted matches, breadcrumbs,
  recent searches, empty/no-results states.
- Command-menu shortcut (`Cmd/Ctrl+K`) opening the same search.
- Exclude `outline` topics without content from results, but keep roadmap hits.

**Gate:** search finds a known topic by title and a known resource by domain;
no console errors; index size budget ≤2 MB gzip; works offline after first load
(static index). Verified 2026-11-25: `HTML5` finds the known topic with 2
highlights and a full breadcrumb; `developer.mozilla.org` finds resources;
index 30 KB gzip; 0 console errors and no overflow at 390/768/1440; 56 tests.
Details: [`phase-5-report.md`](./phase-5-report.md).

### Phase 6 — SEO, performance, accessibility hardening — ✅ complete

**Goal:** production quality, not just working.

- Prerender all 157 public routes; per-page title/description/OG/Twitter meta and
  canonicals from build-time `VITE_SITE_URL` / `SITE_URL` (default
  `https://stackpath.pages.dev`), never the request origin.
- OG images per roadmap (13 PNGs at 1200×630), `sitemap.xml`, `robots.txt`,
  `_headers`, and JSON-LD (`WebSite`, `ItemList`, `Course`, `BreadcrumbList`,
  `WebPage`).
- Performance: generated index carries topic/resource counts; catalog pages and
  the shell import only the lightweight index/report, full roadmap JSON is
  isolated to roadmap/topic/search/progress; self-hosted preloaded fonts;
  favicons and `routeDiscovery: { mode: 'initial' }` for static hosting.
- Accessibility: axe clean, skip-link-first focus order, contrast AA, `aria-live`
  progress chip, reduced-motion rule, 200% zoom-equivalent layout, accessible
  zoom label that includes its visible percentage.
- `tools/check-site.mjs` enforces page count, sitemap parity, meta/JSON-LD,
  favicons, assets, internal links and the initial JS budget. CI wiring is
  Phase 7.

**Gate:** Lighthouse 100/100/100/100 on `/`, `/roadmaps/frontend`, one topic and
the search deep link; axe 0 violations; 0 console errors; no overflow at
390 / 720 / 1440; 138.9 KiB initial JS (budget ≤150 KiB); LCP 0.9 s and CLS ≤0.008.
Verified 2026-11-25: `lint`, `typecheck`, 59 tests, 98.45% line coverage, 171
i18n keys, `content:check`, `site:check` and the progress/search E2E all pass.
Details: [`phase-6-report.md`](./phase-6-report.md).

### Phase 7 — Tests, CI, deployment readiness — ✅ complete (local)

**Goal:** every push is verifiable; every branch can have a preview.

- Existing Vitest coverage thresholds enforced in `vitest.config.ts`: all parser
  files ≥90% lines, 100% functions; measured 98.45% lines / 88.01% branches /
  100% functions overall.
- `tools/e2e-check.mjs` (CDP harness, no Playwright dependency) covers
  discovery, skip-link order, graph traversal, progress persistence, import,
  search deep link, 390 px overflow and custom 404. `pnpm e2e` passes 15/15
  checks with 0 console errors.
- CI workflow: install → lint → typecheck → i18n → content:check → coverage →
  build → site:check → E2E → Lighthouse CI on four routes. Weekly external link
  checking stays in the existing `link-checker.yml`.
- `/404` prerendered and copied to `404.html`; OG generation finds Chrome on
  Linux; `routes` need no `_redirects` because every public route is prerendered.
- Manual-only Cloudflare Pages deploy workflow, `lighthouserc.json` and a
  release/rollback checklist.

**Gate:** all local commands pass and workflow files parse. CI execution on
GitHub, preview review at 3 widths and an actual deploy require explicit
approval and credentials; see [`phase-7-report.md`](./phase-7-report.md).

### Phase 8 — Content QA, link sweep, launch — ✅ complete (local)

**Goal:** no embarrassing content or dead links on day one.

- Content report: 12 roadmaps, 0 issues; `pnpm content:links` audits all 1,584
  generated resource links across 215 domains for HTTPS and valid hosts. Live
  HTTP status stays in the existing weekly `markdown-link-check` workflow.
- Copy pass: singular search-result label (`1 result`); all 172 keys used, no
  lorem or mixed state terminology.
- README section for StackPath, launch note, release/rollback checklist and
  final screenshots at 390 / 768 / 1440.

**Gate:** all `brief.md` acceptance criteria met locally; 18 final screenshots
delivered; next-step proposal in [`phase-8-report.md`](./phase-8-report.md) and
[`launch-note.md`](./launch-note.md). CI execution, preview review and deploy
still require explicit approval and credentials.

---

## Testing strategy

| Layer | Tool | Scope |
|---|---|---|
| Unit | Vitest | parser, classifier, validation, layout, progress store, i18n keys |
| Component | Vitest + Testing Library | graph node, topic card, progress ring, filters |
| Content | `content:check` + Zod | all 12 roadmaps, every generated file |
| E2E | Playwright | discovery, graph, topic, progress, search, import/export, keyboard, mobile |
| Visual | Playwright screenshots | 390 / 768 / 1440 for home, roadmap, topic, progress |
| Performance | Lighthouse CI | 3 key routes, mobile preset |
| Links | existing `markdown-link-check` + built-output crawl | source and generated pages |

---

## Responsive behaviour

| Breakpoint | Home | Roadmaps index | Graph | Topic |
|---|---|---|---|---|
| 390 | single column, sheet nav | 1 card/row | vertical groups, horizontal snap, list view default | stacked, sticky action bar |
| 768 | 2 columns | 2 cards/row | 2 columns, zoom controls | 2-column resources |
| 1440 | 3 columns, max 1200 | 3 cards/row | 3-column canvas, side rail | content + right rail |

---

## Risks & mitigations

| Risk | Mitigation |
|---|---|
| Content drift | Markdown is the only source; `content:check` fails CI on unregenerated output |
| Scope creep | v1 cut fixed in `brief.md`; deferred features have data-model hooks only |
| Stale links / copyright | scheduled link checker + launch sweep; never host PDFs, link only |
| Mobile graph jank | deterministic layout, no canvas/React Flow, list view fallback, lazy load |
| SEO duplication | unique summaries enforced, canonical URLs, no index for empty outline topics |
| Parser fragility | fixture-driven tests for all three resource formats + missing folders |
| i18n drift | lint rule forbids literal JSX text; keys only in `en.json` |

---

## Open questions

None blocking. Deferred decisions with defaults:

- **Custom domain** — configured outside the repo; plan assumes `stackpath.dev`
  placeholder only in copy, never hardcoded in code.
- **Search backend** — Pagefind first, Fuse.js fallback (phase 5).
- **Analytics** — not in v1; if added later, privacy-first and disclosed.
- **Accounts** — phase 2 product; contracts sketched in `NOTES-FOR-BACKEND.md`.

---

## Definition of done (v1)

- All phases 0–8 complete and gated.
- `brief.md` acceptance criteria satisfied.
- Deployed preview/production URL + screenshots at 390/768/1440 — local
  screenshots delivered; live URL pending explicit deploy approval.
- CI green: lint, types, unit, content, E2E, Lighthouse, links.
- `en.json` is the only locale file; no hardcoded UI text.
- Next-step proposal: accounts/sync, best-practice tracks, question bank, more
  full graphs.

# Brief — StackPath (a roadmap.sh-class learning platform with its own design)

| | |
|---|---|
| **Branch** | `feature/roadmap-platform` |
| **Slug** | `roadmap-platform` |
| **Module** | New web app + content pipeline inside the existing roadmap repo |
| **Ticket** | None (self-initiated product work) |
| **Date** | 2026-11-25 |
| **Status** | Complete locally — Phases 0–8; awaiting commit/push/deploy approval |

---

## Five questions

Answered by the user on 2026-11-25.

1. **Who will use it?**
   Self-taught devs & students, career switchers, maintainers & contributors, and recruiters/hiring teams (the site doubles as a portfolio).
2. **What problem is being solved?**
   The repo has ~400 linear READMEs that are hard to navigate. A visual, clickable roadmap with per-topic pages and saved progress makes the content usable as a learning path instead of a resource dump.
3. **How is success measured?**
   Learners can pick a path, open topics, mark progress and return to it saved; Lighthouse ≥95 and fast on mid-range mobile; indexable roadmap/topic URLs; a content schema that makes contributor PRs easy.
4. **What could go wrong?**
   Content drift between READMEs and the site; scope creep (auth, AI, teams, courses); stale links and copyrighted PDFs; graph jank on low-end phones; SEO duplicate content on generated pages.
5. **What to share when finished?**
   Runnable site + screenshots at mobile/tablet/desktop, `brief.md` + `plan.md`, phased implementation after the plan, and a next-step proposal.

---

## Source

**No Figma file was provided.** Visual direction is defined in this brief
("Design direction" below). If a Figma file is introduced later, the MCP source
must be confirmed first (local `figma-dev` at `http://127.0.0.1:3845/mcp` vs the
remote connector) before any design fetch.

**Research sources (verified 2026-11-25):**

- `https://github.com/nilbuild/developer-roadmap` — content repo; structure is
  `roadmaps/<roadmap-slug>/content/<topic-slug>@<node-id>.md`, plus `scripts/`
  sync tooling. The website itself is closed source.
- `https://roadmap.sh/frontend` production bundles — Remix/React Router + Vite,
  React, TanStack Query, Radix UI primitives, Tailwind, JWT auth, served via
  CloudFront/nginx. Hosting/CDN model informs the deployment decision.
- `https://roadmap.sh` feature set — interactive roadmaps, best practices,
  question banks, get-started path picker, progress, courses, teams, AI.
- This repository audit (2026-11-25): 12 domain folders, ~400 Markdown files,
  ~1,800 links, inconsistent resource formats (bullet lists, tables,
  `**Link:**` blocks), 15 folders without a README.

---

## Problem / Goal

**Problem.** The content is valuable but only consumable as a GitHub file tree.
There is no visual progression, no per-topic page, no search, no way to resume
where you stopped, and no product surface to show the work.

**Goal.** Ship a production-grade, roadmap.sh-class site over the existing
content: pick a path → explore an interactive graph → read a topic → mark it
done → come back later with progress intact. One source of truth (the
Markdown), one schema, one deploy.

---

## Product decisions

Decided by the user on 2026-11-25 (these override any earlier assumption):

| Decision | Choice |
|---|---|
| Brand | **StackPath** — short, brandable, grows beyond full-stack content |
| Stack | React Router v7 (framework mode) + Vite + TypeScript + Tailwind + shadcn/ui |
| App location | `apps/web` + `packages/content` (pnpm workspace) |
| Deployment | Cloudflare Pages (preview per branch, CDN + edge) |
| v1 content breadth | 3 flagship roadmaps fully modelled (Frontend, Backend, DevOps) + generated index for all 12 domains |
| Progress | Local-first (localStorage, export/import); no accounts in v1 |
| Graph | Custom deterministic SVG/HTML graph (no React Flow) |
| Content model | Markdown stays the source of truth; a build-time parser emits typed roadmap JSON |
| i18n | Yes — all UI text through keys, one `en.json` only |

Non-negotiable constraints carried from the repo's global rules:

- Tailwind native scale only — no arbitrary `[px]` values.
- No hardcoded user-facing text; everything in `en.json`.
- shadcn/ui components, responsive at 390 / 768 / 1440.
- Each phase is production-ready (tests, types, lint, browser check) before the next.
- No push/merge without explicit confirmation.

---

## Design direction

**roadmap.sh is a reference for function, not for form.** We deliberately do
not copy its look (dark slate canvas, indigo pills, dense neon graph). StackPath
gets its own identity so the site reads as a distinct product, not a clone.

### Concept — "The Field Atlas"

Each roadmap is treated as a hand-drawn expedition map printed in a field guide.
Warm paper, ink rules, numbered map markers, one signal colour. Progress is a
route being drawn across the map, not a percentage in a dashboard.

This gives three things a generic dev-tool UI cannot: it is memorable, it makes
sequence feel physical, and it stays legible at low contrast and on cheap
screens because it relies on type and rules rather than glow and gradients.

**Difference from roadmap.sh at a glance**

| | roadmap.sh | StackPath |
|---|---|---|
| Default theme | Dark slate | Warm paper (light); "blueprint" dark variant |
| Accent | Indigo / purple | Vermillion `#C8452D` |
| Headings | Sans, compact | Serif display, generous leading |
| Nodes | Rounded pills, dense | Numbered cards with an ink left rule |
| Progress | Ring / bar | A route line drawn across the map |
| Texture | None | Topographic contour motif at 3% opacity |
| Density | High, dashboard-like | Editorial, more air, fewer elements per row |

### Tokens

Light ("paper") is the default; dark ("blueprint") is a full second theme, not
an inverted afterthought.

| Token | Paper (default) | Blueprint (dark) | Use |
|---|---|---|---|
| `bg` | `#F7F4EC` | `#101317` | page background |
| `surface` | `#FFFDF8` | `#171B21` | cards, panels |
| `surface-raised` | `#F1ECE0` | `#1E242C` | hover, popovers |
| `border` | `#DCD5C6` | `#2A303A` | hairlines, node outlines |
| `text` | `#16150F` | `#EDEFF2` | primary text (ink) |
| `text-muted` | `#6B6656` | `#9AA3AF` | secondary text |
| `accent` | `#C8452D` | `#FF6B4A` | primary CTA, active node |
| `success` | `#2F6B4F` | `#58C08A` | completed nodes, route |
| `warning` | `#B07A1E` | `#D9A441` | outline / coming-soon |

Domain tints (muted earth tones, never neon): clay, moss, ochre, slate, plum,
sand. One tint per domain, used only on the domain badge and graph group label.

**Type**

- Display: **Instrument Serif** — h1, h2, roadmap titles. Sentence case.
- UI: **Geist Sans** — body, buttons, labels.
- Data: **Geist Mono** — slugs, node numbers, counts, breadcrumbs.
- Scale: 12 / 14 / 16 / 18 / 22 / 30 / 44. Line-height 1.6 body, 1.1 display.
- **Radii:** 4 (chips), 8 (cards), 2 (rules). Squared, not pill-shaped.
- **Spacing:** 4pt scale only; section rhythm 64/96/128.
- **Motion:** 120–200 ms ease-out. Route line draws via `stroke-dashoffset`;
  everything disabled under `prefers-reduced-motion`.

**Layout:** max-width 1160px, 12-column grid, 64px header with a single bottom
hairline (no shadow, no blur). Asymmetric hero: copy in 7 columns, map preview
in 5. Graph canvas is 3 columns on desktop, one column with horizontal group
snap on mobile.

### Signature elements (the identity)

1. **Contour motif** — a topographic SVG pattern at 3% opacity behind the hero
   and graph only. Never behind body text.
2. **Numbered markers** — every node carries a mono index (`01`, `02`) in a
   notched square, like a map legend.
3. **Ink left rule** — cards have a 2px ink rule on the left edge; on hover it
   turns vermillion and the card lifts 2px. No drop shadows above 8% opacity.
4. **Route progress** — completed edges are solid vermillion, remaining edges
   are dotted ink. The map literally shows how far you have travelled.
5. **Field-notes rail** — topic pages get a margin column with small-caps labels
   (LEVEL / TIME / PREREQS / RESOURCES), like a guidebook page.

### Anti-slop rules (enforced in review)

- No purple/indigo gradient hero, no glassmorphism, no floating orbs, no
  animated gradient meshes, no 3D stock illustrations.
- No emoji as UI icons; emoji stay in content only.
- One accent per viewport; accent reserved for action and active state.
- No centred-everything layouts; no pill-shaped everything; no shadow-heavy cards.
- Sentence-case headings, never Title Case Every Word.
- Contrast AA verified in both themes; focus ring 2px ink with 2px offset.

**References (attitude, not copying):** field guides and transit maps for the
marker/route language; editorial serif pairings for type; shadcn/ui for
component behaviour only — surfaces, radii and colour are StackPath's own.

### Locked page conventions

These came out of reviewing the generated sample and are binding on every
screen. They exist to stop the page showing three different answers to "how
many topics are there?".

**No phases versus topics ambiguity.** A roadmap has 3 levels (Foundations /
Core / Production); each level contains topic nodes. There is no separate
"phase" entity. The map, the itinerary and the meta line all render the *same*
node set, numbered `01…N` with no gaps.

**Every number is computed.** Meta line: `<level> · <duration> · <N> topics ·
<M> levels`. Header chip: `<done> of <N> · <percent>%`. No hardcoded percentage.

**Unified state colours:**

| State | Badge | Left rule | Map node | Status label |
|---|---|---|---|---|
| Completed | `#2F6B4F` filled | `#2F6B4F` | vermillion fill | green check |
| In progress | vermillion filled | vermillion | peach + vermillion border | `#A83A22` hollow ring |
| Not started | ink filled | ink | white + ink outline | muted hollow circle |

**Map layout:** serpentine, never a single straight line. Groups are columns;
order runs down each column then across to the next. Every node is visible and
numbered exactly once. Completed edges solid vermillion, current edge vermillion
up to the node, future edges dotted ink. A three-item legend sits under the map:
solid = done, ring = current, dotted = ahead.

**Field Notes** contains only `PREREQS`, `RESOURCES`, `ABOUT` and the primary
CTA. `LEVEL` and `TIME` stay in the meta line and are not repeated.

**Outline badges** come from generated `status`: only `frontend`, `backend`,
`devops` are `full`; every other roadmap shows `OUTLINE`. Badge position is
fixed — directly after the roadmap name, never under it.

---

## Screen-by-screen

### 1. Home `/`

- Sticky header: logo, Roadmaps, Search, Progress, computed progress chip, theme
  toggle, GitHub link.
- Hero: "Pick a path. Track it. Ship it." + primary CTA "Browse roadmaps".
- **Path picker** (3 questions: goal, experience, weekly time) → recommends one
  of the 3 flagship roadmaps; purely client-side, no account.
- Featured roadmaps (3 cards with node count, estimated weeks, progress ring).
- All paths grid (12 domains; non-flagship cards show "Outline" badge and link
  to the repo README until a full graph exists).
- Stats strip computed from generated content (paths, topics, resources).
- "How it works" 3 steps, footer with license/contribute links.

States: skeleton cards while content JSON loads (static import, so only on slow
devices); empty state if a roadmap fails schema validation (build should fail
first).

### 2. All roadmaps `/roadmaps`

- Search input (client filter), level chips (Beginner/Intermediate/Advanced),
  domain chips.
- Cards: title, description, level, topic count, estimated weeks, progress ring,
  Full/Outline badge.
- Sort: recommended, A–Z, shortest first.
- Empty state for no filter matches.

### 3. Roadmap graph `/roadmaps/:slug`

- Header: breadcrumb, title, description, computed meta line, computed progress
  chip, "Start here".
- **Graph canvas**: serpentine layout — three group columns, nodes running down
  each column. Nodes are real `<a>` elements; SVG edges sit behind them. States
  follow the locked state table. Click navigates to the topic page; hover/focus
  shows a preview card.
- Controls: zoom in/out/fit, three-item legend, "list view" toggle (accessible
  fallback).
- Itinerary list below the graph renders the **same nodes with the same
  numbering** as the map; it is not a truncated preview. This list is also the
  SEO and screen-reader path through the roadmap.
- Related roadmaps (same domain or next level).
- Outline roadmaps (`mobile`, `data-science`, …) render the generated topic list
  and a "Help build this graph" CTA instead of the canvas.

States: loading (static, rare), error boundary with retry, reduced-motion
(no animated edges), keyboard navigation (arrow keys between nodes, Enter opens).

### 4. Topic detail `/roadmaps/:slug/:topicSlug`

- Breadcrumb, level badge, title, 1–2 sentence summary.
- "What you'll learn" outcomes list.
- Content body rendered from the source Markdown (sanitised).
- Resources grouped by type: Docs, Videos, Books, Courses, Practice, Tools.
  Each row: title, provider, free/paid, external-link icon, `rel="noopener"`.
- Sticky action bar: Mark complete / Mark incomplete, copy link, "Edit on GitHub".
- Prev/next topic navigation within the roadmap.
- Right rail (desktop): progress ring, prerequisites, related topics.
- Missing content state: summary + resources only.

### 5. Search `/search`

- Query input with debounce, type filters (roadmap, topic, resource), results
  with highlighted matches and breadcrumbs.
- Recent searches (localStorage), empty query state, no-results state with
  suggestions.

### 6. Progress `/progress`

- Overall completion %, per-roadmap bars, completed topic list with timestamps.
- Export JSON / Import JSON / Reset (confirmation dialog).
- Explainer that progress is stored in this browser only (v1).

### 7. About `/about`, Contribute `/contribute`

- Static pages rendered from existing repo docs (CONTRIBUTING.md) with the same
  layout and typography.

### 8. Not found `/404`

- Friendly message, links to roadmaps and search.

**Cross-cutting states:** loading skeletons, error boundaries per route,
offline banner (progress still works), focus-visible rings everywhere,
`aria-live` for progress changes.

---

## Content model

Generated at build time from the existing Markdown; validated with Zod.

```
Roadmap {
  slug, title, description, level, estimatedWeeks, status: 'full' | 'outline',
  icon, accent, groups: Group[], nodes: TopicNode[], edges: Edge[]
}
Group   { id, title, description?, order }
TopicNode {
  id, slug, title, summary, groupId, order, optional,
  outcomes: string[], prerequisites: string[],
  resources: Resource[], content?: string (sanitised HTML)
}
Resource { type: 'doc'|'video'|'book'|'course'|'practice'|'tool',
           title, url, provider?, free?, minutes? }
Edge     { from, to, kind: 'prereq' | 'next' }
```

Canonical roadmap slugs:

| Folder | Slug | v1 status |
|---|---|---|
| `01-Frontend-Development` | `frontend` | full |
| `02-Backend-Development` | `backend` | full |
| `03-Mobile-Development` | `mobile` | outline |
| `04-DevOps-Cloud` | `devops` | full |
| `05-Data-Science` | `data-science` | outline |
| `06-AI-Machine-Learning` | `ai-ml` | outline |
| `07-Database-Storage` | `databases` | outline |
| `08-Cybersecurity` | `cyber-security` | outline |
| `09-Game-Development` | `game-development` | outline |
| `10-Blockchain-Web3` | `blockchain` | outline |
| `11-Interview-Preparation` | `interview-prep` | outline |
| `12-Tools-Setup` | `tools` | outline |

Extraction rules:

1. Domain `README.md` → roadmap title, description, level table, group hints.
2. Level `README.md` (`01-Beginner`, `02-Intermediate`, `03-Advanced`) →
   groups + topics from curriculum headings.
3. Topic `README.md` → topic summary, outcomes, content, resources.
4. `Books|Videos|Projects|Exercises/README.md` → resource collections attached
   to the nearest topic/level, typed by URL heuristics.
5. Flagship overrides (`packages/content/overrides/*.ts`) supply graph edges,
   group order, featured topics and hand-written summaries.
6. Deduplicate resources by normalised URL; drop `http://`, anchors and
   `mailto:`.

---

## In scope (v1)

- pnpm monorepo: `apps/web`, `packages/content`, `packages/ui`.
- Content pipeline + schema + CI drift check for all 12 domains.
- Full graphs for `frontend`, `backend`, `devops`; outline pages for the rest.
- Home, all roadmaps, graph, topic, search, progress, about, contribute, 404.
- Local-first progress with export/import.
- One `en.json`; dark/light theme; responsive 390/768/1440.
- SEO: prerendered pages, canonical, sitemap, robots, JSON-LD, OG images.
- Accessibility: WCAG 2.2 AA, keyboard graph navigation, reduced motion.
- Tests: unit, component, E2E, content validation, Lighthouse CI.
- Cloudflare Pages deployment with previews.

## Out of scope (v1)

- Accounts, cross-device sync, database, API server.
- AI tutor/chat, courses, teams, sponsorships.
- Best-practice tracks and question banks (data model hooks only).
- User-generated roadmaps/editor.
- Additional locales (i18n keys only, no second locale file).
- Hosting or linking copyrighted PDFs (existing policy).

---

## Design inconsistencies found in the repo

- Resource formats vary: bullet lists, Markdown tables, and `**Link:**` blocks
  all appear, sometimes in the same file → parser must handle all three.
- Heading levels are inconsistent across domains (`##` vs `###` for topics).
- Level READMEs in some domains link to `Books/Videos/Projects` folders that do
  not exist (cleaned on `chore/remove-dead-links`; parser must tolerate gaps).
- 15 folders have no README, violating the repo's own CONTRIBUTING rule.
- Domain numbering (`01-`…`12-`) is not URL-friendly → canonical slug map above.
- Emoji-prefixed headings produce leading-hyphen anchors; the site must not
  depend on GitHub anchor behaviour.

---

## Acceptance criteria

1. `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`, `pnpm content:check`
   pass on CI.
2. All 12 domains appear in `/roadmaps`; `frontend`, `backend`, `devops` render
   a graph with **≥10 nodes and ≥40 unique resources each**, every node with a
   summary and at least one resource or content block. Map, itinerary, meta and
   progress chip all report the same counts.
3. Clicking any node opens its topic page; marking complete updates the graph,
   progress ring and `/progress`, and survives a reload.
4. Search returns matching roadmaps, topics and resources with no console errors.
5. Lighthouse (mobile) ≥95 Performance, ≥95 Accessibility, ≥95 Best Practices,
   ≥95 SEO on `/`, `/roadmaps/frontend`, one topic page.
6. Zero broken internal links; zero `console.error` in E2E runs.
7. Graph is fully keyboard operable; reduced-motion removes edge animation.
8. No hardcoded UI strings; `en.json` is the only locale file.
9. Preview deployment URL on Cloudflare Pages, with screenshots at 390/768/1440.

---

## Conventions to follow

- shadcn/ui for primitives; compose, don't fork.
- Tailwind native scale only (no arbitrary px); tokens via CSS variables.
- Route modules in `apps/web/app/routes`, feature components in
  `apps/web/app/features/<feature>`, shared UI in `packages/ui`.
- Zod schemas are the contract between content and app.
- Tests live next to code (`*.test.ts[x]`) plus `apps/web/e2e`.
- Commit format: `{type}: {branch-slug}` with a numbered body; amend per branch;
  never push/merge without explicit confirmation.
- Docs live in `docs/plans/roadmap-platform/` and stay local unless asked.

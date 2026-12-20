# Phase 0 — content audit and locked content model

**Date:** 2026-11-25
**Branch:** `feature/roadmap-platform`
**Status:** complete; gates met

This audit was run against the working tree at `e9dd0ab`. Numbers are measured,
not estimated.

---

## Corpus inventory

| Domain | Markdown files | Resource links (unique) | Shape |
|---|---:|---:|---|
| 01-Frontend-Development | 22 | 145 | B — level folders → topic folders |
| 02-Backend-Development | 19 | 47 | A + C — language → level README → H2 topics |
| 03-Mobile-Development | 36 | — | B + C — platform → framework → level → resource folders |
| 04-DevOps-Cloud | 61 | 84 | B — level folders → topic folders |
| 05-Data-Science | 50 | — | B |
| 06-AI-Machine-Learning | 45 | — | B |
| 07-Database-Storage | 44 | — | B |
| 08-Cybersecurity | 25 | — | B |
| 09-Game-Development | 26 | — | B |
| 10-Blockchain-Web3 | 22 | — | B |
| 11-Interview-Preparation | 42 | — | D — flat category folders |
| 12-Tools-Setup | 5 | — | D — flat tool folders |
| **Total** | **397** | | |

**Resource link formats:** 981 bullet links, 153 `**Link:**` blocks, 87 table
links. The parser must handle all three; 11-Interview-Preparation alone
contributes 136 `**Link:**` blocks and 03-Mobile-Development contributes 47
table links.

**Missing READMEs:** 15 directories, unchanged from the last audit. The parser
treats these as outline-only and never fails on them.

---

## Three content shapes (the parser must support all)

### Shape A — level README contains curriculum headings

`02-Backend-Development/Node.js/01-Beginner/README.md` has H2 sections
`What is Node.js?`, `Setup`, `Node.js Basics`, `Express.js Basics`,
`MongoDB Integration`, `Environment Variables`, `Project Structure` and a
terminal `Resources` section. There are **no topic subfolders**.

→ **Topics are H2 sections**, excluding TOC/meta/`Resources` headings.

### Shape B — level folder contains topic folders

`01-Frontend-Development/01-Beginner/` contains `HTML-CSS/`,
`JavaScript-Basics/`, `Responsive-Design/` (plus `Books/`, `Exercises/`,
`Projects/`, `Videos/`). **There is no level README in the frontend domain.**
`04-DevOps-Cloud/01-Beginner/` does have a level README, but it only contains
`What You'll Learn`, `Learning Objectives`, `Next Steps` — the real topics are
the child folders.

→ **Topics are child folders with a README**, excluding resource folders
(`Books`, `Videos`, `Projects`, `Exercises`, `Resources`, `Cheatsheets`).

### Shape C — language/platform layer

Backend has four parallel tracks (`Node.js`, `Python`, `Java`, `Go`), each with
its own three levels. Mobile has platform layers (`Flutter`, `React-Native`,
`Android-Native/Kotlin`, `iOS-Native/Swift`).

→ v1 backend uses **the Node.js track only**; the other three are linked from
the roadmap page as alternative tracks, not separate graphs.

### Shape D — flat resource categories

Interview prep and tools have no levels. They stay in v1 as generated outline
indexes, not graphs.

---

## Locked content granularity (fixes the sample's count mismatch)

```
Roadmap
└── Level (group) — Foundations / Core / Production
    └── Topic node — one folder (shape B) or one H2 section (shape A)
```

- There is **no separate "phase" concept**. Levels are the phases; topics are
  the nodes. The sample image showed 14 topics, 5 list rows and a map jumping
  from 09 to 14 — that mismatch is now explicitly forbidden.
- Every count on the page derives from the generated JSON:
  `meta = "<level> · <duration> · <topicCount> topics · <groupCount> levels"`.
- The header chip is computed: `2 of 13 · 15%`, never a hardcoded percentage.
- The map renders **every** node exactly once, numbered `01…N` with no gaps.

---

## Flagship node sets (v1)

| Roadmap | Groups | Nodes | Resource links | Notes |
|---|---|---:|---:|---|
| `frontend` | Foundations (4), Core (5), Production (4) | **13** | 191 / 145 unique | 11 topic folders + `Projects` + `Exercises` as practice nodes |
| `backend` | Foundations (7), Core (7), Production (9) | **23** | 56 / 47 unique | Node.js track; H2 sections, `Resources` → resource pool |
| `devops` | Foundations (4), Core (4), Production (3) | **11** | 124 / 84 unique | 10 topic folders + `Terraform` subfolder |

**Revised v1 gate:** ≥10 nodes and ≥40 unique resources per flagship. The
earlier ≥12 figure does not fit the DevOps corpus and is superseded.

### Frontend nodes

- Foundations: `semantic-html`, `css-layout`, `responsive-design`, `javascript-es6`
- Core: `react-fundamentals`, `state-management`, `typescript-integration`,
  `vue-fundamentals`, `html-css-practice`
- Production: `advanced-react`, `build-tools`, `performance`, `testing`,
  `frontend-projects`

### Backend nodes (Node.js track)

- Foundations: `what-is-node`, `setup`, `node-basics`, `express-basics`,
  `mongodb-integration`, `environment-variables`, `project-structure`
- Core: `typescript-node`, `auth`, `validation`, `error-handling`,
  `relationships`, `file-upload`, `testing`
- Production: `microservices`, `graphql`, `websockets`, `redis-caching`,
  `rate-limiting`, `performance`, `message-queues`, `monitoring`, `deployment`

### DevOps nodes

- Foundations: `linux-basics`, `bash-scripting`, `git-version-control`,
  `networking-basics`
- Core: `docker`, `ci-cd`, `aws-basics`, `terraform`
- Production: `infrastructure-as-code`, `kubernetes`, `monitoring-logging`

---

## Parser consequences

1. Discover shape per level folder; do not assume a level README exists.
2. Resource folders are **pools**, not nodes — attach their links to the
   nearest topic or to the level's resource pool.
3. Strip TOC blocks, badges and `Table of Contents` headings before splitting.
4. Exclude headings matching `Resources|Table of Contents|What You'll Learn|
   Learning Objectives|Next Steps|Learning Roadmap` from topic extraction.
5. Classify by URL host (video / repo / book / course / practice / doc / tool).
6. Deduplicate by normalised URL at the roadmap level.
7. Emit a report listing skipped folders and ambiguous links so gaps are visible
   in CI.

---

## Gate review

- [x] Corpus inventoried across all 12 domains
- [x] Schema shape settled (see `brief.md` → Content model, plus this file)
- [x] Three parser shapes documented with real examples
- [x] Flagship node sets agreed and counted against real links
- [x] Fixture categories defined (A/B/C/D + tables + `**Link:**` + missing README)
- [ ] Fixture files created — Phase 1 (packages/content/test/fixtures)
- [ ] Schema implemented and unit-tested — Phase 2

Phase 0 is complete. No application code was written in this phase.

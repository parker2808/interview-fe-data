# Graph Report - interview-fe-data  (2026-12-06)

## Corpus Check
- 210 files · ~836,797 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 5, .css 1)

## Summary
- 939 nodes · 1254 edges · 70 communities (55 shown, 15 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 41 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `dbf002c3`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- check-plan.mjs
- check-practice.mjs
- check-content.mjs
- audit-vi.mjs
- sync-plan-index.mjs
- sync-kb-index.mjs
- steps
- sync-practice-index.mjs
- steps
- steps
- stats
- package.json
- context-check.sh
- 5. Practice step: `practice/steps/p01.json`
- 3.1 Knowledge base (22 docs, 192 topics)
- 30-day study plan: concise redesign
- 1. Main readability problems
- 1. Learning roadmap
- properties
- books-ci.yml
- PROJECT_CONTEXT — `<private-content-repo>`
- RedisCacheService
- app.module.ts
- Agent rules — interview-fe-data
- interview-fe-data
- CHANGELOG_ARCHIVE.md
- Vietnamese (vi) style guide
- portfolio-design-system.md
- portfolio-design-system.vi.md
- notification.processor.ts
- backend-next/package.json
- import-fde-sources.py
- compilerOptions
- NotificationProcessor
- check-fde.mjs
- Backend operations continuation
- Content validate
- books.e2e.test.ts
- BooksController
- 2. Target format
- 3. Revised 30-day outline
- Bilingual content
- Backend learning path from frontend
- Plan rewrite
- docs/README.md
- Nest books operations lab (chapters 9–12)
- tsconfig.build.json
- nest-cli.json
- EditorGuard
- redis-outage.sh
- Content PR context
- 2026-11-15-fde-plan.md
- modules-index.schema.json
- CI and local gates
- bilingual-content/SKILL.md
- Context and CI
- vi rewrite plan
- items
- Documentation index
- testScore
- archivedAt
- date
- lastOpenedAt
- purgeAfter
- organizationAlias
- summary
- title
- Archived modules in the private data tree

## God Nodes (most connected - your core abstractions)
1. `main()` - 28 edges
2. `3.1 Knowledge base (22 docs, 192 topics)` - 23 edges
3. `1. Main readability problems` - 19 edges
4. `RedisCacheService` - 16 edges
5. `3.2 Q&A (142 items, 13 groups)` - 14 edges
6. `validateModules()` - 13 edges
7. `compilerOptions` - 12 edges
8. `fail()` - 12 edges
9. `PROJECT_CONTEXT — `<private-content-repo>`` - 12 edges
10. `checkDayAlways()` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Checks and PRs` --references--> `main()`  [INFERRED]
  AGENTS.md → docs/examples/backend-next/src/inspect.ts
- `Safety and coordination` --references--> `main()`  [INFERRED]
  AGENTS.md → docs/examples/backend-next/src/inspect.ts
- `secret-scan.yml` --references--> `main()`  [INFERRED]
  .agents/skills/content-pr-context/references/context-and-ci.md → docs/examples/backend-next/src/inspect.ts
- `Branch and scope` --references--> `main()`  [INFERRED]
  .agents/skills/content-pr-context/SKILL.md → docs/examples/backend-next/src/inspect.ts
- `PROJECT_CONTEXT.md` --references--> `main()`  [INFERRED]
  .agents/skills/content-pr-context/SKILL.md → docs/examples/backend-next/src/inspect.ts

## Import Cycles
- None detected.

## Communities (70 total, 15 thin omitted)

### Community 0 - "check-plan.mjs"
Cohesion: 0.06
Nodes (52): args, backtickSpans(), BANNED_LABELS, charLen(), checkDayAlways(), checkDayFormat(), collectHeadings(), countBlocks() (+44 more)

### Community 1 - "check-practice.mjs"
Cohesion: 0.06
Nodes (50): args, assertLocalized(), checkBilingualSpec(), checkBudget(), checkDesignFigma(), checkDesignGallery(), checkSpecRef(), checkStep() (+42 more)

### Community 2 - "check-content.mjs"
Cohesion: 0.06
Nodes (49): addLen(), ALLOWED_ALIGN, ALLOWED_BLOCK_TYPES, ALLOWED_CALLOUT_KINDS, ALLOWED_CODE_LANGS, ALLOWED_LIST_STYLES, args, assertLocalized() (+41 more)

### Community 3 - "audit-vi.mjs"
Cohesion: 0.06
Nodes (36): allKeepOrCode(), args, asJson, avoidTerms, byCode, byFile, contentFiles(), diffRef (+28 more)

### Community 4 - "sync-plan-index.mjs"
Cohesion: 0.05
Nodes (49): mime, root, server, shot(), webpSize(), errors, archive(), editFixture() (+41 more)

### Community 5 - "sync-kb-index.mjs"
Cohesion: 0.13
Nodes (19): args, checkOnly, clipSummary(), current, docs, docsBySlug, entryFromDoc(), groups (+11 more)

### Community 6 - "steps"
Cohesion: 0.11
Nodes (18): if, runs-on, steps, BASE, HEAD, jobs, context, name (+10 more)

### Community 7 - "sync-practice-index.mjs"
Cohesion: 0.13
Nodes (14): args, byId, checkOnly, indexPath, loadStepsById(), meta, metaPath, next (+6 more)

### Community 8 - "steps"
Cohesion: 0.13
Nodes (14): jobs, validate, name, on, pull_request, push, branches, name (+6 more)

### Community 9 - "steps"
Cohesion: 0.15
Nodes (12): VERCEL_DEPLOY_HOOK_URL, jobs, vercel, name, on, push, branches, env (+4 more)

### Community 10 - "stats"
Cohesion: 0.15
Nodes (12): extraResources, generatedAt, source, stats, categories, days, docFallbacks, docs (+4 more)

### Community 11 - "package.json"
Cohesion: 0.25
Nodes (8): devDependencies, playwright-core@1.64.1, name, private, scripts, shot, type, playwright-core

### Community 13 - "5. Practice step: `practice/steps/p01.json`"
Cohesion: 0.06
Nodes (35): 1. KB topic: `knowledge-base/build-tools.json` intro section, 2. Q&A technical: `css-layout-specificity`, 3. Q&A STAR: `monorepo-strategy`, 4. Plan day: `plan/days/day-01.json`, 5. Practice step: `practice/steps/p01.json`, `algorithm.label`, `checklist[0]`, `checklist[1]` (+27 more)

### Community 14 - "3.1 Knowledge base (22 docs, 192 topics)"
Cohesion: 0.04
Nodes (49): 0. Ground truth (measured on `main` @ `ed0365e`), 2.1 Voice and depth (both KB and Q&A), 2.2 KB leaf-topic template (each H3/H4 topic that has content), 2.3 Q&A answer template, 2.4 Code example rules, 2.5 Vietnamese rules, 2.6 JSON field conventions (so the site keeps rendering), 2. Style guide and templates (+41 more)

### Community 15 - "30-day study plan: concise redesign"
Cohesion: 0.29
Nodes (7): 0. Ground truth (measured on `main` @ `77d7171`), 1. Diagnosis (why it reads long-winded), 30-day study plan: concise redesign, 4. Execution batches (one draft PR each, stacked, never merge), 5. Validation (every batch), 6. Removed lab section ids, `scripts/check-plan.mjs` spec (B0)

### Community 16 - "1. Main readability problems"
Cohesion: 0.11
Nodes (19): 1. Main readability problems, K10. Broken links and migration leftovers, K11. `index.json` drifts from the docs, K1. No plain-language explanation; topics open on an expert scenario, K2. Undefined jargon and acronyms (also applies to Q&A), K3. Telegraphic, over-packed bullets, K4. Rigid, redundant template; "key takeaways" are tangents, K5. Orphan follow-up list (+11 more)

### Community 17 - "1. Learning roadmap"
Cohesion: 0.11
Nodes (17): 0. Decisions (fixed, do not re-litigate), 1. Learning roadmap, 2.1 Layout, 2.2 Shapes, 2.3 Validation + CI, 2. Content data model (this repo), 3. App changes (interview-senior-fe), 4. Execution batches (grok-4.6) (+9 more)

### Community 18 - "properties"
Cohesion: 0.13
Nodes (15): type, type, properties, $ref, autoArchive, fixture, level, role (+7 more)

### Community 19 - "books-ci.yml"
Cohesion: 0.06
Nodes (31): runs-on, services, steps, strategy, concurrency, cancel-in-progress, group, MYSQL_ALLOW_EMPTY_PASSWORD (+23 more)

### Community 20 - "PROJECT_CONTEXT — `<private-content-repo>`"
Cohesion: 0.21
Nodes (13): Claude entry point, main(), 1. Project overview, 2. Confirmed facts, 3. Forbidden / hard rules, 4. Content rules, 5. Workflow, 6. Multi-agent coordination (+5 more)

### Community 21 - "RedisCacheService"
Cohesion: 0.16
Nodes (3): PublicBook, BooksService, RedisCacheService

### Community 22 - "app.module.ts"
Cohesion: 0.16
Nodes (10): BookInputPipe, LocalePipe, RequestWithId, store, CreateBook, createBookSchema, localeSchema, publicBookSchema (+2 more)

### Community 23 - "Agent rules — interview-fe-data"
Cohesion: 0.29
Nodes (7): Agent rules — interview-fe-data, Checks and PRs, Full decision authority, Project and content, Safety and coordination, Skills, Start and scope

### Community 24 - "interview-fe-data"
Cohesion: 0.29
Nodes (7): Agent rules, Editing, interview-fe-data, Layout, Redeploy, Start here, Validation

### Community 26 - "Vietnamese (vi) style guide"
Cohesion: 0.25
Nodes (8): 1. Tone, 2. Core rules, 3. Fixed strings (CI-enforced, do not rewrite), 4. Punctuation, 5. Preserve structure exactly, 6. Bad → good examples, 7. Self-check per string, Vietnamese (vi) style guide

### Community 30 - "notification.processor.ts"
Cohesion: 0.29
Nodes (5): bullmq@^5.0.0, @nestjs/bullmq@^11.0.0, BookJob, bullmq, @nestjs/bullmq

### Community 31 - "backend-next/package.json"
Cohesion: 0.06
Nodes (42): @nestjs/platform-express@^11.0.0, pino@^9.0.0, pino-http@^10.0.0, rxjs@^7.0.0, devDependencies, eslint@^9.0.0, @eslint/js@^9.0.0, @nestjs/cli@^11.0.0 (+34 more)

### Community 32 - "import-fde-sources.py"
Cohesion: 0.21
Nodes (6): clean(), guess_req(), local(), read_memo(), read_nodes(), speakable()

### Community 33 - "compilerOptions"
Cohesion: 0.14
Nodes (13): compilerOptions, emitDecoratorMetadata, esModuleInterop, experimentalDecorators, lib, module, moduleResolution, outDir (+5 more)

### Community 35 - "check-fde.mjs"
Cohesion: 0.18
Nodes (10): checkHeadings(), conceptHeadings, counts, errors, file, ids, interviewHeadings, requirements (+2 more)

### Community 36 - "Backend operations continuation"
Cohesion: 0.40
Nodes (5): Acceptance criteria, Backend operations continuation, Revision evidence boundaries, Scope, Verification

### Community 37 - "Content validate"
Cohesion: 0.25
Nodes (8): After edits (regenerate, then --check), CI job "Validate content" (also on push to `main`), Content validate, Pre-PR minimum (AGENTS.md), References, Script usage (from headers), Shared core skills, Vietnamese audit (report-only by default)

### Community 38 - "books.e2e.test.ts"
Cohesion: 0.14
Nodes (15): dependencies, @nestjs/common@^11.0.0, @nestjs/core@^11.0.0, nestjs-pino@^4.0.0, redis@^5.0.0, reflect-metadata@^0.2.0, zod@^4.0.0, AppModule (+7 more)

### Community 41 - "2. Target format"
Cohesion: 0.25
Nodes (8): 2.1 Principles, 2.2 Plan-tab fields, 2.3 Lab stub (keep the app from crashing), 2.4 What goes where, 2.5 Example day: Day 12 (Plan tab + empty lab), 2.6 Week meta, gaps, resources, 2.7 Effort split, 2. Target format

### Community 42 - "3. Revised 30-day outline"
Cohesion: 0.29
Nodes (7): 3. Revised 30-day outline, Final days (Days 29–30), Topic changes vs the first outline in this file, Week 1 · Design systems + UI clarity (Days 1–7), Week 2 · JS/TS + Vue/Nuxt refresh (Days 8–14), Week 3 · Performance, HTTP, optional React/Next (Days 15–21), Week 4 · System design + behavioral (Days 22–28)

### Community 43 - "Bilingual content"
Cohesion: 0.29
Nodes (7): After edits, Bilingual content, Every user-facing string, Large files, References, Shared core skills, Style references (read headings first)

### Community 44 - "Backend learning path from frontend"
Cohesion: 0.33
Nodes (6): Acceptance criteria, Backend learning path from frontend, Plan and verification, Revision after Parker's review (2026-11-10), Scope, Source boundaries

### Community 45 - "Plan rewrite"
Cohesion: 0.14
Nodes (10): check-plan.mjs, Plan files, plans/study-plan-30d-redesign.md, sync-plan-index.mjs, App coordination, File contract, Plan rewrite, References (+2 more)

### Community 46 - "docs/README.md"
Cohesion: 0.19
Nodes (5): Agent rules have moved, Lessons, FDE interview module: content contract, Contract, Module index plan

### Community 47 - "Nest books operations lab (chapters 9–12)"
Cohesion: 0.50
Nodes (3): Nest books operations lab (chapters 9–12), Review-only quality gate, Run in a disposable copy

### Community 48 - "tsconfig.build.json"
Cohesion: 0.50
Nodes (3): exclude, extends, ./tsconfig.json

### Community 52 - "Content PR context"
Cohesion: 0.29
Nodes (7): Before opening, Branch and scope, Content PR context, Paired app PR, PROJECT_CONTEXT.md, References, Report to Parker

### Community 54 - "modules-index.schema.json"
Cohesion: 0.22
Nodes (8): type, properties, modules, version, required, $schema, type, const

### Community 55 - "CI and local gates"
Cohesion: 0.29
Nodes (5): check-content.mjs, CI and local gates, Module pipeline, validate.mjs, Workflows (names only)

### Community 56 - "bilingual-content/SKILL.md"
Cohesion: 0.32
Nodes (3): audit-vi.mjs, Glossary and VI audit, plans/vi-glossary.json

### Community 57 - "Context and CI"
Cohesion: 0.33
Nodes (4): Context and CI, context-check.sh, Non-exempt examples, secret-scan.yml

### Community 58 - "vi rewrite plan"
Cohesion: 0.29
Nodes (7): 1. Inventory, 2. Heuristic audit script (spec), 3. Batches (30, for grok-4.6), 4. Validation checklist (each batch), 5. Pilot set (5 items), 6. Open decision for the user, vi rewrite plan

### Community 59 - "items"
Cohesion: 0.29
Nodes (7): allOf, required, type, items, tags, items, type

### Community 60 - "Documentation index"
Cohesion: 0.40
Nodes (5): Core, Documentation index, Examples (`docs/examples/`), Related (outside `docs/`), Specs (`docs/specs/`)

### Community 61 - "testScore"
Cohesion: 0.50
Nodes (4): testScore, maximum, minimum, type

### Community 62 - "archivedAt"
Cohesion: 0.67
Nodes (3): format, type, archivedAt

### Community 63 - "date"
Cohesion: 0.67
Nodes (3): format, type, date

### Community 64 - "lastOpenedAt"
Cohesion: 0.67
Nodes (3): format, type, lastOpenedAt

### Community 65 - "purgeAfter"
Cohesion: 0.67
Nodes (3): purgeAfter, format, type

### Community 69 - "Archived modules in the private data tree"
Cohesion: 0.50
Nodes (4): Acceptance and named checks, Archived modules in the private data tree, Reviewed removal, Shape and validation

## Knowledge Gaps
- **1 isolated node(s):** `./tsconfig.json`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 516 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **15 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `main()` connect `PROJECT_CONTEXT — `<private-content-repo>`` to `Content validate`, `3. Revised 30-day outline`, `Backend learning path from frontend`, `docs/README.md`, `3.1 Knowledge base (22 docs, 192 topics)`, `30-day study plan: concise redesign`, `1. Learning roadmap`, `Content PR context`, `Agent rules — interview-fe-data`, `interview-fe-data`, `Context and CI`, `vi rewrite plan`, `notification.processor.ts`?**
  _High betweenness centrality (0.145) - this node is a cross-community bridge._
- **Are the 27 inferred relationships involving `main()` (e.g. with `Checks and PRs` and `Safety and coordination`) actually correct?**
  _`main()` has 27 INFERRED edges - model-reasoned connections that need verification._
- **What connects `./tsconfig.json` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `check-plan.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.06397306397306397 - nodes in this community are weakly interconnected._
- **Why does `bullmq` connect `notification.processor.ts` to `app.module.ts`, `backend-next/package.json`?**
  _High betweenness centrality (0.087) - this node is a cross-community bridge._
- **Should `check-practice.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.06313497822931785 - nodes in this community are weakly interconnected._
- **Why does `KB + Q&A readability rewrite plan` connect `3.1 Knowledge base (22 docs, 192 topics)` to `1. Main readability problems`, `Plan rewrite`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
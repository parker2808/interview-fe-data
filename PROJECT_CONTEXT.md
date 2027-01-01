# PROJECT_CONTEXT — `<private-content-repo>`

> **Mandatory reading for every agent** (Cursor, Codex, Claude Code, T3 Code threads, cloud agents) before touching this repo.
> Every PR to `main` must update **§8 Open items / status** and **§9 Changelog** in the same PR (CI requires the file to exist at HEAD and, for non-exempt changes, appear in the diff; section updates are a review requirement, not parsed by CI; label `skip-context` bypasses). Exempt paths (pure content, edited often): `docs/`, `knowledge-base/`, `plan/`, `practice/`, `qna/`, `mockups/`, `manifest.json`. Changes to `scripts/`, `schema/`, `.github/`, `README.md` or other root files must update PROJECT_CONTEXT.md. Rationale: content edits are validated by the existing content CI; structural changes alter the contract with the app and need recording.

## 1. Project overview
- **What:** source of truth for `interview-senior-fe`: bilingual JSON for the knowledge base, 30-day plan, practice path, practice design gallery and Q&A bank.
- **Repo:** `<private-content-repo>` (never name or link it publicly, only describe it). Write every file as if anyone can read it.
- **Deploy:** merging to `main` triggers the Vercel deploy hook (GitHub Action) for the app; the app pulls this tree at build time. The hook runs only when its secret is configured; otherwise the workflow skips deployment. Treat merges as potential production deploys.
- **Layout:** `knowledge-base/`, `plan/`, `practice/`, `qna/` (single `questions.json`, do not split), `schema/`, `scripts/` (validate, check-*, sync-*-index), `manifest.json`, `mockups/`, `plans/` (design specs, rewrite plans, style guide and glossary; distinct from `plan/`).

## 2. Confirmed facts
| Fact | Value | Status |
|---|---|---|
| Owner / sole decision maker | Parker (`parker2808`) | confirmed |
| Consumer | `interview-senior-fe` app, build-time pull | confirmed |
| Every user-facing string | `{ "en": "...", "vi": "..." }`, both required | README |
| Q&A bank | single `qna/questions.json` | README |

## 3. Forbidden / hard rules
- Never commit Parker's phone number or personal email. Use `<email>` and `<phone>` placeholders.
- Never commit, paste, or log secrets (passcodes, token secrets, `CONTENT_REPO_TOKEN`, Vercel/Blob tokens, deploy hook URLs).
- Never merge to `main` without Parker's explicit approval ("merge"). Open a PR and stop.
- Never touch PR #27 in `interview-senior-fe` (GitHub OAuth work, in development).
- Vietnamese content must read naturally, never a literal translation of the English.
- Never invent facts, metrics, or confirmations. Mark unknowns as **(uncertain)**.

## 4. Content rules
- Change only the JSON you need; never drop `en` or `vi`.
- Allowed block types: `heading`, `paragraph`, `list`, `callout`, `code`, `table`, `senior-answer`, `key-takeaways`, `markdown`, `thematic-break`.
- Heading `id` is per locale; keep existing anchors working.
- After editing `knowledge-base/`, run `sync-kb-index.mjs` and `check-content.mjs`; for `plan/` or `practice/`, run the matching `sync-*-index.mjs` and `check-*.mjs` scripts. Also run `validate.mjs`. The Markdown specs in `plans/` have no matching index sync script.
- Vietnamese is written as natural Vietnamese (see `plans/vi-style-guide.md` and `plans/vi-glossary.json`), never word-for-word.
- No PII anywhere in content (`check-practice.mjs` checks this).

## 5. Workflow
- One task = one branch (or worktree) = one PR to `main`. Never push to `main` directly.
- Run `node scripts/validate.mjs` and `node scripts/check-content.mjs` (plus relevant check-*) before opening a PR.
- Reports to Parker are in Vietnamese, plain language.

## 6. Multi-agent coordination
- A coordinating agent splits work with `delegate_task`; each sub-agent is its own thread and gets a self-contained brief (it cannot see the parent's history), so include all needed context and point it at this file.
- Each agent works on its own branch or git worktree (`git worktree add ../content-<task> -b <type>/<task>`). Never edit another agent's branch.
- Stay in your task's scope; record decisions and open questions here in the same PR.
- App and data are linked: a change in the content shape needs coordinated PRs in both repos, and the data PR merges only when Parker approves.

## 7. Future work
- Continue the Vietnamese rewrite per `plans/vi-rewrite-plan.md`; PR #54 merged the style guide, glossary, rewrite plan and pilot.
- Portfolio design specs were completed in merged PR #56; see `plans/portfolio-design-system.md` and its Vietnamese companion.

## 8. Open items / status

- Draft study pack `enterprise-frontend-interview` has role summary, `how-to-use`, all drafted lessons through `roles-permissions`, 18 checklist items, 16 interview questions and 8 questions to ask; publishing is a later phase, after a whole-pack consistency read.
- Study pack CI checks out the app validator from `interview-senior-fe` on `main`, rejects misplaced pack or topic paths and symlinks, runs `validate-study-packs.mjs`, and matches validator counts to tracked files. The workflow is on main; its zero-pack, one-pack and stray-path runs were shown when it was added. The job is optional on GitHub; the lead still requires a green run before merge.
- Archived module metadata now has a seven-day validation rule and a local, review-only removal command. The script handles only an archived module file and its index row; KB entries, FDE, and Git history remain intact. Bot commands, web deletion, and jdcv contract alignment require later PRs and Parker's approval before merge.
- Module index v2 records FDE without moving its version 1 source and includes one fictional fixture. The linked app PR must merge only after this data PR and Parker's approval. Module deletion, restore, live bot tokens and CV integration remain future work.
- FDE preparation is staged as a separate optional collection with 40 reviewed concepts and 86 question-specific answers, paired with an app route. Raw source imports cannot overwrite curated content. Merge data before app only with Parker's approval. Behavioral stories I26, I28 and I29 still require Parker's real details.
- Stacked backend follow-up `content/backend-next-steps` adds chapters 9–12 to the 23rd catalog entry, retaining its slug and topic count. The disposable Nest TypeScript books app extends chapter 8's `/api/books` memory app with Redis/BullMQ/Pino; it does not integrate Prisma/MySQL or verify production services. Its nested CI example is not executed by this repo. Merge order requires PR #65, app PR #43, then this follow-up after separate Parker approval. No app schema/count update is needed unless app validation finds a mismatch.
- Backend guide PR #65 adds the 23rd catalog entry (22 on `main`). Round five aligns the toy `{code, field}` error, separates repeated contracts theory, adds Prisma projection and auth response tables, labels the three Docker files in execution order, and records a disposable local Prisma migration/seed/query/rollback lab. App PR #43 must be reviewed together; neither PR is merged or deployed to production. No live portfolio service or production state was verified by this documentation task.
- Context-check rejects a missing or deleted context file; section updates remain a review requirement. The prior account billing/spending CI block is historical; confirm checks again after each new PR head rather than citing an older SHA.
- Agent guidance is consolidated in `AGENTS.md`; `AGENT_RULES.md` is a compatibility pointer. Git guardrails and `docs/LESSONS.md` are in place, pending Parker's review.
- `AGENTS.md` sync PR aligns approved-plan merge wording with `<private-memory-repo>` (dead quiet-hours window removed, approved-plan exception register pointers); documentation only.
- Docs-only rollout adds `CLAUDE.md`, a `docs/README.md` index, README “Start here” navigation, and repo-local skills under `.agents/skills/` (`.claude/skills` symlink for Claude Code); no content JSON or scripts changed.
- (uncertain) anything not confirmed by Parker is listed here before acting on it.

## 9. Changelog
- 2027-01-01: Whole-pack consistency fixes for draft study pack `enterprise-frontend-interview`.
- 2027-01-01: Fix study pack interview question wording after review (PR 90).
- 2027-01-01: Draft 16 interview questions and 8 questions to ask for study pack `enterprise-frontend-interview`.
- 2027-01-01: Review fixes for study pack lessons `realtime` and `roles-permissions`.
- 2027-01-01: Draft study pack lessons `realtime` and `roles-permissions` in `enterprise-frontend-interview`.
- 2027-01-01: Review fixes for study pack lessons `embedding` and `browser-editors`.
- 2027-01-01: Draft study pack lessons `embedding` and `browser-editors` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lesson `after-launch` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lessons `dashboards` and `api-states` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lessons `history-export` and `complex-forms` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lessons `design-handoff` and `work-lists` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lesson `testing-delivery` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lessons `accessibility` and `large-datasets` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lessons `state-management` and `design-system` in `enterprise-frontend-interview`.
- 2027-01-01: Draft study pack lessons `experience-stories` and `typescript-react` in `enterprise-frontend-interview`.
- 2027-01-01: Add draft study pack skeleton `enterprise-frontend-interview` (jd-summary, how-to-use lesson).
- 2027-01-01: Reword the repository description (README, PROJECT_CONTEXT).
- 2027-01-01: Add **Validate study packs** workflow (app validator checkout, path and symlink guard, count check); README Study packs section.
- 2026-12-30: Sync `AGENTS.md` with approved-plan merge and deploy wording from `<private-memory-repo>` exceptions register; remove obsolete quiet-hours merge window text; fix COMMON_RULES link placeholder. Documentation only.
- 2026-12-04: Migrate repo-local skills to `.agents/skills/` with `.claude/skills` symlink; expand AGENTS.md **Skills** for agent-neutral layout; CLAUDE.md defers to AGENTS.md (documentation only).
- 2026-12-04: Add agent presentation index (README, docs/README.md, CLAUDE.md), AGENTS.md Skills pointer, and `.claude/skills/` task skills; documentation only.
- 2026-11-18: Document Parker’s task-scoped full decision authority in AGENTS.md and link it from the README; all existing gates remain mandatory. No runtime change.

- 2026-11-15: Specified and tested archived module dates, optional inactivity fields, default visibility, and safe Phase 1 file/index removal without touching FDE or the knowledge base.
- 2026-11-15: Added a validated, synchronized module index with archive metadata and a fictional version 2 example; FDE remains in place.
- 2026-11-15: Expanded FDE concepts and interview answers in EN/VI, added dedicated Monday/Gmail/Evolve/workflow/GCP cards and quality checks, and protected reviewed content from raw re-imports.

- 2026-11-15: Added the bilingual FDE interview collection, an offline source importer and a dedicated validation gate.

- 2026-11-10: Revised chapters 9–12 as a Nest TypeScript continuation of the chapter-8 memory books API with cache, BullMQ, Pino/probes, deeper bilingual theory, a real local lab and a review-only CI example. No change to core chapters or production infrastructure; fixture CI/MySQL/telemetry/deploy are not observed.
- 2026-11-10 — Review round five: polished EN/VI chapters 3, 5–8; observed a disposable local Node 22 / Prisma 7.10.1 / MySQL 8.4 Compose migration, two seed runs, query and rollback checks (neither inserted book nor tag persisted). Aligned Docker file order and README; no production or existing database was tested.
- 2026-11-10 — Review round four: filled Docker concepts in both languages, isolated Nest build/test output, shortened long sections and de-duplicated worked answers. In disposable local fixtures, Nest built `dist/main.js`, Vitest passed 4/4, MySQL Compose became healthy, and the memory image answered GET 200; these checks do not verify production or persistence integration.
- 2026-11-10 — Revised the 23rd bilingual catalog topic after review round three: reordered the disposable database lab, clarified stage handoffs, added a transaction rollback demonstration, and made lifecycle/diagnostics readable in both languages.

Older and full entries: `docs/CHANGELOG_ARCHIVE.md` (read only when needed).

- 2026-11-01: Weekly Graphify refresh of `graphify-out/GRAPH_REPORT.md` (code-only, no model calls).
- 2026-11-01 — Token savings: `.cursorignore` and AGENTS.md rules to skip Graphify on small tasks and avoid reading large files.
- 2026-11-01 — Trimmed this changelog to the latest 5 entries; full history moved to `docs/CHANGELOG_ARCHIVE.md`.
- 2026-10-31 — Canonical `AGENTS.md`, lessons, branch-blocking pre-commit hook with gitleaks, gitleaks CI.
- 2026-10-31 — Graphify code map (`graphify-out/GRAPH_REPORT.md`) and shortened agent rules.
- 2026-10-31 — Added `AGENT_RULES.md` linked from `AGENTS.md`.
- 2026-10-30 — Added PROJECT_CONTEXT.md, AGENTS.md and context-check CI.

## Changelog
- 2026-12-06: Graphify refresh (auto weekly, parker bot).
- 2026-11-22: Graphify refresh (auto weekly, parker bot).
- 2026-11-15: Graphify refresh (auto weekly, parker bot).

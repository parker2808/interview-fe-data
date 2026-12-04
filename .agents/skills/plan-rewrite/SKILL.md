---
name: plan-rewrite
description: Change the 30-day study plan JSON—plan/meta.json, plan/days/day-XX.json, generated plan/index.json—using check-plan.mjs, sync-plan-index.mjs, and existing plans/*.md design docs. Use when rewriting plan days or meta; coordinate app shape with the public app repo.
---

# Plan rewrite

Design context (read section headings, do not paste specs):

- [plans/study-plan-30d-redesign.md](../../../plans/study-plan-30d-redesign.md)
- [plans/kb-qna-rewrite-plan.md](../../../plans/kb-qna-rewrite-plan.md) (KB/Q&A batches; plan cross-links)

## File contract

| File | Role |
| --- | --- |
| `plan/meta.json` | Weeks, gaps, resource index |
| `plan/days/day-XX.json` | One Plan-tab day; keep empty `lab.sections` stub |
| `plan/index.json` | **Generated** — never hand-edit |

Regenerate index after day/meta edits:

```bash
node scripts/sync-plan-index.mjs
node scripts/sync-plan-index.mjs --check
```

## Validation

```bash
node scripts/check-plan.mjs .
node scripts/check-plan.mjs . --strict
node scripts/check-plan.mjs . --days 1-7 --strict   # scoped strict
node scripts/check-plan.mjs . --stats
node scripts/check-plan.mjs --lookup slug#en-id
```

- Errors exit **1**; budget/format warnings become failures only with `--strict`.
- README documents `--lookup` for vi heading id discovery.

## App coordination

The public **interview-senior-fe** app consumes this tree at build time. JSON shape or field renames require a paired app PR and Parker's approval before merge—see AGENTS.md **Safety and coordination**.

## Shared core skills

**content-validate** for full gate list; **content-pr-context** for PROJECT_CONTEXT and branch rules.

## References

- [Plan check details](references/plan-files.md)

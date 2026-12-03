---
name: content-validate
description: Run and interpret this repo's content validation scripts before a PR—validate.mjs, check-content, plan/practice/FDE/modules checks, index sync --check, and audit-vi report-only—matching AGENTS.md and validate.yml. Use when editing JSON or opening a content PR.
---

# Content validate

Authority stays in [AGENTS.md](../../../AGENTS.md) and [`.github/workflows/validate.yml`](../../../.github/workflows/validate.yml). This skill only lists commands and when to run them.

## Pre-PR minimum (AGENTS.md)

```bash
node scripts/validate.mjs .
node scripts/check-content.mjs .
node scripts/check-plan.mjs . --strict
node scripts/sync-plan-index.mjs --check
node scripts/check-practice.mjs . --strict
node scripts/sync-practice-index.mjs --check
```

## CI job "Validate content" (also on push to `main`)

Same repo root `.`:

```bash
node scripts/validate.mjs .
node scripts/check-fde.mjs .
node scripts/check-modules.mjs . && node scripts/sync-modules-index.mjs --check && node --test scripts/check-modules.test.mjs
node scripts/check-content.mjs .
node scripts/check-plan.mjs . --strict
node scripts/check-practice.mjs . --strict
node scripts/sync-practice-index.mjs --check
```

## After edits (regenerate, then --check)

| You changed | Regenerate | Drift check |
| --- | --- | --- |
| `knowledge-base/*.json` | `node scripts/sync-kb-index.mjs` | `check-content.mjs` runs `sync-kb-index.mjs --check` |
| `plan/days/*`, `plan/meta.json` | `node scripts/sync-plan-index.mjs` | `node scripts/sync-plan-index.mjs --check` |
| `practice/` steps or meta | `node scripts/sync-practice-index.mjs` | `node scripts/sync-practice-index.mjs --check` |
| `modules/*.json` | `node scripts/sync-modules-index.mjs` | `node scripts/sync-modules-index.mjs --check` |

## Script usage (from headers)

- **validate.mjs** — fails on missing/blank `en`/`vi` Localized objects (and Q&A count floors).
- **check-content.mjs** — `node scripts/check-content.mjs [root]`; `node scripts/check-content.mjs --strict [root]` for legacy migration gate.
- **check-plan.mjs** — `node scripts/check-plan.mjs [root]`; `--days 1-7 --strict`; `--stats`; `--lookup slug#en-id`. Exits **1** on errors; format/budget rules warn unless `--strict`.
- **check-practice.mjs** — `node scripts/check-practice.mjs [root]`; `. --strict`; `. --stats`. Exits **1** on errors.
- **sync-plan-index.mjs** — `[root]` or `--check [root]`; **--check** exits non-zero if `plan/index.json` would change.
- **sync-kb-index.mjs** / **sync-practice-index.mjs** — same `--check` contract for their index files.
- **sync-modules-index.mjs** — `--check` exits non-zero if `modules/index.json` is stale (`exitCode` 1).
- **check-fde.mjs** — `node scripts/check-fde.mjs .` (FDE JSON under `fde/`).
- **check-modules.mjs** — `node scripts/check-modules.mjs [root]`; exits **1** when invalid.

## Vietnamese audit (report-only by default)

```bash
node scripts/audit-vi.mjs [root]
node scripts/audit-vi.mjs --strict [root]    # exits 1 on error flags
node scripts/audit-vi.mjs --json [root]
node scripts/audit-vi.mjs --files a,b [root]
node scripts/audit-vi.mjs --diff-only-vi <base-ref> [root]
```

## Shared core skills

Before a broad PR, also apply **local-gate-first**, **secrets-hygiene**, and **docs-sync-for-pr** by name.

## References

- [validate.yml detail](../../../.github/workflows/validate.yml)
- [Script line map](references/ci-and-scripts.md)
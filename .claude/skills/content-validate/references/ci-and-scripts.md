# CI and local gates

## Workflows (names only)

- **Validate content** — `validate.yml`
- **Context check** — `context-check.yml` (runs `bash .github/scripts/context-check.sh` on PRs)
- **Secret scan** — `secret-scan.yml`

## validate.mjs

Walks Localized `{ en, vi }` objects; validates modules when `modules/` exists; enforces Q&A count floors in `qna/questions.json`.

## check-content.mjs

Schema, anchors, parity, Q&A shape; invokes `sync-kb-index.mjs --check` at the end.

## Module pipeline

`check-modules.mjs` validates documents; `sync-modules-index.mjs --check` ensures `modules/index.json` matches sources; `check-modules.test.mjs` is run with `node --test`.

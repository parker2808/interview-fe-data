---
name: content-pr-context
description: Open and describe a content-repo PR—branch naming, PROJECT_CONTEXT.md updates, exempt paths, paired interview-senior-fe coordination, no merge/deploy—per AGENTS.md. Use when preparing or reviewing a PR touching non-exempt paths.
---

# Content PR context

Canonical rules: [AGENTS.md](../../../AGENTS.md) **Checks and PRs** and **Safety and coordination**. Workflows **Context check** and **Secret scan** exist in `.github/workflows/`; this skill names them only.

## Branch and scope

- One task → one branch → one PR; use `<type>/<topic>` (e.g. `docs/agent-presentation-skills`).
- Never push directly to `main`.
- Never merge until Parker says **merge**; merge may trigger redeploy via Vercel hook documented in README.

## PROJECT_CONTEXT.md

Every PR to `main` must update §8 status and §9 changelog when changes are **not exempt**.

Exempt paths (no context update required if **only** these change): see AGENTS.md list—`docs/`, `knowledge-base/`, `plan/`, `practice/`, `qna/`, `mockups/`, `manifest.json`. Changes to `scripts/`, `schema/`, `.github/`, `README.md`, or other root files are **not** exempt.

Local guard (when script exists):

```bash
bash .github/scripts/context-check.sh origin/main HEAD
```

CI **Context check** runs the same script on PRs. Label `skip-context` bypasses the requirement when appropriate.

## Paired app PR

Content shape changes need coordination with the **interview-senior-fe** app repo and Parker approval. Merge order is task-specific (README often says data before app); do not merge or deploy independently.

## Before opening

1. Run gates from **content-validate** (at least AGENTS.md minimum).
2. Apply **secrets-hygiene** and **local-gate-first**.
3. Apply **docs-sync-for-pr** when adding front-door docs or skills.

## Report to Parker

Check results and PR summary in plain Vietnamese per AGENTS.md.

## References

- [Exempt paths and CI](references/context-and-ci.md)

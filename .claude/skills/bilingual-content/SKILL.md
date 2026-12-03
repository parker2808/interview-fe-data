---
name: bilingual-content
description: Edit bilingual en/vi JSON in this repo—natural Vietnamese, glossary-aware, anchor-safe, no invented metrics—with rg/jq instead of loading whole qna or knowledge-base files. Use when changing user-facing strings or VI copy.
---

# Bilingual content

Rules of record: [AGENTS.md](../../../AGENTS.md) **Project and content** and **Safety and coordination**. This skill does not grant authority.

## Every user-facing string

- Shape: `{ "en": "...", "vi": "..." }` (both non-empty).
- Vietnamese: natural phrasing, not word-for-word English. Follow [plans/vi-glossary.json](../../../plans/vi-glossary.json) term policy (`_meta.purpose`): **`keep: true`** → write the English term as-is in `vi`; **`vi`** → preferred Vietnamese rendering; **`avoid`** → do not use those literal renderings (audit flags them); **`note`** → usage hint only. Do not translate terms marked `keep`.
- Facts: never invent metrics or external claims; mark unknowns **(uncertain)**.
- Block types: only allowed types listed in root [README.md](../../../README.md) **Editing** section.
- Heading `id`: per locale; preserve existing anchors (e.g. `#211-interface-vs-type`).

## Large files

- `qna/*.json` and `knowledge-base/*.json` are large—**never read whole files**.
- Query by id: `rg '"id": "your-id"' qna/questions.json` or `jq` filters on paths.
- Edit the minimal JSON path; re-run [content-validate](../content-validate/SKILL.md) checks after substantive edits.

## After edits

| Area | Sync index |
| --- | --- |
| knowledge-base doc | `node scripts/sync-kb-index.mjs` |
| plan days / meta | `node scripts/sync-plan-index.mjs` |
| practice steps | `node scripts/sync-practice-index.mjs` |

Optional quality pass (report-only unless `--strict`):

```bash
node scripts/audit-vi.mjs .
```

## Style references (read headings first)

- [plans/vi-style-guide.md](../../../plans/vi-style-guide.md)
- [plans/vi-rewrite-plan.md](../../../plans/vi-rewrite-plan.md)

## Shared core skills

**secrets-hygiene** before commit; **content-validate** before PR.

## References

- [Glossary usage](references/glossary-and-audit.md)

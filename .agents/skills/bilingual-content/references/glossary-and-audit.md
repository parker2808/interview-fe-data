# Glossary and VI audit

## plans/vi-glossary.json

Term policy per `_meta.purpose` (style guide: `_meta.style_guide` → `plans/vi-style-guide.md`):

- **`keep: true`** — write the English term as-is in `vi` text (do not Vietnamese-translate it).
- **`vi`** — preferred Vietnamese rendering when the term is not kept in English.
- **`avoid`** — literal renderings `audit-vi.mjs` flags via `AVOID_TERM` / related codes.
- **`note`** — usage hint only.

Before coining a new VI label for a technical term, check whether the glossary already defines the term.

## audit-vi.mjs

Heuristic audit of Localized `vi` strings (see script header). Flag codes include: `EM_DASH`, `AVOID_TERM`, `TRANSLATED_KEEP`, `FIRST_PERSON`, `PERIOD_IN_QUOTE`, `CODE_DRIFT`, `LINK_DRIFT`, `MD_DRIFT`, `LEN_RATIO`, `UNCHANGED`. Default run is report-only (exit 0); `--strict` exits 1 on any `error`-level flag. Scope with `--files path#json-selector`.

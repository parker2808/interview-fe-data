# Glossary and VI audit

## plans/vi-glossary.json

Use as the canonical term list for Vietnamese UI and prose. When EN introduces a new product term, check whether the glossary already maps it; do not coin conflicting VI labels.

## audit-vi.mjs

Heuristic flags for code-switching, literal translation, and punctuation issues. Default run prints a report and exits 0; `--strict` fails on `error`-class hits. Use on touched files with `--files path#json-selector` when scoping a PR.
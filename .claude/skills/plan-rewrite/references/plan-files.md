# Plan files

## sync-plan-index.mjs

Rebuilds `plan/index.json` from `plan/meta.json` and each `plan/days/*.json`, stripping `lab` from day payloads. `--check` exits non-zero when output would differ.

## check-plan.mjs

Validates 30 day files: week ranges, study/Q&A ids, empty lab stub, no calendar dates, length budgets under `--strict`. Invoked in CI via `validate.yml` with `. --strict`.

## plans/study-plan-30d-redesign.md

Contains ground-truth measurements, target Plan-tab fields, lab stub rules, week outlines, and batch PR strategy—consult before large rewrites.

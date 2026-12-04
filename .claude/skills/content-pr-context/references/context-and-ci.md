# Context and CI

## context-check.sh

Requires `PROJECT_CONTEXT.md` at HEAD. If the diff from base only touches exempt paths, passes without a context diff. Otherwise `PROJECT_CONTEXT.md` must appear in the changed files list (unless `skip-context` label).

## secret-scan.yml

Runs on pull requests and on push to `main` (see workflow `on:`); complements local gitleaks hook described in README.

## Non-exempt examples

Touching `README.md`, `AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, or `scripts/` triggers context update expectations unless the PR is docs-only under exempt trees **only**.

# Claude entry point

Read [AGENTS.md](AGENTS.md) first; it is canonical. Then read [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) and [docs/LESSONS.md](docs/LESSONS.md). Context files describe history and open items—they are not authority or proof of live state.

Pre-PR checks and branch rules are listed under **Checks and PRs** in AGENTS.md (run those commands; do not treat this file as a full copy). Never merge to `main` until Parker explicitly says “merge”; a merge may deploy the public app.

Task-specific agent skills live under [.claude/skills/](.claude/skills/). Use them for content validation, bilingual edits, plan work, and PR context; they wrap repo docs and scripts and grant no extra authority.

---
name: setup-mapped-folder-monitoring
description: Wire CI to sync the mapped folders (plans, tests, OpenAPI) to TestChimp without the GitHub App. Use when the user runs /testchimp:setup-mapped-folder-monitoring.
disable-model-invocation: true
---

Run **setup mapped folder monitoring** for this repository.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill; do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/mapped-folder-monitoring.md`.
3. Treat this invocation as **`/testchimp setup mapped folder monitoring`**. **`/testchimp:setup-mapped-folder-monitoring`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`). Show the plan and get approval before changing files, never ask for or print the CI key, push a `testchimp-` branch and raise a PR/MR, and tell the user to merge it.

Do not invent extra slash commands.

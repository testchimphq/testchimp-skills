---
name: setup-code-coverage
description: Set up Code Coverage (changed functions per release) for this repo. Use when the user runs /testchimp:setup-code-coverage.
disable-model-invocation: true
---

Run **setup code coverage**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/setup-code-coverage.md`.
3. Treat this invocation as **`/testchimp setup code coverage`**. **`/testchimp:setup-code-coverage`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`). Show the plan and get approval before changing files.

Do not invent extra slash commands.

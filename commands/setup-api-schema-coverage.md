---
name: setup-api-schema-coverage
description: Set up API schema coverage (OpenAPI operations, fields and response codes). Use when the user runs /testchimp:setup-api-schema-coverage.
disable-model-invocation: true
---

Run **setup api schema coverage**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill; do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/coverage/api-schema.md`.
3. Treat this invocation as **`/testchimp setup api schema coverage`**. **`/testchimp:setup-api-schema-coverage`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`). Show the plan and get approval before changing files. A full git connection is not required.

Do not invent extra slash commands.

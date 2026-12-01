---
name: setup-trace-coverage
description: Set up Pathway coverage (trace coverage, enterprise) for the app under test. Use when the user runs /testchimp:setup-trace-coverage.
disable-model-invocation: true
---

Run **setup trace coverage**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/setup-trace-coverage.md`.
3. Treat this invocation as **`/testchimp setup trace coverage`** (alias **`/testchimp setup pathway coverage`**). **`/testchimp:setup-trace-coverage`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`). Show the plan and get approval before changing files, never ask for or print a gateway key, API key or OTLP token, and do not offer Dynatrace.

Do not invent extra slash commands.

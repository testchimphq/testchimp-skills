---
name: setup-feature-flag-coverage
description: Set up Feature Flag Coverage in the app under test. Use when the user runs /testchimp:setup-feature-flag-coverage.
disable-model-invocation: true
---

Run **setup feature flag coverage**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/setup-feature-flag-coverage.md`.
3. Treat this invocation as **`/testchimp setup feature flag coverage`**. **`/testchimp:setup-feature-flag-coverage`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`). Show the plan and get approval before changing code, and never ask for provider credentials.

Do not invent extra slash commands.

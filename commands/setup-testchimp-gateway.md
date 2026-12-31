---
name: setup-testchimp-gateway
description: Install and pair the TestChimp Gateway (enterprise) and wire traces, RUM and egress. Use when the user runs /testchimp:setup-testchimp-gateway.
disable-model-invocation: true
---

Run **setup testchimp gateway**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill; do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/setup-testchimp-gateway.md`.
3. Treat this invocation as **`/testchimp setup testchimp gateway`**. **`/testchimp:setup-testchimp-gateway`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`). Show the plan and get approval before changing files or running install commands, never ask for or print a gateway key, pull JSON, OTLP token or RUM key, and after pairing hand back to `/testchimp setup pathway coverage`.

Do not invent extra slash commands.

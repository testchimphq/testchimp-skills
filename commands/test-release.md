---
name: test-release
description: Test an existing release and drive release QA posture. Use when the user runs /testchimp:test-release.
disable-model-invocation: true
---

Run **test release**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/test-release.md`.
3. Treat this invocation as **`/testchimp test release`**. **`/testchimp:test-release`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`) — for example the release label.

Do not invent extra slash commands.

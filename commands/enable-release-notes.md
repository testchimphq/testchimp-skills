---
name: enable-release-notes
description: Enable release notes for create-release / test-release. Use when the user runs /testchimp:enable-release-notes.
disable-model-invocation: true
---

Run **enable release notes**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/enable-release-notes.md`.
3. Treat this invocation as **`/testchimp enable release notes for releases`**. **`/testchimp:enable-release-notes`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`).

Do not invent extra slash commands.

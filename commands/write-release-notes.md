---
name: write-release-notes
description: Write or update release notes for a catalog release. Use when the user runs /testchimp:write-release-notes.
disable-model-invocation: true
---

Run **write release notes**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Run the Preamble checks, then follow `${CLAUDE_PLUGIN_ROOT}/references/write-release-notes.md`.
3. Treat this invocation as **`/testchimp write release notes`** (or **update** when the user said update). **`/testchimp:write-release-notes`** is only the Claude Code menu name for that command. Pass through any user arguments (`$ARGUMENTS`) — for example the release label.

Do not invent extra slash commands.

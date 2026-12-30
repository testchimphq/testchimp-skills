---
name: connect-project
description: Link this repo to one of your TestChimp projects (writes .testchimp/project.json) and confirm the agent is connected. Optional project name; without it, lists projects and shows a picker. Use when the user runs /testchimp:connect-project, or asks in natural language to connect this repo to TestChimp or create a TestChimp project for this repo.
disable-model-invocation: true
---

Run **connect project**.

1. Read `${CLAUDE_PLUGIN_ROOT}/SKILL.md` (the single TestChimp skill — do not load a second copy of this playbook).
2. Follow `${CLAUDE_PLUGIN_ROOT}/references/connect-project.md`. Skip the heavier Preamble checks beyond what it needs: the preamble script output is enough.
3. Treat this invocation as **`/testchimp connect-project`**.

Do not run project-init here.

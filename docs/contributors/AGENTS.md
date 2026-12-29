# Agent contributor rules (not part of the end-user skill load)

These rules are for coding agents that change **this** repository (testchimp-skills). Keep this file under `docs/contributors/` — not the repo root — so Codex, Cursor, Gemini, and Claude do not pick it up as project/`AGENTS.md` instructions when the skill is installed as a plugin into an end-user workspace. End-user hosts load `SKILL.md` and routed `references/` / `commands/` files only.

## `SKILL.md` size budget

`SKILL.md` is loaded whenever the skill triggers. Prefer moving workflow-specific detail into the reference that workflow already loads.

Ceiling (post 3.1.0 consolidation): about **6,500 words** (soft) and a hard fail above **7,500 words**. Check locally:

```bash
scripts/check-skill-size
```

When a change would grow `SKILL.md` past the soft ceiling, move detail into a reference in the same change, and keep only blocking gates (credentials, approval sequence, destructive actions, create→write→update) in the entry file.

## New command or workflow

Before adding a new `/testchimp …` command, workflow playbook, or always-loaded `SKILL.md` section:

1. Name the existing command or playbook that was considered and why it could not absorb the change.
2. If a tool or command name changes, add the old-to-new row to [`references/cli.md`](references/cli.md) migration map (and keep the old name working as a synonym or callable alias where the CLI still accepts it).
3. Keep plugin manifests (`plugin.json`, `.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `gemini-extension.json`) on the same skill version.
4. Keep `get-eaas-config` standalone. Do not merge story/scenario create and update. Do not merge the coverage setup playbooks.
5. Run locally: `scripts/check-skill-size` and `scripts/check-latest-versions`.

## Companion CLI

Skill floor `metadata.required_cli_version` must match a released `@testchimp/cli`. When adopting a consolidation that lands in an unreleased CLI PR, state that the CLI release is a prerequisite in the skill PR body.

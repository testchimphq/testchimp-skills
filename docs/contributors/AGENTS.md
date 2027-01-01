# Agent contributor rules (not part of the end-user skill load)

These rules are for people and coding agents that change this repository (testchimp-skills). This file lives under `docs/contributors/`, not the repo root, so Codex, Cursor, Gemini, and Claude do not pick it up as project `AGENTS.md` instructions when the skill is installed as a plugin into an end-user workspace. End-user hosts load `SKILL.md` and routed `references/` / `commands/` files only. Maintainers: the same rules are summarized in `README.md` under Contributors.

## Changing `SKILL.md`

`SKILL.md` is loaded whenever the skill triggers. The contributor size budget is **11,100** words. A smaller entry file is useful only when behaviour stays the same.

1. Keep safety, approval, ordering, credential, and P0 rules in `SKILL.md` in their original wording. Do not paraphrase, add, or remove conditions on those rules.
2. Delete text only when the same instruction is already present on the same path. If a block of detail leaves `SKILL.md`, copy that block verbatim into a reference and replace it with a one-line pointer that says when the agent must read it. If the detail is needed on every invocation, keep it inline.
3. Do not rewrite original wording just for brevity, and do not strip existing em dashes.
4. After a change, compare the old and new `SKILL.md` for changed behaviour, and check that markdown links and anchors still resolve.

`scripts/check-skill-size` fails when `SKILL.md` is longer than 11,100 words.

## New command or workflow

Before adding a new `/testchimp ...` command, workflow playbook, or always-loaded `SKILL.md` section:

1. Name the existing command or playbook that was considered and why it could not absorb the change.
2. If a tool or command name changes, add the old-to-new row to [`references/cli.md`](../../references/cli.md) migration map (and keep the old name working as a synonym or callable alias where the CLI still accepts it).
3. Keep plugin manifests (`plugin.json`, `.antigravity-plugin`, `.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `gemini-extension.json`) on the same skill version.
4. Keep `get-eaas-config` standalone. Do not merge story/scenario create and update. Do not merge the coverage setup playbooks.
5. Run locally: `scripts/check-skill-size` and `scripts/check-latest-versions`.

## `@testchimp/k6` pin

The optional k6 reporter is fetched from jsDelivr at run time, so it cannot use npm `@latest`. The pin is `K6_REPORTER_PIN` in [`assets/k6/scripts/prepare.sh`](../../assets/k6/scripts/prepare.sh). Bump that value when `@testchimp/k6` publishes. Do not switch the CDN URL back to `@latest`.

## Companion CLI

Skill floor `metadata.required_cli_version` must match a released `@testchimp/cli`. When adopting a consolidation that lands in an unreleased CLI PR, state that the CLI release is a prerequisite in the skill PR body.

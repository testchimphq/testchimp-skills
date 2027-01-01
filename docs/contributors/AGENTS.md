# Agent contributor rules (not part of the end-user skill load)

These rules are for people and coding agents that change this repository (testchimp-skills). This file lives under `docs/contributors/`, not the repo root, so Codex, Cursor, Gemini, and Claude do not pick it up as project `AGENTS.md` instructions when the skill is installed as a plugin into an end-user workspace. End-user hosts load `SKILL.md` and routed `references/` / `commands/` files only. Maintainers: the same rules are summarized in `README.md` under Contributors.

## Changing `SKILL.md`

`SKILL.md` is a **router**. Hosts load it whenever the skill triggers. Keep it under the size budget in `scripts/check-skill-size`:

| Limit | Why |
| --- | --- |
| Body ≤ **22,000** bytes | Google Antigravity preloads only the first **24,000** bytes of the body (after frontmatter) and truncates the rest. Budget leaves headroom. |
| Description ≤ **1,024** characters | Agent Skills spec (also Codex catalog cap). |
| Body ≤ **500** lines | Agent Skills spec / Claude Code / Gemini CLI guidance. |
| New `references/*.md` ≤ **46,080** bytes | Antigravity per-read ceiling (45 KiB / 800 lines). Existing oversized playbooks are allowlisted in the check script; do not grow them. |

Codex truncates the **whole file** (frontmatter included) at **8,000** bytes. Keep identity, truncation recovery, hard rules, preamble script, and Command routing **at the top** so a truncated load still routes. Cursor and Claude Code recommend the same progressive-disclosure shape (lean `SKILL.md`, detail in `references/`).

1. Instructions that must apply on every turn stay in `SKILL.md` (hard rules, connectivity check, command index). Put the full wording of those rules in [`references/always-on-rules.md`](../../references/always-on-rules.md) and compact them in `SKILL.md` without dropping a condition.
2. If a block of detail leaves `SKILL.md`, copy that block into a reference (reuse an existing playbook when one already holds it) and replace it with a pointer that says **when** the agent must read it.
3. Do not use em dashes in new router wording. Never write "AI QA engineer". Keep the phrase "approved scenarios in your repo".
4. After a change, compare behaviour (same intents still reach the same playbooks), and check that markdown links and anchors still resolve. Old `SKILL.md#…` headings that other files link stay as stubs.
5. `skills/testchimp/` is a set of **relative symlinks** to the root skill (`SKILL.md`, `references/`, `assets/`, `scripts/`). Edit the root files only; do not replace the symlinks with copies.

`scripts/check-skill-size` fails when the body, description, line count, or a non-allowlisted reference is over budget.

## New command or workflow

Before adding a new `/testchimp ...` command, workflow playbook, or always-loaded `SKILL.md` section:

1. Name the existing command or playbook that was considered and why it could not absorb the change.
2. Add a Command routing row in `SKILL.md` **and** the matching row in [`references/command-routing.md`](../../references/command-routing.md). Add the capability to [`docs/contributors/skill-capability-map.md`](skill-capability-map.md).
3. If a tool or command name changes, add the old-to-new row to [`references/cli.md`](../../references/cli.md) migration map (and keep the old name working as a synonym or callable alias where the CLI still accepts it).
4. Keep plugin manifests (`plugin.json`, `.antigravity-plugin`, `.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `gemini-extension.json`) on the same skill version.
5. Keep `get-eaas-config` standalone. Do not merge story/scenario create and update. Do not merge the coverage setup playbooks.
6. Run locally: `scripts/check-skill-size` and `scripts/check-latest-versions`.

## `@testchimp/k6` pin

The optional k6 reporter is fetched from jsDelivr at run time, so it cannot use npm `@latest`. The pin is `K6_REPORTER_PIN` in [`assets/k6/scripts/prepare.sh`](../../assets/k6/scripts/prepare.sh). Bump that value when `@testchimp/k6` publishes. Do not switch the CDN URL back to `@latest`.

## Companion CLI

Skill floor `metadata.required_cli_version` must match a released `@testchimp/cli`. When adopting a consolidation that lands in an unreleased CLI PR, state that the CLI release is a prerequisite in the skill PR body.

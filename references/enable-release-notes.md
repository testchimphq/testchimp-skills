# `/testchimp enable release notes for releases`


> **Plan → approve → execute → report:** Mint a ULID, write `knowledge/workflow_plans/enable-release-notes/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), require explicit user approval before Execute (unless `--mode=non-interactive`). Before finishing, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `enable-release-notes`).

**Workflow id:** `enable-release-notes`

**Canonical prompt:** `/testchimp enable release notes for releases`

**Synonyms:** `/testchimp enable release-notes`, “turn on release notes for releases”, “enable writing release notes”.

**Related:** After enablement, **`create-release` / `test-release`** generate notes as the **last Execute step** when the create-release matrix says `release_notes: yes`. Ad-hoc write/update: [`write-release-notes.md`](./write-release-notes.md).

---

## Purpose

1. Lock a project **`release-notes.policy.md`** (authoring outline, tone, sources).
2. Patch **`create-release.policy.md`** so nested release workflows write notes when the type allows it.
3. Offer to write notes for a specific release label next.

---

## Phase A — Interactive lock-in

1. Read existing policies if present:
   - `plans/knowledge/policies/release-notes.policy.md`
   - `plans/knowledge/policies/create-release.policy.md`
2. Start from the seed skeleton [`../assets/policies/release-notes.policy.md`](../assets/policies/release-notes.policy.md) when the project file is missing or still has the seed banner.
3. Collaborate with the user on:
   - Audience and tone
   - Required sections / outline
   - Sources to consult and do-not-include rules
4. Ask which release types should auto-generate notes (**recommend all**: MAJOR, MINOR, HOTFIX). Accept `yes` / `no` per type.
5. Summarise the proposed policies and get Accept / Customize.

---

## Phase B — Plan → approve

1. Mint ULID `workflow_execution_id`.
2. Write the plan under `knowledge/workflow_plans/enable-release-notes/<workflow_execution_id>.plan.md` with the locked decisions.
3. **`upsert-plans-support-file`** (blocking).
4. Explicit user approval unless `--mode=non-interactive`.

---

## Phase C — Execute

1. Write **`plans/knowledge/policies/release-notes.policy.md`** (no seed banner; frontmatter `workflow-id: release-notes`, bump `version`) → **`upsert-policy`**.
2. Patch **`plans/knowledge/policies/create-release.policy.md`**:
   - Ensure the file is locked (no seed banner). If still unlocked / missing, follow [`create-release.md`](./create-release.md) policy lock-in first (or write a minimal locked matrix with the user’s choices).
   - Under each **MAJOR / MINOR / HOTFIX** block, set **`release_notes: yes`** or **`release_notes: no`** per Phase A.
   - Bump policy `version` → **`upsert-policy`**.
3. Confirm both files with **`get-policies`**.

---

## Phase D — Hand-off

1. Tell the user release notes are enabled for the chosen types.
2. Offer the next prompt (copy-ready):
   - `/testchimp write release notes for <label>`
   - or include it in the next `/testchimp create release` / `/testchimp test release`
3. **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** — `ACTION_COMPLETED` with `WORKFLOW` + `enable-release-notes`.

---

## Completion gate

- [ ] `release-notes.policy.md` locked + upserted
- [ ] `create-release.policy.md` has `release_notes:` per type + upserted
- [ ] User offered a write/update prompt for a concrete label

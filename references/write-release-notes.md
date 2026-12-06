# `/testchimp write release notes` / update


> **Plan → approve → execute → report:** Mint a ULID, write `knowledge/workflow_plans/write-release-notes/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), require explicit user approval before Execute (unless `--mode=non-interactive`). Before finishing, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `write-release-notes`).

**Workflow id:** `write-release-notes`

**Canonical prompts:**

- `/testchimp write release notes for <label>`
- `/testchimp update release notes for <label>`

**Synonyms:** “draft the release note for …”, “refresh release notes for …”.

**Depends on:** Prefer a locked **`release-notes.policy.md`**. If missing, stop and run [`enable-release-notes.md`](./enable-release-notes.md) first (or offer that prompt).

---

## Purpose

Author (or refresh) markdown release notes for one catalog release label, keep the local knowledge file and the platform support file in sync, and link them on the release row.

---

## Authoring path (also used by create-release / test-release)

1. **Require label** — parse from the prompt; ask if missing. Confirm the release exists via **`get-release`** `--release '<label>'` (or MCP `version`).
2. **Read policy** — `plans/knowledge/policies/release-notes.policy.md` (via disk and/or **`get-policies`** `policyFileName=release-notes.policy.md`). Follow its sections, tone, sources, and exclusions.
3. **Gather sources** (best-effort, keep notes short):
   - `get-release` `detail=GATE`
   - `get-qa-posture`
   - git log / CHANGELOG since prior release commit (`priorReleaseVersion` / resolved prior SHA)
   - release focus areas / Plan Updates when useful
4. **Draft markdown** matching the policy outline.
5. **Local write:** `plans/knowledge/release-notes/<label>.release.md`  
   Sanitize path-unsafe characters in `<label>` (`/`, `\`, control chars → `_`) so the filename is a single segment. Create the `release-notes/` folder if needed.
6. **Platform upsert:** MCP/CLI **`upsert-release-note`** with `version` = label and `content` = full markdown.  
   That writes the support file at `knowledge/release-notes/<label>.release.md` and sets `releaseNotesSupportFileId` on the release.
7. Confirm with **`get-release-note`** or `get-release` (detail should include `releaseNotesMarkdown`).

When nested from **create-release / test-release**, reuse the parent plan (no second approval cycle) and skip a separate write-release-notes plan file — still perform steps 2–7 and tick the create-release completion gate.

---

## Phase A–E (standalone run)

1. Lock label + confirm release exists.
2. Plan → upsert → approve (unless non-interactive).
3. Execute authoring path above.
4. Summarise for the user (path + that the Release Notes tab should show the note).
5. Report workflow execution for `write-release-notes`.

---

## Completion gate

- [ ] `release-notes.policy.md` consulted (or enablement offered when missing)
- [ ] Local `plans/knowledge/release-notes/<label>.release.md` written
- [ ] **`upsert-release-note`** succeeded
- [ ] Platform note readable via **`get-release-note`**

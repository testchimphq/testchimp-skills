# `/testchimp test release`

## Command routing note

Read this note after this file is loaded.

[`references/test-release.md`](test-release.md): workflow **`test-release`**; semantic sugar for **`create-release`** when the release already exists. Local agents check out the release branch + commit first, then follow [`create-release.md`](create-release.md).

**Workflow id:** `test-release`

**Canonical prompt:** `/testchimp test release <label>`

**Synonyms:** `/testchimp:test-release`, plain “test release \<label\>”, “run release QA for \<label\>”.

---

## What this is (semantic sugar)

**`test-release` is the same compound workflow as [`create-release`](./create-release.md).** Asking the user who just created a release in the platform UI to run “create release” is confusing — so the UI hands them **`/testchimp test release <label>`** instead.

| | `create-release` | `test-release` |
| --- | --- | --- |
| Typical entry | Agent creates the catalog release, then runs QA | Release already created in the platform UI |
| Catalog create | **Ensure exists** (create if missing) | **Ensure exists** (if missing → same as create-release) |
| Nested QA / policy / GATE | Same playbook | Same playbook |
| Local checkout | Use current HEAD (or supplied SHA) for the cut | **Required:** check out the release’s branch + commit before nested QA |

Both are **idempotent w.r.t. release creation**. Do not invent a second nested-QA matrix or a separate policy file — reuse **`create-release.policy.md`**.

---

## Execute

1. **Parse** the release **label** from the prompt. Missing → ask.
2. **`get-release`** for that label (or list + match). Read **`gitCommitSha`**, branch / `branchId` / branch name when present, and `releaseType`.
3. **Local checkout (P0 for local agents):** before any suite / ExploreChimp / perf / security work, ensure the worktree is on the release cut:
   - Prefer the release’s **branch + commit** from catalog metadata (fetch if needed).
   - Check out that commit (detached HEAD is fine) or the named branch at that SHA.
   - If the worktree is dirty and checkout would lose work → stop and ask the user.
   - If the release has **no** `gitCommitSha` → ask the user which commit/branch to test, then check it out.
   - ChimpHands CI / cloud runners: follow [`chimphands.md`](./chimphands.md) branch rules; still align the tree to the release SHA when the host allows it.
4. **Follow [`create-release.md`](./create-release.md)** from Phase A onward for this label (policy lock-in, ensure-exists, default test run, coverage scan, nested actions, GATE summary, report).
   - Plan path / report: use workflow id **`test-release`** (`knowledge/workflow_plans/test-release/<workflow_execution_id>.plan.md`, `ACTION_COMPLETED` with `WORKFLOW` + `test-release`).
   - Policy file remains **`create-release.policy.md`** (shared matrix).
   - If the label does **not** exist yet → create-release’s ensure-exists path creates it, then continues (same as `/testchimp create release`).

Do not duplicate the create-release phases in this file — keep one source of truth there.

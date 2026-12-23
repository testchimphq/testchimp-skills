# /testchimp project init

**One-time per project** (repo / team), and deliberately small: **platform comms**, **folder mapping** (scaffold: markers plus the committed `.testchimp/git-sync.yml`; also reported to the platform when git is fully connected), **connect-to-test-env**, plus optional **imports** of existing plans and tests. Runs in ChimpHands or a local agent workspace.

**Not part of project init** (each is its own command, suggested afterwards): writing new plans (**`/testchimp author plans`**), writing new tests (**`/testchimp run-qa`**), CI test execution (**`/testchimp configure execution of tests in CI`**), inviting teammates (**`/testchimp invite team`**).

**Claude Code plugin command:** **`/testchimp project-init`** (same as **`/testchimp project init`** on other hosts). The `/` menu alias is **`/testchimp:project-init`**. Do **not** tell users to run `/testchimp:testchimp project-init`. Canonical prompt still routes here.

**Time:** with one-by-one tool approvals this typically takes about **5-8 minutes** and several approval prompts. Tell the user that up front. To reduce prompts, offer to [allow the required tools](./connect-project.md#fewer-approval-prompts) if they have not already. If they decline a tool call, continue to the next step — do not stall or retry the same call in a loop.

**Not** the per-developer setup — each developer runs **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)) once.

## Progress tracking (platform)

Use MCP tools (CLI ≥ **0.1.35**):

- **`get-project-init-status`** — read `ProjectInitStatus`. Prefer snake_case (`platform_comms`, `folder_mapping`, `connect_to_test_env`, optional `import_plans` / `import_tests`, server-computed `overall_complete`; `ci_wiring` / `smoke_validation` are legacy fields that project init no longer sets). If a snake_case key is absent, accept the camelCase twin (`platformComms`, `folderMapping`, `connectToTestEnv`, `ciWiring`, `importPlans`, `importTests`, `smokeValidation`, `overallComplete`). Treat `PROJECT_INIT_ITEM_STATUS_DONE` (also accept bare `DONE` or boolean `true` on read) as complete for that item. **Do not** re-run init when overall is already complete.
- **`update-project-init-status`** — wrap fields in **`status`**. Only **snake_case** keys are supported on write. Always send the **full** status enum — never short values like `DONE` / `SKIPPED` / `NOT_APPLICABLE` / `INCOMPLETE` (a server alias for shorts is coming separately; docs and agents must use the canonical form now):
  - `PROJECT_INIT_ITEM_STATUS_DONE`
  - `PROJECT_INIT_ITEM_STATUS_SKIPPED`
  - `PROJECT_INIT_ITEM_STATUS_NOT_APPLICABLE`
  - `PROJECT_INIT_ITEM_STATUS_INCOMPLETE`

  ```json
  {
    "status": {
      "platform_comms": "PROJECT_INIT_ITEM_STATUS_DONE",
      "folder_mapping": "PROJECT_INIT_ITEM_STATUS_DONE",
      "connect_to_test_env": "PROJECT_INIT_ITEM_STATUS_DONE",
      "import_plans": "PROJECT_INIT_ITEM_STATUS_DONE",
      "import_tests": "PROJECT_INIT_ITEM_STATUS_DONE"
    }
  }
  ```

  Send only the keys you are updating. Partial merge; server recomputes `overall_complete` when all **required** items are `PROJECT_INIT_ITEM_STATUS_DONE`. Do not send `overall_complete` (server-computed). Do **not** send camelCase keys (`platformComms`, `folderMapping`, `connectToTestEnv`, …). Do **not** send `ci_wiring` or `smoke_validation` (no longer part of project init). After every update, read the tool response (or re-call **`get-project-init-status`**) and **verify the returned status for those keys reflects the value you sent** before continuing.
- **`get-release-branch`** / **`update-release-branch`** — read/set the branch releases are made from (projects with git connected).
- **`get-git-folder-mapping`** / **`update-git-folder-mapping`** — read/write mapped `plans/` and `tests/` paths on the platform after the agent scaffolds folders locally (branch prefix **`testchimp-`**). Do **not** wait for a PR merge before calling `update-git-folder-mapping` or continuing local steps.

**Required** for `overall_complete`: `platform_comms`, `folder_mapping`, `connect_to_test_env`.

**Optional** (do not block completion): `import_plans`, `import_tests`.

**Out of init scope** (separate workflows): TrueCoverage → **`/testchimp setup truecoverage`** / **`/testchimp instrument`**; mocking lock-down → during **`/testchimp test`** / create-tests per [`mocking_strategy.md`](./mocking_strategy.md); seed endpoint authoring → during test authoring per [`seeding-endpoints.md`](./seeding-endpoints.md).

Also persist durable **non-env** decisions (deferred optionals, ExploreChimp notes when using the legacy file) carefully: **test-env connectivity always goes in `connect-to-test-env.policy.md`**. Do **not** create `ai-test-instructions.md` solely for env strategy.

---

> **Workflow overlay:** **Workflow id:** `project-init` (Claude Code **`/testchimp project-init`** / **`/testchimp:project-init`**; other hosts **`/testchimp project init`**). **Plan path:** `knowledge/workflow_plans/project-init/<workflow_execution_id>.plan.md`. Mint a **ULID** `workflow_execution_id`, **write on disk** that plan file (checklist of init action items), call **`upsert-plans-support-file`** with the **same** content (blocking), then seek **explicit user approval** before Phase 3 Execute — unless `--mode=non-interactive` or policy `allow-execute-without-approval`. Do not upsert-only: ChimpHands Files changed needs the local file. See [`policies-and-traceability.md`](./policies-and-traceability.md).

### Phase gating (required)

Between phases, **stop and complete the phase’s completion gate** before continuing. For **every** gate line: mark **done** (one-line evidence) or **`N/A`** + one-line justification. Record outcomes in the workflow plan / chat (and update **`connect-to-test-env.policy.md`** for env decisions).

---

## Purpose

Project init wires the **shared** TestChimp integration for a repo: Git folder mapping and test environment strategy (plus optional imports). It usually runs with `plans/` and `tests/` in the **same repo as the product** (recommended). It may also run in a **plans/tests-only mapped repo** when the team chose separation — see [`split-repo-workspaces.md`](./split-repo-workspaces.md).

Agents must:

1. collaborate on a concrete action plan first,
2. track progress via **`get-project-init-status`** / **`update-project-init-status`**,
3. persist **test-env connectivity** in **`plans/knowledge/policies/connect-to-test-env.policy.md`** (upsert-policy); use existing `ai-test-instructions.md` only as a legacy fallback — do not create it for env,
4. execute each item methodically and update status after each completion.

### Source of truth: env policy (+ optional legacy file)

**Test-env connectivity** (local up, wait-for-healthy, CI/Cloud bring-up, `BASE_URL`) lives in:

`plans/knowledge/policies/connect-to-test-env.policy.md`

Skeleton: [`../assets/policies/connect-to-test-env.policy.md`](../assets/policies/connect-to-test-env.policy.md).

**Legacy:** If **`plans/knowledge/ai-test-instructions.md` already exists**, you may still maintain optional sections there (TrueCoverage Plan, ExploreChimp, FAQ). Prefer migrating Environment Provision Strategy content into the connect-to-test-env policy. **Do not** create `ai-test-instructions.md` on greenfield projects just to hold env strategy.

Optional legacy template (only when the file already exists or the team explicitly wants it for non-env notes):

```md
# TestChimp project notes (legacy)

## Completed Items

## Pending Items

## Deferred Items

---
## ExploreChimp

<!-- Optional: default sources / PR explore scope. See references/run-explorechimp.md. -->

## Past learnings — authoring & validation (FAQ)

<!-- Q/A playbook for env blockers — prefer updating connect-to-test-env.policy.md for bring-up steps. -->
```

Keep decision files **project-level only** (no per-laptop MCP progress — that belongs in init).

### Two scopes: workstation vs project

| Scope | Command | What it covers |
|--------|---------|----------------|
| **Per developer** | **`/testchimp connect-project`** | Confirms this developer's agent can talk to TestChimp for the project. See [`connect-project.md`](./connect-project.md). (`/testchimp init` is legacy.) |
| **Project** (repo / team) | **`/testchimp project-init`** / **`/testchimp:project-init`** / **`/testchimp project init`** | Platform comms verification, folder mapping, shared env strategy, optional imports. |

A teammate who clones after project init runs **`/testchimp connect-project`** once. Project init does **not** replace that.

---

## Opening message (required, first user-facing step)

When project init starts, set expectations before deep work:

- **During project init**, TestChimp wires **one-time project infrastructure**: **plans/tests folder mapping** (markers and `.testchimp/git-sync.yml`; reported to the platform only when git is fully connected), **how to reach the test environment** (`connect-to-test-env`), then optionally **imports** existing plans (Jira / Linear / Azure DevOps / markdown — work out the source with the user) and existing tests. Basic SmartTests scaffold (markers, Playwright/Mobilewright harness) lands with folder mapping. No new plans or tests are written here.
- **Next**, the setup guide in TestChimp suggests **`/testchimp run-qa`** (when the project has no plans yet, it drafts a few smoke stories and scenarios itself), then **`/testchimp create release`**. After those, Suggested next steps cover requirement coverage, verify a test, mapped folder monitoring (**`/testchimp setup mapped folder monitoring`**), invite teammates, and CI test execution — do not run those from project-init.
- **Per developer**, each teammate runs **`/testchimp connect-project`** once.

**Always** include: [QA on Autopilot (TestChimp + Claude)](https://docs.testchimp.io/qa-autopilot-claude/intro).

Then call **`get-project-init-status`** and report what is already **`PROJECT_INIT_ITEM_STATUS_DONE`** vs missing.

Critical setup first (`platform_comms` → `folder_mapping` → `connect_to_test_env`), then offer the optional imports. Do **not** author tests, set up CI or ask for teammate emails in project init.

---

## Phase 1 — Requirement gather (discover → clarify)

Discover from repo + platform first; ask targeted questions only when discovery is ambiguous.

**Do not** write substantive env-strategy content into `ai-test-instructions.md` — put it in **`connect-to-test-env.policy.md`**. Do not create `ai-test-instructions.md` until the user confirms they want that legacy file for non-env notes.

If **`get-project-init-status`** shows required items already **`PROJECT_INIT_ITEM_STATUS_DONE`**, treat Key Areas as **read-and-confirm** unless the user wants changes.

### Key Area 1 — Platform comms

Verify the **project** can talk to TestChimp APIs from this agent session (not every teammate’s laptop). Prefer the **plugin/extension-provided** hosted MCP (`https://mcp.testchimp.io/mcp`) when TestChimp is already installed as a plugin — do **not** write a second project-level server or require a stdio API key for these calls.

1. **`get-eaas-config`** `{}` — must **not** return **401** (empty config is OK). Do **not** use `ephemeral-environment action=CONFIG`.
2. **`get-project-credentials`** (when the connection is OAuth) — confirm `projectName` / `projectId` with the user. Pass the repo's **`projectId`** (from `.testchimp/project.json`, else `creds.json`) so the answer is for this repo's project. If both **`<git root>/.testchimp/project.json`** and `creds.json` are missing, run **`/testchimp connect-project`** now ([`connect-project.md`](./connect-project.md)) — do not put the key in a shell command.
3. **`get-project-init-status`** — baseline current progress.
4. **Project mismatch (blocking)** — if this repo already has `.testchimp-plans` / `.testchimp-tests`, a `.testchimp/project.json` (or legacy `creds.json` / `mcp.json`) with a different project id, or `get-git-folder-mapping` points at another `owner/repo` than this tree's remotes, the repo is linked to the wrong project. Stop and tell them to re-run **`/testchimp connect-project`** and pick **this** repo's project. Then re-run this area.

Do **not** emit an early `ACTION_COMPLETED` here — that would close the run before Plan/Execute.

**What creates the run row:** the first successful **`report-agent-action`** (or a mutating call with inline **`agentTraceability`**) for this `workflow_execution_id`. `upsert-plans-support-file` alone does **not** create it. **Immediately after minting/reusing the ULID**, open the run (MCP camelCase field names):

```json
{
  "workflowId": "project-init",
  "workflowExecutionId": "<ulid>",
  "entityType": "WORKFLOW",
  "actionType": "WORKFLOW_STARTED",
  "entityIdentity": "project-init"
}
```

Legacy first-row (still accepted): `POLICY` + `ANALYZED` with `entityIdentity: connect-to-test-env.policy.md` (a real `*.policy.md` filename — never `project-init` / `init` with `POLICY`).

`entityType: WORKFLOW` is valid with **`WORKFLOW_STARTED`** (open without closing), **`ACTION_COMPLETED`**, and **`ACTION_FAILED`** (`entityIdentity` must equal `workflowId`). **`WORKFLOW` + `ANALYZED` is rejected**. Close at end of Execute with `entityType: WORKFLOW`, `actionType: ACTION_COMPLETED` or `ACTION_FAILED`, `entityIdentity: project-init`. In ChimpHands, omit `userId` / prefer `actorType: CLOUD_AGENT` — MCP stamps `SESSION_ID` and the responsible user.

If **401** or tools are unavailable: the agent is not connected to this project. Ask the user to run **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)) and fix what it reports — authenticate the hosted server in the host MCP UI, or fix the key in the project's MCP config.

Seed composite policies under **`plans/knowledge/policies/`** when missing (`run-qa.policy.md`, `upkeep.policy.md` from [`../assets/policies/`](../assets/policies/) — do not overwrite team policies).

### Key Area 2 — Folder mapping

**Agent-first.** Project init does **not** depend on a git connection. "Folder mapping done" means the **scaffold** is done: marker files on disk plus the committed `.testchimp/git-sync.yml`. Whether TestChimp also has a platform mapping depends on the connection kind (below). Never send the user to connect git as a prerequisite of this step.

Agent discovery (report findings first):

1. **`get-git-folder-mapping`** — platform `plans_folder_path`, `tests_folder_path`, repository, and **`gitConnectionKind`** (`full` | `ci_workflow` | `none`). A missing `gitConnectionKind` means an older server: treat it as `full` and follow the legacy path below, falling back to the `none` path if `update-git-folder-mapping` answers **409**, or **400** with `integrations not configured`.
2. On disk — locate marker files (terminal: `find . -name '.testchimp-*'`; Glob may miss dotfiles):
   - `.testchimp-plans` → plans root
   - `.testchimp-tests` → SmartTests root
3. Read **`.testchimp-tests`** for **`project_type`** (`web` default; `mobile` / `multi-platform`; legacy `ios`/`android` → mobile). See [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md).

**When mapping is missing or markers absent on disk:**

1. Propose **`plans/`** and **`tests/`** paths (or team-preferred names) with the user.
2. Scaffold the SmartTests tree per [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md) — markers, `playwright.config.*` / `mobilewright.config.ts`, fixture barrels ([`fixture-usage.md`](./fixture-usage.md)), deps ([`write-smarttests.md`](./write-smarttests.md)).
3. Record the mapping, by connection kind:
   - **`full`** (GitHub App / token connected): call **`update-git-folder-mapping`** with the **local** paths (`plans_folder_path`, `tests_folder_path`, `repository_full_name` when needed) as soon as markers exist on disk. Do **not** block on a merge. A full **Bitbucket** connection answers 400 `github or gitlab integration required`: ask the user to set the folders in TestChimp → Project Settings → Integrations → Bitbucket, and still write `git-sync.yml`.
   - **`none` or `ci_workflow`** (no full connection; the normal case for new projects): write **`.testchimp/git-sync.yml`** from the same paths and **do not call `update-git-folder-mapping`** (it answers 409 without a full connection). Format:

     ```yaml
     testsFolder: tests            # repo-root relative
     plansFolder: plans
     openapiRootPaths: []          # OpenAPI root files, folders or globs (services/*/openapi.yaml), when the repo has them
     # defaultBranch: main         # only needed for Bitbucket CI
     ```

     Keep `.testchimp/` committable (`project.json` is committed): gitignore `.testchimp/creds.json`, `.testchimp/mcp.json`, `.testchimp/.auth-migration-later` and `**/.testchimp/coverage/` only (the `**/` matters: the reporter writes raw coverage under the tests folder). On an existing repo, replace an old root-only `.testchimp/coverage/` line, and untrack any raw coverage already committed (`git ls-files '*/.testchimp/coverage/*' '.testchimp/coverage/*'`, then `git rm -r --cached` those folders) in the same scaffold commit. If `git-sync.yml` already exists and matches the markers, leave it.
4. **Suggest** a commit / PR on branch prefix **`testchimp-`** so the team can review the scaffold — remaining local steps (env policy, status updates, optional imports) must continue even if the user defers or the PR is unmerged.
5. Confirm both markers exist locally. Use **`git -C <dir>`** rather than `cd <dir> && git …`.

**Release branch (only when `gitConnectionKind` is `full` or `ci_workflow`):** call **`get-release-branch`** (empty = repository default) and ask which branch releases are made from. If the answer differs, confirm it and call **`update-release-branch`** (`releaseBranchName`; empty string = repository default). `branch_seen: false` means TestChimp has not seen that branch yet, so check the spelling. On **403**, ask an org admin to set it in TestChimp → Project Settings. If the tools are missing (older CLI), point the user to that setting instead. With no git connection, skip this.

**No full git connection is not a blocker.** Do not ask the user to connect the repo here. Syncing the mapped folders to TestChimp is a separate Suggested next step (**`/testchimp setup mapped folder monitoring`**, [`mapped-folder-monitoring.md`](./mapped-folder-monitoring.md)), not the immediate next main-guide step. Do not run it from project-init; the hand-back should follow `nextStepCommand` (usually run-qa).

Platform paths in MCP APIs use platform-rooted paths (`plans/...`, `tests/...`) even when repo folder names differ.

**Harness note:** Init scaffolds layout and deps; domain fixtures and seed endpoints are authored during **`/testchimp test`** / create-tests when scenarios require them.

### Key Area 3 — Connect to test environment

Why: agents and CI need a documented, repeatable way to provision and reach the app under test.

Agent discovery:

- Inspect CI/workflows and env files for `BASE_URL` / preview URL conventions.
- Check for **`plans/knowledge/policies/connect-to-test-env.policy.md`** (or frontmatter `workflow-id: connect-to-test-env`).
- Read **`## Environment Provision Strategy`** in `ai-test-instructions.md` if present.

Decide and record **in `connect-to-test-env.policy.md`** (then **`upsert-policy`**):

- **Local — Test Authoring** (`## Local Agent`): single agent-runnable **local up** command + **wait-for-healthy** criteria + URL mapping (`BASE_URL`, backends).
- **CI — Test Execution** (`## CI / Cloud`): persistent vs ephemeral (EaaS/Bunnyshell, Branch Management preview URLs, on-runner spin-up) per [`environment-management.md`](./environment-management.md).
- **Auth flows** (`## Auth flows`, when the product has sign-up / verify / OTP / MFA / reset): detect provider and existing test hooks; choose a ladder step; ask only for gaps; record provider, env/secret **names**, and setup/`storageState` paths. Full playbook: [`auth-flows.md`](./auth-flows.md). Do **not** plan hosted inboxes or rented SMS numbers.

If a legacy **`## Environment Provision Strategy`** exists in `ai-test-instructions.md`, migrate usable content into the policy rather than duplicating forever.

If no usable policy exists (and no legacy strategy to migrate), mark **Missing Config**, discuss with the user, and author/seed policy ([`create-policy.md`](./create-policy.md)) — **blocking** for env-dependent optional work (e.g. import `markScreenState`).

Full playbook when executing: [`connect-to-test-env.md`](./connect-to-test-env.md).

### Optional — Import existing plans

When the team already has requirements elsewhere — markdown outside the mapped **`plans/`** tree, or a tracker such as Jira, Linear or Azure DevOps (ask which, and how to reach it):

- Offer nested **`/testchimp import plans <folder>`** ([`import-plans.md`](./import-plans.md)) — **one approval** with the parent init plan.
- Or skip; user can run standalone later.

**Platform plans already exist, local folders empty (do not silently skip):** If **`import_plans`** is already **`PROJECT_INIT_ITEM_STATUS_DONE`** (or **`get-requirement-coverage`** / **`list-test-scenarios-for-scope`** then **`get-user-stories`** / **`get-test-scenarios`** show stories/scenarios on the project) **but** the mapped **`plans/stories`** and **`plans/scenarios`** trees have no `.md` files, **tell the user** and **offer to pull them down** into those folders. Do **not** treat empty local dirs as “nothing to import.” Pull-down steps: [`import-plans.md`](./import-plans.md)#platform-plans-present-local-folders-empty.

### Optional — Import existing tests

When the mapped SmartTests root looks **scaffold-only** (≤ 3 real `*.spec.{js,ts}` outside `setup/`) **and** other E2E exists elsewhere:

- Offer nested **`/testchimp import existing tests <folder>`** ([`import-existing-tests.md`](./import-existing-tests.md)) — **one approval**.
- If the mapped root already has a real suite: **N/A** or lightweight align-in-place (reporter/fixtures-first only) — do not re-ask full migration every run.
- Defer optional **`markScreenState`** until **Key Area 3** / connect-to-test-env is done.

### Phase 1 completion gate

- [ ] **Key Area 1** — platform comms verified (`get-eaas-config` not 401); signed-in project matches this repo; init status baseline read.
- [ ] **Key Area 2** — mapping state discovered; agent CLI path or fallback documented.
- [ ] **Key Area 3** — env strategy decided enough for Phase 2; connect-to-test-env policy gate satisfied or authoring planned.
- [ ] **Optional imports** — nested / skipped / **N/A** with one-line justification each.

---

## Phase 2 — Plan phase (three required areas + optionals)

Create **`## Init action items`** in the project-init **`.plan.md`** checklist (preferred) — or in an **existing** `ai-test-instructions.md` if the team already uses that file — with **`status`**: `pending | in_progress | done | skipped | deferred`. Do not create `ai-test-instructions.md` just for this checklist.

Your plan **must** include exactly these **three required** areas in order, plus optional items when applicable:

1. **Platform comms**
2. **Folder mapping** (includes scaffold / harness when needed)
3. **Connect to test environment**

Optional (when planned): **Import plans**, **Import tests**.

### Acceptance criteria

**Platform comms**

- `get-eaas-config` succeeds (not 401). Plugin / OAuth sessions use the consent-chosen project; a mismatch with this repo is resolved via Host MCP sign-in before continuing.
- `update-project-init-status` with `platform_comms: PROJECT_INIT_ITEM_STATUS_DONE` when complete. Verify the returned status.

**Folder mapping**

- Both `.testchimp-plans` and `.testchimp-tests` exist on disk (local scaffold is enough; a merge is optional).
- **`.testchimp/git-sync.yml`** is written with the agreed paths — **or**, when `get-git-folder-mapping` reports `gitConnectionKind: full`, **`get-git-folder-mapping`** reflects the agreed paths after **`update-git-folder-mapping`**.
- SmartTests scaffold matches [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md); deps installed at SmartTests root.
- `update-project-init-status` with `folder_mapping: PROJECT_INIT_ITEM_STATUS_DONE` when complete. Verify the returned status.

**Connect to test environment**

- **`connect-to-test-env.policy.md`** exists with local-up + health criteria (and CI/Cloud when applicable). Legacy Environment Provision Strategy in an **existing** `ai-test-instructions.md` may temporarily satisfy Missing Config until migrated — prefer the policy.
- `update-project-init-status` with `connect_to_test_env: PROJECT_INIT_ITEM_STATUS_DONE` when complete. Verify the returned status.

**Optional imports**

- Per [`import-plans.md`](./import-plans.md) / [`import-existing-tests.md`](./import-existing-tests.md); set `import_plans` / `import_tests` on platform when done.

After the plan is written, get **explicit user approval** before Phase 3.

### Phase 2 gate

- [ ] Three required areas (+ optionals) listed with acceptance criteria.
- [ ] User explicitly approved the plan.

---

## Phase 3 — Execution phase

Execute in order; after each area, verify acceptance criteria, call **`update-project-init-status`**, and update **`connect-to-test-env.policy.md`** for env decisions (upsert-policy). Update an existing `ai-test-instructions.md` only for legacy non-env notes / FAQ — do not create it for env.

**PR strategy:** Suggest a commit / PR (one combined or separate slices: mapping/scaffold, env docs). Default to separate PRs when slices are large. Branch prefix **`testchimp-`**. **Do not** pause Execute for “waiting on merge” — local files, `update-git-folder-mapping` and `update-project-init-status` do not require the PR to land first.

### 1. Platform comms

- Re-verify **`get-eaas-config`**.
- Mark `platform_comms: PROJECT_INIT_ITEM_STATUS_DONE` (full enum; verify the returned status).
- Ensure the plan ULID run already exists (first **`report-agent-action`** / mutating call with `workflowId: project-init`) — do not close with `ACTION_COMPLETED` until End state.

### 2. Folder mapping (+ scaffold / harness)

**CLI-first flow:**

1. **`get-git-folder-mapping`** — confirm or set target paths; note `gitConnectionKind`.
2. If markers missing — scaffold per [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md):
   - Marker files, `setup/` / `e2e` or `web/e2e` + `mobile/e2e` / `api/`, fixture barrels ([`fixture-usage.md`](./fixture-usage.md)).
   - **Web:** `@playwright/test` ≥ 1.59.0, `@testchimp/playwright`, `@testchimp/cli` devDep, [`template_playwright.config.js`](../assets/template_playwright.config.js).
   - **Mobile:** `mobilewright`, `@mobilewright/test` (same version), mobilewright config templates.
3. Record the mapping: **`update-git-folder-mapping`** when `gitConnectionKind` is `full` (do not wait for merge); otherwise write **`.testchimp/git-sync.yml`** and skip that call (see Key Area 2).
4. Confirm markers locally. Suggest commit / PR; continue if it is not merged. With a git connection (`full` or `ci_workflow`), set the **release branch** as in Key Area 2.
5. If **`plans/guide/SAMPLE_PLANS.md`** is missing, copy [`../assets/guide/SAMPLE_PLANS.md`](../assets/guide/SAMPLE_PLANS.md). Do **not** overwrite an existing guide, and never overwrite **`plans/stories/**`** or **`plans/scenarios/**`**. Existing story/scenario files keep their frontmatter `id:` values — do not re-create them or invent ids. That guide must **not** contain real or placeholder story/scenario ids. New stories and scenarios are created with **`create-user-story`** / **`create-test-scenario`**; write local files from the create response (the platform assigns the ids).
6. **If the platform already has plans and local `plans/stories` + `plans/scenarios` are empty:** do **not** skip. Tell the user and offer to pull them down — [`import-plans.md`](./import-plans.md)#platform-plans-present-local-folders-empty.

**Dependencies** (SmartTests root):

```bash
npm install @testchimp/playwright@latest
npm install -D @testchimp/cli@latest
# mobile additionally: npm install mobilewright @mobilewright/test
```

Mark `folder_mapping: PROJECT_INIT_ITEM_STATUS_DONE` when the markers exist and the mapping is recorded: `git-sync.yml` written (no full connection) or the platform mapping aligned (full connection). Verify the returned status.

### 3. Connect to test environment

Follow [`connect-to-test-env.md`](./connect-to-test-env.md) / [`environment-management.md`](./environment-management.md):

- Author or confirm **`connect-to-test-env.policy.md`** with Local Agent + CI / Cloud sections (local-up, wait-for-healthy, URL mapping). Call **`upsert-policy`**.
- Do **not** also invent **`## Environment Provision Strategy`** in a new `ai-test-instructions.md`. If that legacy file already has strategy content, migrate it into the policy.
- For ephemeral EaaS: confirm `get-eaas-config` payload; Bunnyshell / Branch Management as applicable.

Mark `connect_to_test_env: PROJECT_INIT_ITEM_STATUS_DONE` when strategy is documented and verified (or policy + local-up contract exists for later provisioning). Verify the returned status.

### 4. Optional — Import plans / Import tests

When approved in Phase 2:

- **Plans:** [`import-plans.md`](./import-plans.md) → `import_plans: PROJECT_INIT_ITEM_STATUS_DONE` (verify the returned status). If import is already complete on the platform but local `plans/stories` and `plans/scenarios` are empty, tell the user and offer the pull-down in that playbook — do not skip.
- **Tests:** [`import-existing-tests.md`](./import-existing-tests.md) → `import_tests: PROJECT_INIT_ITEM_STATUS_DONE` (verify the returned status); run `markScreenState` only after connect-to-test-env is ready.

### Phase 3 completion gate

Walk all required areas (+ optionals if planned):

- [ ] **Platform comms** — done + platform status updated.
- [ ] **Folder mapping** — markers and scaffold done, and `.testchimp/git-sync.yml` written (or the platform mapping set when the connection is full).
- [ ] **Connect to test env** — policy/strategy documented.
- [ ] **Optional imports** — done / skipped / N/A.

Call **`get-project-init-status`** — when `overall_complete` is true, project init is done.

---

## End state and completion rules

Project init is **complete** when:

- **`get-project-init-status`** reports `overall_complete: true` (all three required items **`PROJECT_INIT_ITEM_STATUS_DONE`**), **and**
- **`plans/knowledge/policies/connect-to-test-env.policy.md`** documents the env strategy (local-up / health / URLs; CI/Cloud as applicable) and has been upserted.

**Not required for completion:** CI test execution, team invites, `ai-test-instructions.md`, TrueCoverage, mocking plans, full seed endpoints, domain fixtures, ExploreChimp defaults — those land in later workflows (or remain optional legacy notes).

Before treating the run as done, **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** with `workflowId` / `entityIdentity` **`project-init`** and the plan ULID (`ACTION_COMPLETED` / `ACTION_FAILED`).

---

## Post-init guidance

- Hand back the next setup step ([`onboarding-next-step.md`](./onboarding-next-step.md)): usually **`/testchimp run-qa`**, then **`/testchimp create release`**.
- Later, under Suggested next steps: **`/testchimp setup mapped folder monitoring`** ([`mapped-folder-monitoring.md`](./mapped-folder-monitoring.md)), **`/testchimp configure execution of tests in CI`** ([`configure-ci-test-execution.md`](./configure-ci-test-execution.md)) and **`/testchimp invite team`** ([`invite-team.md`](./invite-team.md)).
- Each teammate: **`/testchimp connect-project`** once.
- If you hit a TestChimp bug or docs gap during this run, you may call **`send-feedback`** after telling the user what you will send and why. Do not send a ritual end-of-init report. If they decline that tool, finish the summary and stop.
- TrueCoverage: **`/testchimp setup truecoverage`** / **`/testchimp instrument`** when the team opts in.
- Ongoing: **`/testchimp upkeep`**; optional **`/testchimp cleanup`**.

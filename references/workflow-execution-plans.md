# Workflow execution plans (canonical)

Moved from `SKILL.md`. Every catalog workflow (and **`init`**) that has a Plan phase **must** persist a plan file, upload it to the platform, seek approval, then execute only the approved plan. Compact always-on sequence stays in `SKILL.md`.

### Workflow execution plans (canonical)

Every catalog workflow (and **`init`**) that has a Plan phase **must** persist a plan file, upload it to the platform, seek approval, then execute only the approved plan.

**Layout (under mapped plans root):**

```text
<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/<workflow-id>/<workflow_execution_id>.plan.md
```

Examples: `knowledge/workflow_plans/run-qa/01KXY….plan.md`, `knowledge/workflow_plans/implement/01KXY….plan.md`, `knowledge/workflow_plans/upkeep/01KXY….plan.md`.

Platform filetype: **`WORKFLOW_EXECUTION_PLAN`** (extension **`.plan.md`**). Embeddings are eventual (queued like story/scenario), not blocking on upsert.

**Reading a named plan (platform first, CLI ≥ 0.1.32):** When the prompt names a plan file — `plan file: …`, `knowledge/workflow_plans/**/*.plan.md`, Continue Locally (`/testchimp continue working on the workflow execution id - <id>. plan file: <path>`), or `/testchimp implement <plan.md>` — **fetch from the platform before the repo**:

1. Call MCP/CLI **`get-plans-support-file`** with `filePath` relative to the mapped plans root (strip a leading `plans/` if present).
2. If `found: true` and `content` is non-empty, write it to the mapped local path (create parent dirs as needed). **That is the plan of record**, even if a local file already exists (UI edits may not be committed).
3. If `found: false` or the tool is unavailable, fall back to reading the repo file.
4. Reuse the `workflow_execution_id` from the path/prompt — **do not mint a second ULID**.

**Hard sequence (blocking):**

1. **Open the run (BLOCKING)** — Resolve **`workflow_execution_id`**: if the invoking prompt already includes **`--workflow-execution-id <ulid>`** (also accept `--workflow-execution-id=<ulid>` / `workflow-execution-id: <ulid>`), **reuse that id — do not mint a second ULID**. Otherwise mint one **ULID** with **`npx --yes ulid`** ([`agent-quick-answers.md`](agent-quick-answers.md)). **Immediately** call **`report-agent-action`** with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity` / `workflowId` = catalog id (e.g. `project-init`, `run-qa`). That creates the `workflow_executions` row as `RUNNING` without closing it (a plan upsert alone does **not** create a platform workflow execution). Prefer this over a legacy first-row `POLICY`+`ANALYZED`.
2. **Plan (local file — required)** — **Write** the plan markdown to disk at the path above (create parent dirs). Do **not** skip the local write even when upserting to the platform — ChimpHands **Files changed**, PR review, and teammates need the worktree file.
3. **Upsert to platform (BLOCKING — plan-done)** — Call MCP/CLI **`upsert-plans-support-file`** with:
   - `filePath`: path **relative to the mapped plans root** (e.g. `knowledge/workflow_plans/run-qa/<ulid>.plan.md`)
   - `content`: full markdown (including frontmatter; non-empty) — **same bytes as the local file**
   - Prefer the canonical **`.plan.md`** name. Under `workflow_plans/`, the platform coerces `*_plan.md` / bare `.md` → `.plan.md` and returns the canonical `filePath` + `filetype: WORKFLOW_EXECUTION_PLAN`.
   - Do **not** start Execute until this succeeds (needed for cloud agents that cannot rely on git commit/push).
   - Upsert **does not replace** the local write. Local file **and** upsert are both required.
   - When `PlanApproved` is still pending, the platform parks the execution as **`PLANNED`** (launchpad: awaiting approval). Already-approved frontmatter (`yes` / `auto` / `policy-non-interactive`) moves the run to **`PLAN_APPROVED`** (launchpad: waiting for agent to complete).
4. **Seek approval** — Resolve in this **order**:
   - **`--mode=non-interactive`** in the prompt (also accept `--mode non-interactive` / `mode=non-interactive`) → **do not pause**. Set `PlanApproved: yes`, **`ApprovedBy: auto`**, re-upsert the plan (**blocking**), then continue to Execute. After Execute, **open a PR** (see Execution Mode).
   - Else if the prompt says the plan was **user-approved after a prior planning run** (platform Automation plan-Approve re-invoke) and includes the full approved plan body → treat as already approved: set `PlanApproved: yes`, **`ApprovedBy: platform-user`**, **re-upsert (blocking)**, Execute that plan (still with `--mode=non-interactive` on that second invoke).
   - Else if policy **`allow-execute-without-approval: true`** → **do not pause**. Set `PlanApproved: policy-non-interactive`, **re-upsert (blocking)**, Execute (PR only if the playbook/user asked for one).
   - Else → **pause** for **explicit user approval**. On consent: **before any Execute work**, (1) set `PlanApproved: yes` on the local plan (optionally `ApprovedBy: <user>`), (2) **`upsert-plans-support-file` again with that content (BLOCKING)**. That re-upsert is what moves the platform run **`PLANNED` → `PLAN_APPROVED`** (launchpad: waiting for agent to complete execution). **Do not** start Execute, mutate stories/scenarios/tests, or call other MCP tools until that second upsert succeeds — chat consent alone does not update launchpad.
     - **Cloud / Workflow Automation plan-only invoke:** when the prompt omits `--mode` **and** instructs **stop after plan upsert — do not Execute**, write + upsert the plan, then **stop** (do not wait for chat approval and do not Execute). The platform will re-invoke with `--mode=non-interactive` after a human Approves.
5. **Execute** — Only after step 4’s approved re-upsert. Reuse the same `workflow_execution_id` for `report-agent-action` / `agentTraceability`. On mutating CRUDs (`upsert-issue`, story/scenario create/update), pass **inline `agentTraceability`** (workflow id + ULID + git/actor/branch). Close with `ACTION_COMPLETED` / `ACTION_FAILED`.
6. **Report (BLOCKING before “done”)** — Run **[Report workflow execution](policies-and-traceability.md#report-workflow-execution)**: reconcile ledger → emit any missing mutation reports → **`ACTION_COMPLETED`** (or **`ACTION_FAILED`**) with `entity_type: WORKFLOW` and `entity_identity: <workflow_id>`. Nested subflows skip their own completion; the parent closes once. Plan-only / stop-after-upsert invokes do **not** complete.

**Required YAML frontmatter** (preserve agent keys; do not strip):

```yaml
---
workflow_id: <catalog-id>          # e.g. run-qa, upkeep, implement, fix-issue
workflow_execution_id: <ulid>
LastRunOnCommit: <git-sha>         # HEAD when the plan was last written/updated
PlanApproved: pending              # pending | yes | no | policy-non-interactive
ApprovedBy:                        # omit until approved; "auto" when --mode=non-interactive
---
```

Optional: `ExecuteStatus: pending|in_progress|complete`. Maintain a **done/not-done checklist** in the body so reruns/resume are deterministic.

**Nested subflows** (e.g. `create-tests` under `run-qa`): do **not** start a second Plan → approve → Execute cycle or a second plan file — use the parent plan path and `workflow_execution_id`.

**Legacy paths (pre-1.0.7):** `knowledge/branch_test_plans/branch_<slug>.md` and `knowledge/evolve_plans/plan_<date>_<nn>.md` may still exist in repos. Prefer **`workflow_plans/`** for new runs; do not invent a third layout.

See [`references/run-qa.md`](run-qa.md), [`references/upkeep.md`](upkeep.md), and [`references/policies-and-traceability.md`](policies-and-traceability.md).

Environment provisioning contract: persist the test-env strategy in **`plans/knowledge/policies/connect-to-test-env.policy.md`** (`## Local Agent` for authoring; `## CI / Cloud` for ChimpHands / GHA) and call **`upsert-policy`**; read `ai-test-instructions.md` → `## Environment Provision Strategy` only when that file already exists, and never create it for env connectivity. During **`/testchimp test`** / **`evolve`**, reading the resolved policy is a **hard prerequisite** before Analyze/Plan and again before Execute ([Binding: test-env contract](run-qa.md#binding-test-env-contract-policy-and-legacy-faq)); bring the environment up and wait until healthy before authoring or executing tests.

**Backend / seed changes: restart or reprovision the app-under-test.** Do not assume a running stack includes new tests, fixtures, seed/teardown/read routes, or backend config/flag changes. Local: tear down and bring the stack back up (or restart the affected services). Cloud / SaaS / EaaS: environments usually build from the branch at `HEAD`, so **commit and push** before reprovisioning to avoid deploying stale code. See [`references/seeding-endpoints.md`](seeding-endpoints.md) and [`references/environment-management.md`](environment-management.md).


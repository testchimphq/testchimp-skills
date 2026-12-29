# Workflow execution plan layout, template and lookup

Read this file when a catalog workflow (or **`init`**) writes a plan, and when the prompt names a plan file.

## Layout (under mapped plans root)

**Layout (under mapped plans root):**

```text
<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/<workflow-id>/<workflow_execution_id>.plan.md
```

Examples: `knowledge/workflow_plans/run-qa/01KXY….plan.md`, `knowledge/workflow_plans/implement/01KXY….plan.md`, `knowledge/workflow_plans/upkeep/01KXY….plan.md`.

Platform filetype: **`WORKFLOW_EXECUTION_PLAN`** (extension **`.plan.md`**). Embeddings are eventual (queued like story/scenario), not blocking on upsert.

## Reading a named plan (platform first, CLI ≥ 0.1.32)

**Reading a named plan (platform first, CLI ≥ 0.1.32):** When the prompt names a plan file — `plan file: …`, `knowledge/workflow_plans/**/*.plan.md`, Continue Locally (`/testchimp continue working on the workflow execution id - <id>. plan file: <path>`), or `/testchimp implement <plan.md>` — **fetch from the platform before the repo**:

1. Call MCP/CLI **`get-plans-support-file`** with `filePath` relative to the mapped plans root (strip a leading `plans/` if present).
2. If `found: true` and `content` is non-empty, write it to the mapped local path (create parent dirs as needed). **That is the plan of record**, even if a local file already exists (UI edits may not be committed).
3. If `found: false` or the tool is unavailable, fall back to reading the repo file.
4. Reuse the `workflow_execution_id` from the path/prompt — **do not mint a second ULID**.

## Required YAML frontmatter (preserve agent keys; do not strip)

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

## Legacy paths (pre-1.0.7)

**Legacy paths (pre-1.0.7):** `knowledge/branch_test_plans/branch_<slug>.md` and `knowledge/evolve_plans/plan_<date>_<nn>.md` may still exist in repos. Prefer **`workflow_plans/`** for new runs; do not invent a third layout.

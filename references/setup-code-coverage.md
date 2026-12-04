# /testchimp setup code coverage

> **Plan → approve → execute → report:** When this workflow runs **standalone**, write `knowledge/workflow_plans/setup-code-coverage/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), then require explicit user approval before Execute (unless `--mode=non-interactive` or policy `allow-execute-without-approval`). Before finishing standalone, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `setup-code-coverage`). See [`policies-and-traceability.md`](./policies-and-traceability.md).

**Workflow id:** `setup-code-coverage` (also **`/testchimp setup code coverage`**; Claude Code menu alias **`/testchimp:setup-code-coverage`**). Not a composite subflow of `run-qa` or `upkeep`.

**Code coverage** (change coverage) answers, per release: *which functions changed since the prior release, and did the end-to-end tests run them?* This playbook sets up the first half: the **release change set**. Test-side coverage collection is not available yet; until it ships, every changed function shows as **Not measured yet** on the release page.

## What leaves the machine

Source is read from **git objects on the developer's or CI machine**. Only these are uploaded: function name and signature, file path, line numbers, and two hashes. **Never source code.** Say this to the user in the plan.

## Scope (say these in the plan)

- Languages: TypeScript / JavaScript (React, Next.js, Node, Angular), Java, Python, C#. Not Go, Kotlin, Scala, Vue, Svelte, Razor.
- Committed code only: a dirty working tree is never read.
- A release with no prior release counts every function as changed.

## Preamble

1. Run the **Preamble checks** from [`SKILL.md`](../SKILL.md) (CLI ≥ the version in [`version-matrix.md`](./version-matrix.md)).
2. Mint (or reuse) the `workflow_execution_id` and call **`report-agent-action`** with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity: setup-code-coverage`.

## Steps

1. **Find the components.** One per deployable (web app, each backend service). For each: a `name` (letters, digits, `.`, `_`, `-`), and `sourceRoots` (repo-relative folders that hold its source). Monorepo: one component per app or service. Single app: one component whose root is the source folder. Skip generated code, vendored code and test folders; tests, `node_modules`, build output and `.d.ts` files are already excluded by default.
2. **Write `.testchimp/coverage.json`** (commit it; it holds no secrets):

   ```json
   {
     "schemaVersion": 1,
     "components": [
       { "name": "web", "language": "typescript", "sourceRoots": ["apps/web"] },
       { "name": "orders", "language": "java", "sourceRoots": ["services/orders/src/main/java"] }
     ]
   }
   ```

   Do not add `collectors` yet.
3. **Install the scanner:** `npm i -D @testchimp/code-coverage` (any project; it is only loaded by `coverage release-scan`).
4. **Dry run** at the current commit: `testchimp coverage release-scan --release dry-run --first-release --dry-run`. Show the user the counts. A count of 0 means a `sourceRoots` path is wrong; thousands is normal for a first release.
5. **CI (optional but recommended).** Add a step that runs after the release is created, with `fetch-depth: 0` on checkout (the prior release's commit must be present):

   ```
   testchimp coverage release-scan --release "$RELEASE" --head-sha "$GITHUB_SHA" --prior-sha "$PRIOR_SHA"
   ```

   A restricted CI key needs the scope **`ci_code_coverage_ingest`** and cannot read the release, so pass both shas. See [`restricted-git-sync.md`](./restricted-git-sync.md) for CI keys.
6. **Verify:** after a real `/testchimp create release`, `testchimp get-release-code-coverage --release <label> --limit 20` returns `changeSetStatus: CODE_CHANGE_SET_AVAILABLE`.

## Close

Report what was written, the dry-run counts, and that test-side coverage is not collected yet. Run **Report workflow execution** (`ACTION_COMPLETED`).

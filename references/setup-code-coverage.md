# /testchimp setup code coverage

> **Plan → approve → execute → report:** When this workflow runs **standalone**, write `knowledge/workflow_plans/setup-code-coverage/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), then require explicit user approval before Execute (unless `--mode=non-interactive` or policy `allow-execute-without-approval`). Before finishing standalone, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `setup-code-coverage`). See [`policies-and-traceability.md`](./policies-and-traceability.md).

**Workflow id:** `setup-code-coverage` (also **`/testchimp setup code coverage`**; Claude Code menu alias **`/testchimp:setup-code-coverage`**). Not a composite subflow of `run-qa` or `upkeep`.

**Code coverage** (change coverage) answers, per release: *which functions changed since the prior release, and did the end-to-end tests run them?* This playbook sets up both halves: the **release change set** (steps 1–6) and **test-side collection** (steps 7–10). Until collection runs, every changed function shows as **Not measured yet** on the release page.

## What leaves the machine

Source is read from **git objects on the developer's or CI machine**. Only these are uploaded: function name and signature, file path, line numbers, and two hashes. **Never source code.** Test-side collection reads coverage counters on the test machine and uploads only function ids, hashes and line numbers. Say this to the user in the plan.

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

   Add `collectors` in step 7.
3. **Install the scanner:** `npm i -D @testchimp/code-coverage` (any project; it is only loaded by `coverage release-scan`).
4. **Dry run** at the current commit: `testchimp coverage release-scan --release dry-run --first-release --dry-run`. Show the user the counts. A count of 0 means a `sourceRoots` path is wrong; thousands is normal for a first release.
   **Baseline:** the first scan that is applied for a project must be a full inventory, because later scans only upload what changed. Run `testchimp coverage release-scan --release <label> --scope all` once for the first release. Releases form a chain: each later `--scope changed` scan must start at the commit the previous scanned release ended at, otherwise the release page shows "gap" and nothing is applied until another `--scope all` scan resyncs it. Only the latest scanned release can be scanned again.
5. **CI (optional but recommended).** Add a step that runs after the release is created, with `fetch-depth: 0` on checkout (the prior release's commit must be present):

   ```
   testchimp coverage release-scan --release "$RELEASE" --head-sha "$GITHUB_SHA" --prior-sha "$PRIOR_SHA"
   ```

   A restricted CI key needs the scope **`ci_code_coverage_ingest`** and cannot read the release, so pass both shas. See [`restricted-git-sync.md`](./restricted-git-sync.md) for CI keys.
6. **Verify:** after a real `/testchimp create release` (which confirms reporting scope once, then runs `coverage release-scan --scope …` when this config exists and the org has `CODE_COVERAGE` — do not ask the user to run the scan separately), `testchimp get-code-coverage --release <label> --scope changed --limit 20` returns `changeSetStatus: CODE_CHANGE_SET_AVAILABLE`. `CODE_CHANGE_SET_NEEDS_BASELINE` or `CODE_CHANGE_SET_GAP` (with `changeSetMessage`) means run `testchimp coverage release-scan --release <label> --scope all`. (`get-release-code-coverage` remains a deprecated CHANGED-only alias.)

7. **Add collectors** to each component (what measures it). Frontend coverage is per test; backend coverage is per Playwright run (one batch). Chromium only for the browser.

   | Component | Collector |
   |---|---|
   | React / Angular / Next client | `{ "type": "browser", "sourceMaps": { "from": "served" } }` (`inline` or `{ "from": "disk", "dir": "dist" }` when maps are not served). Pass the build commit: `"buildSha": { "from": "meta" }` with `<meta name="testchimp-build-sha" content="$GIT_SHA">`, or `head` when tests run on the tree you built |
   | Node / Next server | `{ "type": "node-inspector", "endpoints": ["127.0.0.1:9229"] }`; start the server with `node --inspect=127.0.0.1:9229` (Next: `NODE_OPTIONS=--inspect=127.0.0.1:9229`, one port per process you want measured) |
   | Java (Spring) | `{ "type": "jacoco-tcp", "endpoint": "127.0.0.1:6300", "classesDir": "…" }`; start the **QA SUT JVM** (the process behind the suite’s `BASE_URL` / backend URL) with `-javaagent:jacocoagent.jar=output=tcpserver,address=127.0.0.1,port=6300`. **`classesDir` must be the bytecode that JVM loaded** (same image/build). Host `build/classes` against a Docker image is a common miss: `coverage doctor` / the reporter then report stale classes and **SERVER coverage is dropped**. Fix by pointing `classesDir` at the image build output, mounting it, or extracting classes from the running container before the suite. The CLI jar is downloaded once and checked against a pinned digest |
   | Python | `{ "type": "coverage-py", "dataDir": ".testchimp/py" }`; start the server fresh per run with `coverage run --parallel-mode --data-file=.testchimp/py/.coverage --source=<root> -m <server>`, then run `testchimp coverage collect --batch <id>` after it exits |
   | .NET | `{ "type": "dotnet-coverage", "sessionId": "..." }` (experimental, not yet verified against a live server) |

   Server `buildSha` defaults to `head` (the server runs the checked-out commit); use `env` or `url` when it runs an image built elsewhere. **`meta` is browser only.** Bind inspector and JaCoCo ports to `127.0.0.1`; inside a container publish them as `-p 127.0.0.1:9229:9229`. Never expose them beyond the machine.
8. **Turn it on for the test run:** `@testchimp/playwright` reporter with `TESTCHIMP_CODE_COVERAGE=1` (needs a release of the reporter that includes code coverage), and `npm i -D @testchimp/code-coverage`. Also add `globalTeardown: require.resolve('@testchimp/playwright/coverage-teardown')` to `playwright.config.ts` (chain it if one already exists): it reads server counters before Playwright stops the `webServer`, so without it backend coverage can be lost. The reporter opens the batch, collects, uploads and closes. Change coverage is a Growth plan feature (included in the free trial); on other plans the upload is refused with a 403 and the reporter and CLI say so. Set `TESTCHIMP_COVERAGE_SHARED=1` when other runs use the same server (counters are then not reset and the batch is flagged).
9. **Wire the QA stack in `connect-to-test-env.policy.md`:** how to start the SUT **with** server agents (JaCoCo / inspector ports matching `coverage.json`), and that suite `BASE_URL` / backend URL must hit **that** process — not a remote shared env without agents. Control-plane uploads (`TESTCHIMP_BACKEND_URL`) may still point at TestChimp Cloud; collectors measure the SUT only.
10. **Check:** with the QA stack up, `testchimp coverage doctor` must be clean (exit 0). JaCoCo now verifies **classesDir matches the running agent** (not only “dir exists”). Any `ERROR` → fix before create-release / execute-tests.
11. **Verify:** commit, run the E2E suite once against that SUT with `TESTCHIMP_CODE_COVERAGE=1`, then `testchimp get-code-coverage --release <label>` shows states other than `UNMEASURED`, and exercised backend paths are not stuck as all-`NOT_EXECUTED` from a stale collector. A dirty working tree under a source root marks the batch **DIRTY** and it does not count: commit first.

## Close

Report what was written, the dry-run counts, which collectors were added and the doctor result. Run **Report workflow execution** (`ACTION_COMPLETED`).

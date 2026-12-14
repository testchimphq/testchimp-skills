# /testchimp setup code coverage

> **Plan → approve → execute → report:** When this workflow runs **standalone**, write `knowledge/workflow_plans/setup-code-coverage/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), then require explicit user approval before Execute (unless `--mode=non-interactive` or policy `allow-execute-without-approval`). Before finishing standalone, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `setup-code-coverage`). See [`policies-and-traceability.md`](./policies-and-traceability.md).

**Workflow id:** `setup-code-coverage` (also **`/testchimp setup code coverage`**; Claude Code menu alias **`/testchimp:setup-code-coverage`**). Not a composite subflow of `run-qa` or `upkeep`.

**Code coverage** (change coverage) answers, per release: *which functions changed since the prior release, and did the end-to-end tests run them?* This playbook sets up both halves: the **release change set** (steps 1–6) and **test-side collection** (steps 7–10). Until collection runs, every changed function shows as **Not measured yet** on the release page.

## What leaves the machine

Source is read from **git objects on the developer's or CI machine**. Only these are uploaded: function name and signature, file path, line numbers, and two hashes. **Never source code.** Test-side collection reads coverage counters on the test machine and uploads only function ids, hashes and line numbers. Say this to the user in the plan.

## Scope (say these in the plan)

- Languages: TypeScript / JavaScript (React, Next.js, Node, Angular), Java, Python, C#, Go. Not Rust, Kotlin, Scala, Vue, Svelte, Razor.
- Committed code only: a dirty working tree is never read.
- A release with no prior release counts every function as changed.

## Preamble

1. Run the **Preamble checks** from [`SKILL.md`](../SKILL.md) (CLI ≥ the version in [`version-matrix.md`](./version-matrix.md)).
2. Mint (or reuse) the `workflow_execution_id` and call **`report-agent-action`** with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity: setup-code-coverage`.

## Steps

1. **Find the components.** One per deployable (web app, each backend service). For each: a `name` (letters, digits, `.`, `_`, `-`), and `sourceRoots` (repo-relative folders that hold its source). Monorepo: one component per app or service. Single app: one component whose root is the source folder. Skip generated code, vendored code and test folders; tests, `node_modules`, build output and `.d.ts` files are already excluded by default. **Go:** a `go.mod` (or `go.work`) marks a Go component. Use the module folder (or the service folder that holds the `main` package) as `sourceRoots`, with `"language": "go"`. `*_test.go`, `vendor/`, `testdata/` and `// Code generated ... DO NOT EDIT.` files are excluded by default. Note the module path from `go.mod`: step 7 needs it for the build command.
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

   Add `collectors` in step 7. For a Go service, the component looks like `{ "name": "api", "language": "go", "sourceRoots": ["server"] }`.
3. **Install the scanner:** `npm i -D @testchimp/code-coverage` (any project; it is only loaded by `coverage release-scan`).
4. **Dry run** at the current commit: `testchimp coverage release-scan --release dry-run --first-release --dry-run`. Show the user the counts. A count of 0 means a `sourceRoots` path is wrong; thousands is normal for a first release.
   **Baseline:** the first scan that is applied for a project must be a full inventory, because later scans only upload what changed. Run `testchimp coverage release-scan --release <label> --scope all` once for the first release. Releases form a chain: each later `--scope changed` scan must start at the commit the previous scanned release ended at, otherwise the release page shows "gap" and nothing is applied until another `--scope all` scan resyncs it. Only the latest scanned release can be scanned again.
   **4a. Adding a new language to a project that already has scanned releases.** If the project already has at least one scanned release and this setup adds the first component of a language the project did not have before (for example the first Go component), run `testchimp coverage release-scan --release <latest label> --scope all` once, where `<latest label>` is the latest scanned release (only the latest scanned release can be scanned again). Otherwise the unchanged functions of the new language are missing from the "all code" view; changed ones would still appear. Skip this when the project has no scanned release yet (the baseline above already covers it). Skip it for a language the project already had.
5. **CI (optional but recommended).** Add a step that runs after the release is created, with `fetch-depth: 0` on checkout (the prior release's commit must be present):

   ```
   testchimp coverage release-scan --release "$RELEASE" --head-sha "$GITHUB_SHA" --prior-sha "$PRIOR_SHA"
   ```

   A restricted CI key needs the scope **`ci_code_coverage_ingest`** and cannot read the release, so pass both shas. See [`restricted-git-sync.md`](./restricted-git-sync.md) for CI keys.
6. **Verify:** after a real `/testchimp create release` (which runs `coverage release-scan` with the default upload when this config exists and the org has `CODE_COVERAGE` — do not ask the user to run the scan separately), `testchimp get-code-coverage --release <label> --limit 20` (changed functions; add `--scope all` to list every function alive at the release) returns `changeSetStatus: CODE_CHANGE_SET_AVAILABLE`. `CODE_CHANGE_SET_NEEDS_BASELINE` or `CODE_CHANGE_SET_GAP` (with `changeSetMessage`) means run `testchimp coverage release-scan --release <label> --scope all`. (`get-release-code-coverage` remains a deprecated CHANGED-only alias.) Coverage is measured for every function the tests run, changed or not: `--scope` on `release-scan` only decides what is uploaded, and on `get-code-coverage` only what is listed.

7. **Add collectors** to each component (what measures it). Frontend coverage is per test; backend coverage is per Playwright run (one batch). Chromium only for the browser.

   | Component | Collector (host SUT) | Containerized / Docker Compose SUT |
   |---|---|---|
   | React / Angular / Next client | `{ "type": "browser", "sourceMaps": { "from": "served" } }` (`inline` or `{ "from": "disk", "dir": "dist" }` when maps are not served). Pass the build commit: `"buildSha": { "from": "meta" }` with `<meta name="testchimp-build-sha" content="$GIT_SHA">`, or `head` when tests run on the tree you built | Same: Chromium reads scripts/maps over HTTP from `BASE_URL` |
   | Node / Next / Express server | `{ "type": "node-inspector", "endpoints": ["127.0.0.1:9229"] }`; start the server with `node --inspect=127.0.0.1:9229` (Next: `NODE_OPTIONS=--inspect=127.0.0.1:9229`, one port per process you want measured) | Inside container run `NODE_OPTIONS=--inspect=0.0.0.0:9229` (must be `0.0.0.0` inside container so Docker port forwarding reaches it), publish `-p 127.0.0.1:9229:9229` on host, emit inline source maps (`"inlineSourceMap": true` in `tsconfig.json` + `"sourceMaps": { "from": "inline" }`, or disk maps), and map container paths to the repo with `"pathMap": { "/app": "<service-source-root>" }` |
   | Java (Spring) | `{ "type": "jacoco-tcp", "endpoint": "127.0.0.1:6300", "classesDir": "…" }`; start the **QA SUT JVM** with `-javaagent:jacocoagent.jar=output=tcpserver,address=127.0.0.1,port=6300` | Inside container run `-javaagent:/jacoco/jacocoagent.jar=output=tcpserver,address=0.0.0.0,port=6300`, publish `-p 127.0.0.1:6300:6300`, and set `"container": "compose:<compose-file>:<service>"` + `"containerClassesPath": "/app/app.jar"` (plus optional `"containerIncludeJars": ["my-lib-*.jar"]` for workspace JARs in `BOOT-INF/lib`) so bytecode is extracted directly from the running container — never drifting from host `build/classes` |
   | Python | `{ "type": "coverage-py", "dataDir": ".testchimp/py/<svc>" }`; start fresh per run with `coverage run --parallel-mode --data-file=.testchimp/py/<svc>/.coverage --source=<root> -m <server>`, then run `testchimp coverage collect --batch <id>` after it exits | Bind-mount `.testchimp/py/<svc>:/cov`, start container with `coverage run --parallel-mode --data-file=/cov/.coverage` (`[run] sigterm = true`), set `"pathMap": { "/app": "<service-source-root>" }` (and optional `"container": "compose:<service>"`, `"containerDataDir": "/cov"`), stop cleanly (`docker compose stop`), then run `testchimp coverage collect --batch <id>` |
   | Go | Live: `{ "type": "go-cover", "mode": "live", "endpoint": "127.0.0.1:7777" }`; build with `go build -cover -covermode=atomic -coverpkg=<module>/...`, add the blank import `_ "github.com/TestChimp/testchimp-go-cover/autostart"`, start with `TESTCHIMP_COVER_ADDR=127.0.0.1:7777`. Deferred: `{ "type": "go-cover", "mode": "deferred", "coverDir": ".testchimp/go/<svc>" }`, start with `GOCOVERDIR=.testchimp/go/<svc>` (an existing, empty folder), stop cleanly, then `testchimp coverage collect --batch <id>` | Inside the container set `TESTCHIMP_COVER_ADDR=0.0.0.0:7777` **and** `TESTCHIMP_COVER_ALLOW_NONLOOPBACK=1`, publish `-p 127.0.0.1:7777:7777`. Deferred: bind-mount `.testchimp/go/<svc>:/cov` with `GOCOVERDIR=/cov` (`coverDir` stays required; or add `"container": "compose:<compose-file>:<service>"` + `"containerCoverDir": "/cov"` next to it, and the data is then copied out of the container), `docker compose stop`, then `testchimp coverage collect --batch <id>` |
   | .NET | `{ "type": "dotnet-coverage", "sessionId": "..." }` | Either **live container mode**: `{ "type": "dotnet-coverage", "mode": "live", "sessionId": "tc", "container": "compose:<service>", "pathMap": { "/src": "<service-source-root>" } }` (container runs `dotnet-coverage collect --server-mode --session-id tc -- dotnet MyApp.dll`), or **deferred Cobertura mode**: `{ "type": "dotnet-coverage", "mode": "deferred", "reportPath": ".testchimp/dotnet/<svc>/cobertura.xml", "pathMap": { "/src": "<service-source-root>" } }` (bind-mount `.testchimp/dotnet/<svc>:/cov`, run `dotnet-coverage collect -f cobertura -o /cov/cobertura.xml -- dotnet MyApp.dll`, stop cleanly, then `testchimp coverage collect --batch <id>`) |

   **Go backend notes** (the Go row above):
   - **Live mode (per-run reset and snapshot):** build the server instrumented with `go build -cover -covermode=atomic -coverpkg=<module>/... -o server .` (Go 1.20 or later; `<module>` is the module path from `go.mod`; `atomic` is required because the reset refuses other modes). Add the helper to the server: `go get github.com/TestChimp/testchimp-go-cover` and one blank import in the `main` package, `_ "github.com/TestChimp/testchimp-go-cover/autostart"`. Start the server with `TESTCHIMP_COVER_ADDR=127.0.0.1:7777`; the helper does nothing when that variable is unset. Use `Start()` or the blank import for the loopback guarantee: `Handler()` mounted on the app's own mux skips the loopback rule, so do not use it unless that mux is already private.
   - **Deferred mode (no helper):** build with `-cover` (same flags), start with `GOCOVERDIR=<dir>`, and add `{ "type": "go-cover", "mode": "deferred", "coverDir": "<dir>" }`. Counters are written only when the server exits cleanly: it must handle SIGTERM (for example `signal.NotifyContext`) and return from `main`, or call `os.Exit`. In Playwright set `webServer.gracefulShutdown: { signal: 'SIGTERM', timeout: 3000 }`. A server that is SIGKILLed or ignores SIGTERM reports `CODE_COLLECTOR_NOT_COLLECTED`, not zero coverage. Run `testchimp coverage collect --batch <id>` after it exits.
   - **Live-mode caveat, say it in the plan:** the reset zeroes every counter, including those of `init()` and startup code in `main`. Treat `init()` and `main()` setup as not evaluable in live mode (they show as not executed). Use deferred mode if startup code must count.
   - **Docker:** bind the helper to `0.0.0.0` inside the container and set `TESTCHIMP_COVER_ALLOW_NONLOOPBACK=1` (it refuses a non-loopback address without it). Publish only to loopback on the host: `-p 127.0.0.1:7777:7777`. Deferred in Docker: bind-mount a folder for `GOCOVERDIR` and set `coverDir` to it. `coverDir` is required in deferred mode even when the data is read from the container: to read it from the container instead, also set `"container": "compose:<compose-file>:<service>"` with `"containerCoverDir": "/cov"` (both together; `collect` then copies from the container and does not read `coverDir`), stop the container cleanly (`docker compose stop`), then run `testchimp coverage collect --batch <id>`.

   Server `buildSha` defaults to `head` (the server runs the checked-out commit); use `env` or `url` when it runs an image built elsewhere. **`meta` is browser only.**
   **Container port safety:** inside a container bind inspector / JaCoCo to `0.0.0.0`, and on the host **always** publish to loopback (`-p 127.0.0.1:9229:9229`, `-p 127.0.0.1:6300:6300`). Never publish unauthenticated debug/agent ports on `0.0.0.0` on the host.
8. **Turn it on for the test run:** `@testchimp/playwright` reporter with `TESTCHIMP_CODE_COVERAGE=1` (needs `@testchimp/playwright` ≥ 0.5.0; ≥ 0.6.0 for a `go-cover` collector), and `npm i -D @testchimp/code-coverage`. Also add `globalTeardown: require.resolve('@testchimp/playwright/coverage-teardown')` to `playwright.config.ts` (chain it if one already exists): it reads server counters before Playwright stops the `webServer`, so without it backend coverage can be lost. The reporter opens the batch, collects, uploads and closes. Change coverage is a Growth plan feature (included in the free trial); on other plans the upload is refused with a 403 and the reporter and CLI say so. Set `TESTCHIMP_COVERAGE_SHARED=1` when other runs use the same server (counters are then not reset and the batch is flagged).
9. **Wire the QA stack in `connect-to-test-env.policy.md`:** how to start the SUT **with** server agents (JaCoCo / inspector ports matching `coverage.json`, container `pathMap` / `containerClassesPath` / bind mounts for deferred collectors), and that suite `BASE_URL` / backend URL must hit **that** process — not a remote shared env without agents. Control-plane uploads (`TESTCHIMP_BACKEND_URL`) may still point at TestChimp Cloud; collectors measure the SUT only.
10. **Check:** with the QA stack up, `testchimp coverage doctor` must be clean (exit 0). Doctor verifies:
    - Node inspector reachability **and** non-destructive script/source-map/`pathMap` resolution onto `sourceRoots` (catches `file:///app/...` container path mismatches before running tests).
    - JaCoCo TCP reachability and **`classesDir` or extracted `container` bytecode matching the running agent**.
    - Container liveness and tool availability for containerized `.NET` and `coverage.py`.
    - `go-cover`: live mode reads the helper's status (a binary built without `-cover`, or without `-covermode=atomic`, is reported); deferred mode checks that `go` is installed and warns about graceful shutdown.
    Any `ERROR` → fix before create-release / execute-tests.
11. **Verify:** commit, run the E2E suite once against that SUT with `TESTCHIMP_CODE_COVERAGE=1`, then `testchimp get-code-coverage --release <label>` shows states other than `UNMEASURED`, and exercised backend paths are not stuck as all-`NOT_EXECUTED` from a stale collector. A dirty working tree under a source root marks the batch **DIRTY** and it does not count: commit first.

## Close

Report what was written, the dry-run counts, which collectors were added and the doctor result. Run **Report workflow execution** (`ACTION_COMPLETED`).

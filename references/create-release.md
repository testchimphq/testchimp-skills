# `/testchimp create release`

## Command routing note

Read this note after this file is loaded.

[`references/create-release.md`](create-release.md): workflow **`create-release`**; ensure the release + test run exist, nested suite/ExploreChimp/perf/security, GATE + QA posture summary, release notes last when policy `release_notes: yes`. Suite maintenance alone stays **`upkeep`**.


> **Plan → approve → execute → report:** Write `knowledge/workflow_plans/create-release/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), then require explicit user approval before Execute (unless `--mode=non-interactive` or policy `allow-execute-without-approval`). Before finishing, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `create-release`, or `ACTION_FAILED` on hard failure). Nested subflows reuse this parent plan (parent closes). See [`policies-and-traceability.md`](./policies-and-traceability.md).

**Workflow id:** `create-release`

**Canonical prompt:** `/testchimp create release <label> <MAJOR|MINOR|HOTFIX>`

**Synonyms:** `/testchimp create a major|minor|hotfix release tagged <label>`, plain “create a release…”.

**Depends on:** [`connect-to-test-env`](./connect-to-test-env.md) when local suite / ExploreChimp / DAST runs need an environment.

**Policy:** `plans/knowledge/policies/create-release.policy.md` (or `--policy` / matching frontmatter). Seed skeleton: [`../assets/policies/create-release.policy.md`](../assets/policies/create-release.policy.md).

**Requires `@testchimp/cli` ≥ 2.0.3** for `upsert-release` `focusAreas` and **`create-security-scan`**.

This is the compound workflow for **creating a release and getting release QA posture**. Suite maintenance alone stays [`upkeep`](./upkeep.md); this workflow may nest upkeep when policy says so.

## Relation to `/testchimp test release`

**`create-release`** and **`test-release`** are the same compound QA posture workflow. The difference is semantic sugar for how the user arrived:

- **`create release`** — agent ensures the catalog release exists (creates when missing), then runs nested QA.
- **`test release`** — release was usually created in the platform UI first; agent still **ensures** it exists, then runs the same nested QA. Extra local-agent duty: check out the release’s branch + commit before testing — see [`test-release.md`](./test-release.md).

Both paths are **idempotent w.r.t. release creation**: if the label already exists, skip create (after user confirm when interactive) and continue with test-run + nested QA. If **`test release`** is asked for a label that does not exist, follow this playbook end-to-end (create then test).

---

## First run (setup guide)

It is the **first release** when [`get-onboarding-status`](./onboarding-next-step.md) returns `visible: true` and `LAUNCHPAD_STEP_CREATE_RELEASE` is `LAUNCHPAD_TODO`. If the tool is missing or fails, it is not a first run.

Check this **before** `upsert-release` (creating the release closes the step) and record `first_release: true` in the plan file frontmatter. A resumed run reads it from there, and the [hand-back](./onboarding-next-step.md) keys on it.

Before running UI tests, ensure the Playwright config has `use.video` mode `'on'` (as in [`template_playwright.config.js`](../assets/template_playwright.config.js)), so there is a video to verify. Change only that setting.

The first release exists to show the user a readiness view quickly. It overrides the policy-on rule in Phase B step 5:

- Type `MINOR`. Run **all** SmartTests with `TESTCHIMP_RELEASE` and the test run id, and attach the batches.
- ExploreChimp: yes when there are UI tests.
- Skip performance, security, unit and integration batches, and release notes. Do not offer code coverage setup (if it is already configured, measure it as usual).
- The plan lists what was left out in one line, so the user knows it exists. No separate question for each.
- Still lock the project policy with the recommended defaults so later releases follow it.

## Purpose

1. Lock release **label**, **type** (`MAJOR` \| `MINOR` \| `HOTFIX`), **tag convention**, **scope**, and **create-release policy**.
2. **Ensure** the catalog release exists (`upsert-release` when missing; skip create when it already exists after user confirm) with `gitCommitSha` and focus-area scope (default: root `plans/stories`).
3. Ensure **one** named test run titled **`default`** on that release (`manage-test-run` find-or-create). Keep its `id` for the rest of the workflow; do **not** create additional test runs.
4. When code coverage is configured (see [Code coverage: two steps, both required](#code-coverage-two-steps-both-required)): **upload** the change set with `coverage release-scan` (no question for the user), **and measure** it by running the suite against the instrumented SUT. The upload alone measures nothing.
5. Drive policy-selected nested QA actions so the suite has executed for the release (CI attach or local), attaching every suite/batch to that same default test-run id.
6. Summarise release QA posture (`get-release` `detail=GATE` + `get-qa-posture`), including whether code coverage was measured for this release.

---

## Policy vs seed (do not collide)

- Skill asset banner: **`[SEED POLICY - REQUIRE USER DECISIONS TO LOCK-IN]`**.
- Project policy is authoritative **only after lock-in** (no seed banner; matrix filled).
- Treat as **unlocked** when the project file is missing, still has the seed banner, or decision keys are blank/TBD.
- On unlock: **do not** silently apply skill-asset defaults. Propose the recommended matrix (below), explain per type, offer **Accept recommended defaults** | **Customize**. On accept/customize → write project policy **without** the seed banner → **`upsert-policy`** → continue.
- Never start nested QA actions until the project policy is locked.

### Recommended defaults (playbook proposal — not pre-filled in the seed file)

| Type | Scope | Actions |
|------|-------|---------|
| **MAJOR** | `full` | `upkeep` yes; suite `full`; `explorechimp` yes; perf = `upkeep-perf` + `run-perf-tests`; security static **and** DAST; **`release_notes: no`** (enable via `/testchimp enable release notes`) |
| **MINOR** | `changed` | suite `smart-smoke`; `explorechimp` yes; perf = `run-perf-tests` only; security off; **`release_notes: no`** |
| **HOTFIX** | `changed` | suite `smart-smoke` only; **`release_notes: no`** |

**Suite CI rule (Execute):** If the project already has SmartTests CI wiring, prefer `manage-test-run` **FIND → LINK** for batches since the prior release cut and skip a redundant local run when coverage is already attached. Else run locally (`execute-tests` for full / `run-smart-smoke` for smart-smoke) with **`TESTCHIMP_RELEASE`** and **`TESTCHIMP_TEST_RUN_ID`**. Write policy as `full` / `smart-smoke`; CI preference is runtime behaviour.

### Code coverage: two steps, both required

**Configured** = `.testchimp/coverage.json` exists at the repo root **and** `get-org-capabilities` lists `CODE_COVERAGE` (the list includes what an active free trial grants; after the trial only Growth or an ops grant has it). Not configured → skip both steps with one line (no coverage.json: offer `/testchimp setup code coverage` when the capability is present; no capability: say it is a Growth plan feature). If the capability call fails, treat the capability as present (the server refuses with 403 when it is not).

When configured, the release needs **both**:

1. **Change set upload** (Phase C): `coverage release-scan`. Uploads which functions changed. Measures nothing.
2. **Measurement** (Phase D, on the suite batch): the suite runs against the instrumented SUT with collectors on. Without it every changed function shows as not reached and the release page has no coverage.

Rules for step 2 (P0):

- **A narrower suite never means no coverage.** Smoke-only, smart-smoke, a single folder: all collect coverage. Only the user explicitly saying to skip code coverage counts as a skip. Never list measurement as skipped in the plan on your own initiative, and never pick a non-instrumented bring-up because it is faster.
- Before local execute / smart-smoke: nest **`connect-to-test-env`** and bring the SUT up **with** its coverage agents (the policy's coverage bring-up; JaCoCo / inspector / go-cover per `coverage.json`); export **`TESTCHIMP_ENABLE_CODE_COVERAGE=1`** (and `TESTCHIMP_COVERAGE_SHARED=1` when the SUT is long-lived); run **`testchimp coverage doctor`** and **stop on ERROR** (especially JaCoCo classesDir ≠ running image). Suite `BASE_URL` / backend URL must hit that instrumented SUT: never point the browser at a remote env while JaCoCo listens on localhost.
- `@testchimp/playwright` ≥ 1.0.0 turns coverage on by itself when `coverage.json` exists. That does not instrument the SUT: collector errors in the reporter log mean the bring-up is wrong. Fix the bring-up; never set `TESTCHIMP_ENABLE_CODE_COVERAGE=0` to quiet them.
- If the instrumented SUT cannot be brought up, that is a **blocker**: ask the user (interactive) before running without coverage, and report it in the summary as "code coverage not measured" with the reason.
- After the suite, verify with **`get-code-coverage`**: `releaseMeasurementAvailable` must be true (older backends: some changed functions in a state other than not reached / unmeasured). If the log showed `stale classesDir` / collector not collected, measurement **failed**: fix doctor before closing create-release.

**DAST:** always ask the user before `create-security-scan` + `run-release-check`, even when policy enables it (can be dangerous). Static scanners may proceed without a second confirm when policy enables them.

---

## Phase A — Interactive lock-in (before Plan file)

1. **Parse** label + type from the prompt. Missing → ask (prefer **`ask-user-question-async`** when available / cloud).
2. **`get-release`** with **no** `version` (list). **Ensure-exists (idempotent):**
   - If the label **already exists** → tell the user the release is already on the platform and you will **reuse it** (skip catalog create). Do **not** silent-update fields. Continue with nested QA only after they confirm (interactive), or immediately when `--mode=non-interactive`. If they want metadata changes, confirm explicitly before any `upsert-release` update.
   - If the label is **missing** → proceed to create it in Phase C (same as a fresh create-release).
3. If label missing: suggest the next tag from the latest catalog label + any locked **tag convention**; if convention unset, ask and lock it into the project policy (`### Tag convention`).
4. **`gitCommitSha`:** current `HEAD` (or user-supplied SHA / the existing release’s cut SHA when reusing). Always send on create. Resolve **`priorReleaseVersion`** from the list (latest prior when sensible).
5. **Scope** from locked policy (MAJOR `full` / MINOR+HOTFIX `changed`). If unlocked, include scope in the accept-defaults write.
   - **Prefer folder scope over individual scenarios (P0):** Never expand release `focusAreas` into per-scenario file paths or `ids` lists unless the user **explicitly** asks to narrow to specific scenarios. Listing individual scenarios under-scopes the release and misses linked coverage.
   - **Canonical “include all” focus area** — root stories folder (resolves every story and its linked scenarios):

     ```json
     [{ "folderPath": ["plans", "stories"], "artifactType": "USER_STORY_ARTIFACT" }]
     ```

     Use this as the **default** on create for `full` scope (and whenever scope is ambiguous). Prefer sending this explicitly over omitting `focusAreas`. Do **not** send an empty array to “clear” on update — empty/omit leaves existing focus areas unchanged.
   - **`changed` (best-effort):** prior SHA → cut SHA git diff → map to **story-area folders** under `plans/stories/…` (`artifactType: USER_STORY_ARTIFACT`), not individual scenario files. If the diff does not cleanly map to one or a few story folders, **fall back to the root `plans/stories` entry above** rather than enumerating scenarios. **State clearly** that changed-scope is best-effort and that **MAJOR should prefer full**.
6. **Policy gate:** if unlocked → propose recommended defaults (table above) in plain language → Accept / Customize → write locked project policy (no banner) + **`upsert-policy`**.

---

## Phase B — Plan → approve

1. Mint ULID `workflow_execution_id`.
2. Write `knowledge/workflow_plans/create-release/<workflow_execution_id>.plan.md` with the locked label/type/scope/policy actions checklist. When code coverage is configured, the checklist has **both** items: change set upload, and measurement on the suite (instrumented bring-up, `coverage doctor`, `releaseMeasurementAvailable` check). Neither goes under "skipped" unless the user said to skip code coverage.
3. **`upsert-plans-support-file`** (blocking).
4. Explicit user approval unless `--mode=non-interactive` or policy allows non-interactive.
5. **Policy-on steps are skipped only when the user says so (P0).** This covers every action the locked policy turns on for this type: suite, ExploreChimp, perf, security, unit / integration batches, **release notes**, and code coverage (see above). When the approval narrows the plan in the user's own words ("smoke + perf", "just ExploreChimp"), a policy-on step they did not mention is **not** a skip:
   - Ask one short question that names each unmentioned step: keep it, or skip it. Never infer the skip from silence. Under `--mode=non-interactive`, keep every policy-on step.
   - A step goes under "skipped" in the plan only with the user's words, for example `release notes: skipped (user: "no notes this time")`. Never write "skipped on the user's instruction" or "skipped (user)" for a step the user did not name.
   - "Do it later" (for example "write release notes later") is a skip the user chose. Record it, and say in the summary that the step was **not done** for this release, with the command to run it.

---

## Phase C — Must-do Execute

1. **Ensure catalog release:**
   - If Phase A found the label **missing** → **`upsert-release`** with `version`, `gitCommitSha`, `priorReleaseVersion`, `releaseType`, and `focusAreas` (default: root `plans/stories` — see Phase A §5; narrower only when the user asked). Check response `created`.
   - If Phase A found the label **already exists** and the user confirmed reuse → **skip** `upsert-release` (unless they explicitly approved a metadata update). Do not stop the workflow solely because the release pre-existed.
2. **`manage-test-run`** omit `id`, pass `release` (= version), and **`title`: `default`** (always pass that title — omitting it titles the run as the release label). This is **find-or-create** on release+title+env: if a non-archived `default` already exists, the server returns it with `created=false`. Keep the returned **`id`** as `TESTCHIMP_TEST_RUN_ID` for the rest of this workflow. **Do not** call omit-`id` create again for other nested suites — reuse this id (LINK / `batchInvocationIds` / env tags only).
3. **Code coverage, step 1 of 2: change set upload** (automatic — do **not** ask the user to run a separate scan when already configured; scope was confirmed in Phase A). Step 2, measurement, happens on the suite in Phase D.
   - **Configured** = `.testchimp/coverage.json` exists **and** the org has `CODE_COVERAGE` ([two steps](#code-coverage-two-steps-both-required)).
   - Check **`get-org-capabilities`**: if `CODE_COVERAGE` is not in `capabilities[]`, skip both steps with one line (Growth plan feature; the free trial includes it) and continue. If the capability call fails, still attempt the scan when the config exists (fail open; ingest returns 403 when the plan does not allow it).
   - When configured **and** capability is present (or the capability check failed): run `testchimp coverage release-scan --release '<label>'` from the repo root with the default upload (`--scope changed`, the delta since the prior release). Do not ask the user to choose: the upload mode never changes which functions get coverage, because the server keeps a full function inventory and credits every function the tests executed, changed or not. Add `--scope all` (re-inventories every function at head) only for the project's first scanned release, or when `get-code-coverage` reports `NEEDS_BASELINE`, `GAP` or `MISSING` with no prior scan (changed-only scans chain from the previous release's commit). Hashes, signatures, paths and line numbers only — never source. If it reports that the scanner is missing, run `npm i -D @testchimp/code-coverage@latest` and retry once; if it still fails or returns 403, report it and continue (it never blocks the release). If the CLI has no `coverage` command (older than the release that adds it, see [`version-matrix.md`](./version-matrix.md)), skip silently.
   - With no `.testchimp/coverage.json`: skip silently. If `CODE_COVERAGE` is in `capabilities[]`, offer `/testchimp setup code coverage` once in the Phase E summary. Not on a `first_release: true` run of a project on the setup guide: the coverage lens list there already offers it.

---

## Phase D — Policy-driven nested actions

Follow the **project** policy for this release type. Nest existing playbooks; reuse the parent plan (no second approval cycle unless the nested playbook requires a hard confirm such as DAST).

### Upkeep

When policy says yes (default MAJOR): nest [`upkeep.md`](./upkeep.md).

### Suite execution

Responsibility: the release must have executed coverage **and** those results must appear on the release’s **`default`** named test run (so opening the release page shows them). Exporting env tags alone is not done.

1. If CI SmartTests wiring exists → `manage-test-run` with `id` + `commitRange: FIND` → show discovered batches, with each one's release label (`discoveredBatches`) → `commitRange: LINK` (or explicit ids after user OK when interactive). Prefer this over a redundant local full suite when batches already cover the cut. A batch is found because its commit is in the release range **or** it carries this release's label, so another label on a discovered batch is expected: say which label it has and why it matched.
2. Else:
   - `full` → nest [`execute-tests.md`](./execute-tests.md) for release scope.
   - `smart-smoke` → nest [`run-smart-smoke.md`](./run-smart-smoke.md) scoped to prior→cut.
3. Always export on local runners: **`TESTCHIMP_RELEASE=<label>`** and **`TESTCHIMP_TEST_RUN_ID=<id>`**. **Code coverage, step 2 of 2: measurement** (when configured, whatever the suite size): instrumented SUT per connect-to-test-env / coverage.json, **`TESTCHIMP_ENABLE_CODE_COVERAGE=1`**, and **`coverage doctor` exit 0** before spawn ([rules](#code-coverage-two-steps-both-required)).
4. **Attach gate (required after every local suite):** Collect batch invocation id(s) from reporter output (the `Batch invocation id:` line, or the id in `Batch invocation view:`) and call **`manage-test-run`** with the default run `id` + those **`batchInvocationIds`** (idempotent if the reporter already linked on ingest). Then check **`get-qa-posture`** / manage-test-run summary: if the suite produced executions and the default run still has **0** pass+fail, treat suite coverage as **failed** and LINK/fix before Phase E. Do not close create-release as covered on env tags alone. When code coverage is configured, also confirm reporter logs show collectors **OK** (not `stale classesDir` / `could not be read`) and **`get-code-coverage`** reflects measurement (`measurementAvailable` and not all SERVER rows stuck from a failed dump).
5. **Unit coverage batch (optional):** when the org has `CODE_COVERAGE`, `.testchimp/coverage.json` has `testReports`, **and** create-release policy has `code_coverage_unit_batch: true`, also run the documented `code_coverage_unit_command` (or `testchimp coverage run-batch --layer unit --release '<label>' -- <cmd>`). This opens a **coverage** batch only, never an execution / SmartTest batch. If the flag is false or absent, skip. The CLI reads test reports after the command exits. Do not point this command at live E2E collectors.

### ExploreChimp

When policy says yes (default MAJOR + MINOR): nest [`run-explorechimp.md`](./run-explorechimp.md) targeting the release (prior→cut + `TESTCHIMP_RELEASE`).

### Perf

When policy enables:

- MAJOR (`upkeep-and-run`): nest [`upkeep-perf.md`](./upkeep-perf.md) then [`run-perf-tests.md`](./run-perf-tests.md) for the release.
- MINOR (`run`): nest [`run-perf-tests.md`](./run-perf-tests.md) only.
- HOTFIX / `never`: skip.

### Security (default MAJOR only)

For each enabled checker:

1. **`create-security-scan`** with `version` + exactly one check config (`sastCheckConfig` / `depsCheckConfig` / `leaksCheckConfig` / `dastCheckConfig`).
2. Nest [`run-release-check.md`](./run-release-check.md) / `/testchimp run security scan for <scanId>`.

**DAST:** ask first every time. Statics may proceed when `security_static: yes`.

Suggested static defaults when creating scans (adjust to project norms): release-scoped SAST/deps/secrets with baseline = prior release SHA when available.

---

## Phase E — Close

1. **`get-release`** `--release '<label>'` `--detail GATE`. Keep the **`releaseUrl`** it returns: it is the page for this release.
2. **`get-qa-posture`**.
3. When Phase C ran `coverage release-scan` successfully, best-effort **`get-code-coverage-tree`** `--release '<label>'` `--changed-only` for the counts by component: `summary.buckets` is E2E only; add `--layers e2e,unit,integration` for "covered by any", and say in the report which layers a number is for. Drop `--changed-only` for all code. Include **change-set status** (`CODE_CHANGE_SET_AVAILABLE` / counts) and the covered share of changed code in the summary (E2E, and covered by any when unit or integration ran). Omit `--release` only when intentionally checking the latest catalog release. Skip silently if the tool/CLI is missing. Also read **`releaseMeasurementAvailable`** (`get-code-coverage --release '<label>'`): `measurementAvailable` is project-wide and is true when any earlier release was measured, so never read it as "this release was measured". When configured and `releaseMeasurementAvailable` is false, the summary says **code coverage was not measured for this release** and why; "change set available" is not a coverage result.
4. Summarise for the user: release label/type/cut, **`releaseUrl`**, scope, **named test run URL + pass/fail counts**, suite coverage posture, **code coverage change set and covered share** (or one-line skip/setup offer), ExploreChimp/perf/security highlights, open blockers, and next recommended action.
5. **Release notes (last Execute step — default skip):** When the locked create-release policy for this type has **`release_notes: yes`**, nest the authoring path in [`write-release-notes.md`](./write-release-notes.md) (consult **`release-notes.policy.md`**, write `plans/knowledge/release-notes/<label>.release.md`, call **`upsert-release-note`**). Reuse this parent plan (no second approval). If `release_notes` is missing/`no`, skip silently. If it is `yes`, skip only when the user explicitly said to (Phase B step 5); a narrowed approval that did not mention notes still writes them. If `release_notes: yes` but **`release-notes.policy.md`** is missing, note the gap once and offer `/testchimp enable release notes for releases` — do not invent a full outline.
6. **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** — `ACTION_COMPLETED` with `WORKFLOW` + `create-release`.
7. Hand back with [`onboarding-next-step.md`](./onboarding-next-step.md): on a first release, the **release link** and then the verification message, not only a "setup is done" line. Main setup is usually complete here (`completed` true, empty `nextStepCommand`). If mapped folder monitoring is still open in **`followUps[]`** (`LAUNCHPAD_STEP_CONNECT_REPO` skipped/todo) or project-init is stuck on folder mapping, include that file’s **create-release-only** git nudge after those messages.

---

## Completion gate

- [ ] Label + type locked; existing label handled idempotently (reuse after confirm, or create when missing)
- [ ] Tag convention locked when previously unset
- [ ] Project `create-release.policy.md` locked (no seed banner) before nested actions
- [ ] Release ensured (created when missing; reused when present) with `gitCommitSha` + `focusAreas` on create (default root `plans/stories`; no per-scenario enumeration unless user asked)
- [ ] Exactly one named test run titled `default` on the release (find-or-create once; no duplicate omit-`id` creates)
- [ ] Code coverage `release-scan` run with the default upload when configured (`--scope all` only for a first scan or NEEDS_BASELINE / GAP); skipped with reason otherwise; never a question or a separate user scan step
- [ ] Code coverage **measured** when configured: the suite ran against the instrumented SUT with `coverage doctor` exit 0, and `get-code-coverage` shows `releaseMeasurementAvailable: true`. Suite size is never a reason to skip; only the user saying so, or a missing `CODE_COVERAGE` capability. A blocker is reported as "not measured", not closed as done
- [ ] Suite coverage ensured (CI LINK and/or local execute / smart-smoke with release + **same** `TESTCHIMP_TEST_RUN_ID`) **and** that default test run shows non-zero pass+fail when the suite produced executions (post-suite `manage-test-run` LINK + posture check)
- [ ] Nested ExploreChimp / perf / security only when policy enables; DAST always confirmed
- [ ] GATE + QA posture summarised to the user (include change-set status when scan ran)
- [ ] Release notes written + **`upsert-release-note`** when policy `release_notes: yes` for this type (else skipped)
- [ ] Every policy-on step either ran or is listed as skipped with the user's own words; none dropped because a narrowed approval did not mention it
- [ ] Workflow execution reported

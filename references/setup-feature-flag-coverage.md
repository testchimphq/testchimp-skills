# /testchimp setup feature flag coverage

> **Plan → approve → execute → report:** When this workflow runs **standalone**, write `knowledge/workflow_plans/setup-feature-flag-coverage/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), then require explicit user approval before Execute (unless `--mode=non-interactive` or policy `allow-execute-without-approval`). Before finishing standalone, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `setup-feature-flag-coverage`). Nested under a composite: reuse the parent plan (parent closes). See [`policies-and-traceability.md`](./policies-and-traceability.md).

**Workflow id:** `setup-feature-flag-coverage` (also **`/testchimp setup feature flag coverage`**; Claude Code menu alias **`/testchimp:setup-feature-flag-coverage`**). Not a composite subflow of `run-qa` or `upkeep` in v1.

Wire the app under test so TestChimp learns which feature flag arms the test suite ran, then confirm the first evaluations arrive. Once it works, coverage reads and gap closing are in [`feature-flag-coverage.md`](./feature-flag-coverage.md).

Docs: [Feature Flag Coverage](https://testchimp.io/docs/coverage/feature-flag-coverage/intro/) and [setup](https://testchimp.io/docs/coverage/feature-flag-coverage/setup/).

## What it is

**Flag** = a provider key (`new-checkout`). **Arm** = one value of it (`true` / `false`, or a variation key). **Evaluation record** = "test E ran with flag F at arm V, from source S":

| Source | Meaning | Who captures it |
|--------|---------|-----------------|
| `FRONTEND` | evaluated in the browser page under test | `@testchimp/flags/web` in the app, reporting into the fixture |
| `BACKEND` | evaluated in the service that answered a request the test made, echoed in the `x-testchimp-flags` response header | `@testchimp/flags/server` in the app, **only when `TESTCHIMP_FLAG_ECHO=1`** |
| `FORCED` | the test pinned the value (mocked provider bootstrap, or `testchimp.flags.force()`) | `@testchimp/playwright`, no app change |

Per story, TestChimp lists the relevant flags, which arms the linked tests ran, and which are **untested**. An arm exists in coverage only if the provider catalog has it (provider connected) or a test saw it.

**Test side needs no setup.** Flag capture is **on by default** in `@testchimp/playwright` (≥ **0.4.0**, see [`version-matrix.md`](./version-matrix.md)) through the `installTestChimp` fixtures. There is **no enable variable**; the opt-out is `TESTCHIMP_DISABLE_FLAG_CAPTURE=1`. The fixture makes no ingest call when it recorded nothing. **Do not add any test-side env var, CI input or policy line to turn capture on**; nothing needs enabling.

**Safety property (do not weaken):** the web hooks do nothing unless the fixture defined `globalThis.__TESTCHIMP_FLAGS__` (tests only), and the server middleware does nothing unless `TESTCHIMP_FLAG_ECHO=1`. Production traffic is untouched.

## Scope and limits (v1) — say these to the user in the plan

- **Providers with catalog sync:** LaunchDarkly, PostHog, Statsig. Statsig has no app hook: gates reach TestChimp only when a test mocks the Statsig initialize response (recorded `FORCED`).
- **Backend: Node only.** `@testchimp/flags/server` covers Express/Connect, Fastify, Next.js route handlers and any `(req, res)` handler. **Java, Python, Go and other backends are out of scope.** Say so, **still do the frontend**, and leave the backend alone. The package README documents the header contract if the team wants to implement it themselves; do not implement it in this run.
- **Only the service that answers the browser's request echoes.** Deeper services, queue consumers, cron jobs and background workers are out of scope.
- A flag evaluated **only** in the backend shows as untested unless echo is on in the test environment. Flags evaluated in the browser need no backend setup.
- Web (Playwright) projects only. Mobilewright / native: not supported yet.
- Agents **never ask for, receive or store provider credentials**. The provider connection is made by an org admin in TestChimp (step 5).

## Preamble

1. Run the **Preamble checks** from [`SKILL.md`](../SKILL.md) (CLI ≥ **2.0.8**, MCP API 2.0.0, **#8** `@testchimp/playwright` check).
2. Mint (or reuse) the `workflow_execution_id` ([`agent-quick-answers.md`](./agent-quick-answers.md#mint-workflow_execution_id-ulid)) and immediately call **`report-agent-action`** with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity: setup-feature-flag-coverage`.
3. Read `plans/knowledge/policies/connect-to-test-env.policy.md` (needed to find the test environment config and to run verification). If it is missing, stop and recommend `/testchimp project init`.

## Phase 1 — Analyze (read-only)

### 1. Detect

Read the manifests (`package.json` and the lockfile in every package or workspace; for other stacks `requirements.txt`, `pyproject.toml`, `pom.xml`, `build.gradle`, `go.mod`) for flag SDKs. **Separate frontend from backend** and find where each app creates its flag client (one place per app is the norm).

| Found | Side | Instrumentation (exact names from `@testchimp/flags`) |
|-------|------|------------------------------------------------------|
| `@openfeature/web-sdk` (or a wrapper such as `@openfeature/react-sdk`) | frontend | `OpenFeature.addHooks(createOpenFeatureHook())` from `@testchimp/flags/web` |
| `launchdarkly-js-client-sdk` (or the React SDK on top of it) | frontend | pass the options through `instrumentLaunchDarkly(options)` into `initialize`; inspectors can only be set at initialize time |
| `posthog-js` | frontend | `instrumentPostHog(posthog)` once after `posthog.init` |
| `@statsig/*` | frontend | no hook; `FORCED` capture only. Optional: `reportFlag(flagKey, variant, 'statsig')` in the app's single flag-read helper if the team wants real `FRONTEND` evidence |
| other flag SDK | frontend | `reportFlag(flagKey, variant, providerId)` at the app's single flag-read helper |
| `@openfeature/server-sdk` | backend (Node) | `OpenFeature.addHooks(createOpenFeatureServerHook())` from `@testchimp/flags/server` |
| `@launchdarkly/node-server-sdk` ≥ 9.3 | backend (Node) | `instrumentLaunchDarklyNode(ldClient)` after init. Older `launchdarkly-node-server-sdk`: tell the user an upgrade is needed |
| `posthog-node` | backend (Node) | `instrumentPostHogNode(posthogClient)` (`getFeatureFlag`, `isFeatureEnabled`, `evaluateFlags`) |
| Express / Connect | backend (Node) | `app.use(flagCollectionMiddleware())` |
| Fastify | backend (Node) | `await app.register(fastifyFlagCollection)` |
| Next.js App Router route handlers, or any `(req, res)` handler | backend (Node) | `export const GET = withFlagCollection(handler)` |
| Python / Java / Go / other backend flag SDK | backend | **out of scope in v1**: record it in the plan, do not change it |

Limits to relay when they apply: PostHog JS lookups made with `send_event: false` emit no event and are not captured; LaunchDarkly `allFlags()` is not counted; `posthog-node` `isFeatureEnabled` on a multivariate flag does not name the served variant, so it counts no arm (`getFeatureFlag` or `evaluateFlags` do).

If **no** flag SDK is found, stop: tell the user nothing to instrument, and close the workflow (`ACTION_COMPLETED`, plan records "no flag SDK detected"). Do not invent instrumentation.

### 2. Check readiness

1. **`get-feature-flag-setup-status`** (CLI: `testchimp get-feature-flag-setup-status`). Note `providerConnected`, `providerId`, `anyEvaluationsIngested`, `sourcesSeen`, `settingsUrl`, `coverageUrl`. If it already shows evaluations from the sources you plan to add, tell the user setup may be done and ask whether to continue. The tool never returns credentials; never ask for any.
2. **`@testchimp/playwright` version** in the SmartTests package (lockfile, not just `package.json`). Flag capture needs **≥ 0.4.0**. If older, put the bump in the plan and offer it (the Preamble **#8** autonomous bump on create-tests / run-qa / upkeep does not run here, so ask). If **0.4.0 is not on the npm registry yet** (`npm view @testchimp/playwright version`), say so in the plan: the app instrumentation can still land, but step 6 cannot pass until it is published. Specs must import `test` from the fixtures barrel that applies `installTestChimp`; raw `@playwright/test` captures nothing.
3. Confirm the reporter ingests (reporters in the Playwright config, `TESTCHIMP_API_KEY` in the runner process: **Preamble #4**).

## Phase 2 — Plan (persisted plan file only)

### 3. Plan

Write `<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/setup-feature-flag-coverage/<workflow_execution_id>.plan.md` with frontmatter (`workflow_id`, `workflow_execution_id`, `LastRunOnCommit`, `PlanApproved: pending`, `ApprovedBy:`), then **`upsert-plans-support-file`** (blocking). Sections, each with rationale and a checklist:

1. **Detected** — the table rows that apply: package, version, side, file where the client is created.
2. **Edits (exact)** — per file: the import, the one-line change, and the package(s) that get `npm install @testchimp/flags@latest` (frontend and backend are often separate packages; use the repo's package manager).
3. **Test-environment echo** — only if a Node backend evaluates flags: each file that gets `TESTCHIMP_FLAG_ECHO=1`, and one line per file on why it is **test-only** (compose override for the test stack, `.env-QA`, Bunnyshell per-PR manifest, CI job env). If no test-only file exists, say what you will create instead; do not fall back to a shared file.
4. **`@testchimp/playwright` bump** — from → to, or `N/A`.
5. **Out of scope** — non-Node backends, deeper services, Statsig app hook, and anything else found, stated plainly.
6. **User steps** — connect the provider (step 5), restart/redeploy the test environment.
7. **Verification** — which existing SmartTest renders a flagged screen, and the expected `sourcesSeen`.

Show the plan, **get explicit user approval**, set `PlanApproved: yes`, **`upsert-plans-support-file` again** (blocking), then Execute. Do not edit app code before approval.

## Phase 3 — Execute

### 4. Instrument

1. Install `@testchimp/flags` in each package that gets an edit (frontend, and backend only if it evaluates flags in Node). No other dependency is needed.
2. Frontend: add the hook or `instrument…` call where the client is created, exactly as planned. Verify each provider-specific call against that provider's current docs before writing it (hook registration, init signatures).
3. Backend (Node, only if it evaluates flags): mount the middleware or wrapper **before the route handlers**, wire the provider hook once at startup, and set **`TESTCHIMP_FLAG_ECHO=1`** in the **test** environment config found through `connect-to-test-env.policy.md`, compose files and Bunnyshell manifests.
4. **Hard rule: never add `TESTCHIMP_FLAG_ECHO` to a prod env file or manifest** (production `.env*`, prod compose or Helm values, a Dockerfile `ENV`, a base file shared with prod, prod CI deploy jobs). **Before finishing, grep:** `git grep -n TESTCHIMP_FLAG_ECHO` (and any `.env*` files git ignores but the plan touched). Every hit must be a file the plan marked test-only. If one is shared with prod, move it to a test-only override and grep again. Record the result in the report.
5. Do **not** add any test-side capture env var anywhere (policies, `ai-test-instructions.md`, CI workflows, package scripts).
6. Run the project's typecheck/build for the touched packages.

### 5. Provider connection is a user step

The agent **never asks for, receives or stores provider credentials**, and never handles API keys, SDK server keys or client-side IDs for this step. Give the user **`settingsUrl`** from `get-feature-flag-setup-status` (TestChimp **Project settings → Integrations → Feature flags**, done by an org admin) and continue without waiting if verification does not depend on it.

- Instrumentation and capture work **without** a connection. The connection only adds the provider's catalog, which is what makes **untested arms** appear. Without it, coverage shows only arms some test has seen.
- If the user pastes a key into chat anyway, do not use or repeat it; tell them to enter it in TestChimp settings and rotate it.

### 6. Verify

1. Make sure the test environment runs the new code: restart or reprovision per `connect-to-test-env.policy.md` (frontend rebuild; backend restart with `TESTCHIMP_FLAG_ECHO=1`). For EaaS, commit and push to the branch first.
2. Run **one existing SmartTest** that renders a flagged screen (execute-tests playbook, [`execute-tests.md`](./execute-tests.md)). Choose one that reaches a flag the app evaluates.
3. Call **`get-feature-flag-setup-status`** again. Confirm `anyEvaluationsIngested: true`, `lastEvaluationAtMillis` is recent, `sourcesSeen` contains the sources you wired (`FRONTEND`; `BACKEND` if you added echo), and `observedFlagKeys` has the expected flag. The reporter ingests when the run ends and ingest is not instant: if the status is still empty, wait a little and retry once before concluding.
4. If **`BACKEND` is missing** for a backend-evaluated flag, check in this order before anything else: (a) `TESTCHIMP_FLAG_ECHO=1` actually reaches the running backend process, (b) the middleware is mounted before the route, (c) the provider hook ran at startup, (d) the flag is evaluated in the service that answers the browser's request, (e) the test made a request that evaluates it. You can confirm echo directly: the response should carry an `x-testchimp-flags` header.
5. If **`FRONTEND` is missing**: the spec imports raw `@playwright/test` instead of the `installTestChimp` barrel, `@testchimp/playwright` < 0.4.0, `TESTCHIMP_DISABLE_FLAG_CAPTURE=1` is set, the hook is registered after the first evaluation (LaunchDarkly: inspectors apply only at `initialize`), or the screen evaluates nothing.
6. If still stuck after two checks, report it honestly. Offer **`send-feedback`** per [`SKILL.md`](../SKILL.md#feedback-to-testchimp) when it looks like a platform or docs problem.

Do not tell the user setup is done on instrumentation alone. It is done when step 3 passes (or the user knowingly accepted a partial result, recorded in the plan).

### 7. Hand back

1. Tell the user in a few lines: what you instrumented, the grep result for `TESTCHIMP_FLAG_ECHO`, the `sourcesSeen` you confirmed, what is out of scope (non-Node backends, anything else from the plan), and, if `providerConnected` is false, the **`settingsUrl`** step (it is what reveals untested arms).
2. Give the `coverageUrl` from the status tool and the next step: **`/testchimp upkeep`** (its fix-coverage-gaps step now also closes untested flag arms; see [`feature-flag-coverage.md`](./feature-flag-coverage.md)).
3. Close the run: **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED`, `WORKFLOW`, `setup-feature-flag-coverage`; `ACTION_FAILED` if aborted).
4. Then the onboarding hand-back: call **`get-onboarding-status`** and follow [`onboarding-next-step.md`](./onboarding-next-step.md) (only when it returns `visible: true`; best-effort, skipped in `--mode=non-interactive`).

## Checklist (before reporting done)

- [ ] Detected SDKs separated by frontend / backend; non-Node backend (if any) called out as out of scope, frontend still done.
- [ ] `get-feature-flag-setup-status` read before and after.
- [ ] `@testchimp/playwright` ≥ 0.4.0 (or user declined, recorded).
- [ ] `@testchimp/flags` installed only where edited; hooks match the README names exactly.
- [ ] `TESTCHIMP_FLAG_ECHO=1` only in test-only config; `git grep` for it done and clean.
- [ ] No test-side enable variable added; no provider credential requested, read or written.
- [ ] Provider connection handed to the user with `settingsUrl`.
- [ ] Verified with one SmartTest: `anyEvaluationsIngested` and expected `sourcesSeen`.
- [ ] Plan upserted twice (pending, then approved); workflow closed with `ACTION_COMPLETED`; onboarding hand-back done.

## MCP tools

`get-feature-flag-setup-status` (this playbook). Coverage reads and relevance live in [`feature-flag-coverage.md`](./feature-flag-coverage.md). CLI shapes: [`cli.md`](./cli.md) § Feature Flag Coverage.

## When you are done

Give the user the link to this lens's results page: [`coverage/README.md`](./coverage/README.md#send-the-user-to-the-results).

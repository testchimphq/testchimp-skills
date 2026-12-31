# Environment provisioning (Local vs CI)

Use this reference when deciding **where tests run** and **how environments are provisioned** for **per‑PR testing-before-merge**. Provision **test** environments only. Prefer existing compose / documented bring-up. No `sudo`, no system services, no `/etc`, no OS startup items, and no production changes. Destroy ephemeral envs when the run is done.

**Project contract first:** **`plans/knowledge/policies/connect-to-test-env.policy.md`** (`## Local Agent`, **`## CI / Cloud`**) is the **authoritative** write/read target for startup, health, and `BASE_URL` / backend URL resolution. Follow that policy **exactly** during `/testchimp test` and related flows. **Legacy only:** if **`plans/knowledge/ai-test-instructions.md` already exists**, you may still read **`## Environment Provision Strategy`** / the FAQ as a fallback — do **not** create that file solely for env connectivity. This document **supplements** the policy with general patterns; it does **not** override a persisted project decision. If you hit env blockers, re-read the policy (and the legacy FAQ only when present) before improvising—see **[Binding: test-env contract](run-qa.md#binding-test-env-contract-policy-and-legacy-faq)** in [`run-qa.md`](./run-qa.md).

This doc intentionally focuses on two workflows only:

- **Local — Test author time** (agents and humans iterating on tests)
- **CI — Test execution time** (PR checks)

Official product docs: [Configuring branch-specific endpoints](https://docs.testchimp.io/smart-tests/branch-specific-test-execution#configuring-branch-specific-endpoints).

## Workflow 1: Local — test author time (agents)

### Preferred default: Docker Compose full stack

Goal: get value quickly without requiring EaaS setup during onboarding, and without paying for remote ephemeral environments for tight local agent loops.

**Agent decisioning (repo discovery first):**

1. Look for an existing local full-stack entrypoint in the repo:
   - `docker-compose.yml` / `docker-compose.*.yml` files, and/or
   - README instructions that mention `docker compose up`, `make up`, `task up`, etc.
2. If it exists and brings up the stack end-to-end, **use it**.
3. If it exists but is partial (only DB, only API, etc.), record that constraint and ask whether to author a complete one - reusing the existing partial ones.
4. If no compose exists, ask whether to author one (only if the stack is realistically runnable on a workstation).

**Caching / build-cost guidance (must):**

- Prefer Docker BuildKit cache for builds:

```bash
export DOCKER_BUILDKIT=1
export COMPOSE_DOCKER_CLI_BUILD=1
```

- For repeat runs, prefer:
  - build once (`docker compose build`) and then
  - start without rebuilding (`docker compose up -d`), avoiding `up --build` unless necessary.

**Pre-steps (must be captured for the project):**

Some stacks require pre-steps (examples): cloud auth, local secrets access, env files, DB migrations, service emulators.

- Identify these by reading repo docs, compose header comments, `.env.example` files, and any `scripts/` setup docs.
- Persist the project-level prerequisites and the single recommended “local up” command (+ wait-for-healthy + URL mapping) in **`plans/knowledge/policies/connect-to-test-env.policy.md`** under **`## Local Agent`**. Call **`upsert-policy`**. Do **not** create `ai-test-instructions.md` for this; only update a legacy Environment Provision Strategy section if that file already exists.

**Ergonomics requirement (recommended):**

If there are multiple pre-steps, create a single runnable script entrypoint (conventional example: `scripts/qa/local-up.sh`) that:\n- validates prerequisites,\n- exports or checks required env vars,\n- then runs the compose up sequence.

### Alternative: EaaS (Bunnyshell) for author time

Use EaaS for local authoring only when the stack is too big or too complex to run locally (examples: requires full Kubernetes clusters, heavy data dependencies, or non-trivial service meshes).

If the repo does not already have EaaS configured, initiate the EaaS setup workflow separately instead of blocking onboarding.

## Workflow 2: CI — test execution time (PR)

### Preferred default: EaaS (Bunnyshell)

CI should default to running tests against an ephemeral PR environment provisioned via EaaS so results reflect the PR’s code.

- If `bunnyshell.yaml` exists, use it as the basis for provisioning.
- If it does not exist, ask whether the team wants it created; if yes, follow the EaaS setup workflow.

### ChimpHands / cloud agent vs merge-gate jobs

**ChimpHands** sessions already run on GitHub Actions. Env for authoring, executing, and fixing tests comes from **`connect-to-test-env.policy.md` → `## CI / Cloud`** (on-runner spin-up or EaaS MCP) — see [`connect-to-test-env.md`](./connect-to-test-env.md). Do **not** treat merge-gate workflows as a remote “stack service” via `gh workflow run`. Document agent bring-up and merge-gate behavior as **separate** subsections in the policy.

### Discouraged fallback: persistent environment URL

If the team explicitly chooses to run E2E only post-merge (discouraged, but allowed for “get going quickly” - as a stop gap until EaaS is setup):

- Configure a persistent target URL via `.env-QA` under the tests root (or equivalent), e.g. `BASE_URL=...`.
- Make it explicit in **`connect-to-test-env.policy.md`** (Local Agent / CI sections) that this is a fallback and why it was chosen.

## EaaS (Bunnyshell) workflow

1. Call **`get-eaas-config`**. Empty `{}` means BunnyShell integration is not set up. Do **not** use `ephemeral-environment action=CONFIG`.
2. When configured, **prefer `ephemeral-environment` (`action=PROVISION`)** (optional `branchName`, `pollIntervalSeconds` default 60, `maxWaitMinutes` default 25). It provisions and polls until the environment is **deployed** with **`component_urls_json`** populated, then returns a single JSON: `outcome` (`success` \| `failed` \| `timeout`), `failure_phase` (`provision` \| `deploy` \| `wait`), `message` for the user, and `component_urls_json` on success. Provisioning often takes **~5–10 minutes**—the MCP server emits progress logs while waiting.
3. **Fallback (only if** the wait tool is missing, errors, or the host kills long MCP calls**):** call **`ephemeral-environment` (`action=PROVISION`, `wait=false`)**, then poll **`ephemeral-environment` (`action=STATUS`)** about **once per minute** for up to **~25 minutes** with the same success criteria (deployed + component URLs or terminal failure).
4. Parse **`component_urls_json`** to set `BASE_URL`, `BACKEND_URL`, and any `*_SERVICE_BACKEND_URL` vars your repo uses for seeds and tests (see [`fixture-usage.md`](./fixture-usage.md), [`seeding-endpoints.md`](./seeding-endpoints.md)).
5. Use **`destroy-ephemeral-environment`** when done.

### Troubleshooting failed or stuck ephemeral deploy

When **`ephemeral-environment` (`action=PROVISION`)** returns **`failed`** or **`timeout`**, or deploy is stuck:

1. **`list-bunnyshell-environment-events`** — pass the same **`bnsEnvironmentId`**. The tool returns the **BunnyShell response body as-is** (same shape as calling their API). Filter with optional **`eventStatus`** (`fail` is most useful) or **`eventType`** (e.g. deploy-related types). Official BunnyShell event filters: [event list](https://documentation.bunnyshell.com/reference/eventlist).
2. **`list-bunnyshell-workflow-jobs`** — same **`bnsEnvironmentId`**; response body is raw BunnyShell JSON — find a relevant **`workflowJobId`** (field name depends on their payload).
3. **`get-bunnyshell-workflow-job-logs`** — **`bnsEnvironmentId`** + **`workflowJobId`**. Response body is the **raw BunnyShell logs payload** (no TestChimp wrapping or truncation).
4. Fix the underlying issue in the repo (e.g. Helm/YAML, image, resources), **push** to the branch, then re-run **`ephemeral-environment` (`action=PROVISION`)** (or manual provision + status polling fallback).

Kubernetes **pod/container** logs in the BunnyShell UI are not exposed by these MCP tools yet; workflow job logs cover the deploy pipeline.

### User has no Bunnyshell setup yet

1. Pull or install the **[Bunnyshell environments skill](https://github.com/bunnyshell/bunnyshell-environments-skill)** so the agent can help generate `bunnyshell.yaml` and guide provisioning in Bunnyshell.
2. Configure **TestChimp → Project Settings → Integrations → Bunnyshell**:
   - **Bunnyshell token**
   - **Bunnyshell project id** — e.g. `bns projects list --output json` and read the `id` field (requires `bns` CLI installed).
   - **Kubernetes integration id** — e.g. `bns k8s list --output json`, find the row for your cluster, copy `id`.
   - **Git repo path** to the Bunnyshell YAML file (Git integration is a prerequisite).

## Branch Management (no EaaS)

When EaaS is **not** used, teams may configure a **URL template** and optional **per-branch overrides** under Branch Management. Template placeholders include `{BRANCH_NAME}`, `{BRANCH_SLUG}`, `{GIT_REPO_NAME}`, `{PROJECT_NAME}`.

**MCP tool `get-branch-specific-endpoint-config`**

- Pass **`branchName`** (Git branch name, e.g. from the PR).
- Returns the resolved **`baseUrl`** and how it was resolved (`override` vs `template` vs `none`).
- **Use when EaaS is not configured** and you need the branch-specific preview/base URL for tests or CI `BASE_URL`.
- **Implementation detail:** overrides are stored keyed by **internal Git branch id** in the product; the tool accepts **branch name** and resolves server-side—do not require the human or agent to know internal ids.

## Authoring time: refresh when the app-under-test changes

If you modify **seed/teardown/read** routes, **config or flags** that gate test-only surfaces, **fixture-facing APIs**, or any backend your tests use (see the project’s documented base URLs in `connect-to-test-env.policy.md`) while authoring SmartTests, **restart or reprovision** the environment per that policy (legacy fallback: existing `ai-test-instructions.md` → Environment Provision Strategy):

- **Local stack** — tear down and bring the stack up again (or restart affected services) so processes load the new bytecode/config.
- **Cloud / EaaS / branch previews** — provisioning usually tracks **Git `HEAD`**; **commit** (and **push** if the provisioner pulls from remote) **before** reprovisioning so the deployment includes your changes.

Details: main skill **`SKILL.md`** (*Backend / seed changes* under Environment provisioning contract) and [`seeding-endpoints.md`](./seeding-endpoints.md) (*After you change seed endpoints or backend code*).

## Mobile app tests (Android / iOS — Mobilewright)

Use this subsection when **`.testchimp-tests`** indicates **`mobile`** or **`multi-platform`** (legacy **`ios`/`android`** → mobile) — see [`mobilewright-smarttests.md`](./mobilewright-smarttests.md), [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md).

### Backend / API environments

Spinning up **servers** (local compose, Bunnyshell/EaaS, branch previews) for APIs the app calls can follow the **same** patterns as web projects — record commands and URLs in **`connect-to-test-env.policy.md`**. Mobile-specific work is on the **device + app install** side.

### Local runs (author time)

- **Emulators / simulators:** The user (or agent) must have a working Android emulator, iOS Simulator, or physical device path per [Mobilewright](https://github.com/mobile-next/mobilewright) expectations.
- **Doctor:** Run **`npx mobilewright doctor`** from the SmartTests/install root and fix reported gaps. If something cannot be automated (e.g. Xcode license, SDK install), **tell the user exactly** what to install or enable and **record** it in **`connect-to-test-env.policy.md`** (or the legacy FAQ only if `ai-test-instructions.md` already exists).
- **App binary:** Ensure **`mobilewright.config.ts`** **`installApps`** points at a real **APK** / **IPA** / **`.app`** build the user can produce; document the build command in the **connect-to-test-env** policy if non-obvious.

### CI / cloud devices (mobile-use)

When tests run against **cloud devices** via Mobilewright’s **mobile-use** driver:

- Set **`MOBILE_USE_API_KEY`** in CI secrets (and locally if using cloud devices). Without it, configs that branch on this key typically fall back to **local** drivers.
- Inform the user that **mobile-use** is a separate credential from **`TESTCHIMP_API_KEY`**; both may be required for full reporting + device allocation.

### ExploreChimp on mobile projects

Mobile UI runs need **`projects[].use.platform`** in **`mobilewright.config.ts`** and specs importing from **`mobile/fixtures/index.js`** — see [`run-explorechimp.md`](./run-explorechimp.md).

## Related

- **`/testchimp init`** — workstation MCP + local env wiring; follow **`connect-to-test-env.policy.md`** when present (see [`init-testchimp.md`](./init-testchimp.md)). **Project** setup (folder mapping, shared env policy, CI, optional imports/smoke) is **`/testchimp project init`** — [`project-init-testchimp.md`](./project-init-testchimp.md).
- **`/testchimp test`** — [`run-qa.md`](./run-qa.md) for phased workflow and when to load this doc.
- **Fixtures** — [`fixture-usage.md`](./fixture-usage.md) for deterministic data after the environment URL is known.
- **DAST release checks** — when `dastCheckConfig.useEphemeralSandbox` is true, provision/teardown ephemeral envs using this EaaS workflow ([`security/dast.md`](./security/dast.md)).

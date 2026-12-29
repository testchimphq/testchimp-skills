# /testchimp run QA

## Command routing note

Read this note after this file is loaded.

[`references/run-qa.md`](run-qa.md): workflow **`run-qa`**; **Preamble #4**; Analyze → Plan → Execute → Validate → Phase 5 (smart smoke) → Phase 6 → Phase 7. Platform scope: [`platform-scope.md`](platform-scope.md).

**Synonym:** `/testchimp test` (same workflow **`run-qa`** — use either prompt).

This document defines the **strict workflow** for Run QA with TestChimp (typically on a PR / feature branch).

**Changed an existing SmartTest?** Flag it with `mark-tests-for-review` before finishing: [Flag changed tests for re-verification](./policies-and-traceability.md#flag-changed-tests-for-re-verification).

> **Workflow overlay (skill ≥ 1.0.0)** — **Workflow id:** `run-qa` (canonical prompt **`/testchimp run QA`**; synonym **`/testchimp test`**). **Policy:** `plans/knowledge/policies/run-qa.policy.md` (or `--policy` / matching frontmatter; fallback `ai-test-instructions.md`). Default subflow order includes **`run-smart-smoke`** after create-tests (see [`assets/policies/run-qa.policy.md`](../assets/policies/run-qa.policy.md)). **Plan path:** `knowledge/workflow_plans/run-qa/<workflow_execution_id>.plan.md`. After Plan: write file → **`upsert-plans-support-file`** (blocking) → explicit user approval (unless `--mode=non-interactive` or policy `allow-execute-without-approval`) → Execute. Persist **ULID** `workflow_execution_id` in frontmatter; on mutating actions call **`report-agent-action`** (best-effort) with that same id. **Before treating the run as done:** [Report workflow execution](./policies-and-traceability.md#report-workflow-execution) (reconcile ledger → emit missing reports → `ACTION_COMPLETED` with `WORKFLOW` + `run-qa`). Details: [`policies-and-traceability.md`](./policies-and-traceability.md). Full Smart smoke playbook: [`run-smart-smoke.md`](./run-smart-smoke.md) (Phase 5 below remains authoritative if an agent only reads this file).

> **create-tests / nested under run-qa:** When the user asked only **`/testchimp create tests`** or this playbook is reached as a **subflow of run-qa / upkeep**, do **not** start a second Plan → approve → Execute cycle. Use the parent plan’s scope and `workflow_execution_id`; run the **Execute** authorship steps for tests only (skip a nested Analyze/Plan gate and skip later run-qa-only phases unless the parent plan called for them). Standalone **`/testchimp run QA`** (or synonym **`/testchimp test`**) still follows the full phase chain below.

## Loading-reference note

Read this note after this file is loaded.

**`/testchimp test`:** satisfy **Preamble #4** before any Playwright/Mobilewright spawn. Treat it as the **full chain** through **Phase 6 (ExploreChimp)** (or branch-plan **`N/A`**) when UI SmartTests are in scope ([`run-qa.md`](run-qa.md)). An **area**, **story/scenario** or other **focus** the user names takes priority; otherwise derive context from **PR changes / recent commits**, **coding-agent conversations** about that change, and existing test plans. During Analyze, **read those conversations**, extract requirement updates, and fold them into the stories/scenarios this run authors or updates ([`run-qa.md`](run-qa.md#requirement-updates-from-coding-agent-conversations)). Load [`api-testing.md`](api-testing.md) when a scenario is designated for API automation **or** Analyze finds related API operation coverage gaps, and [`write-smarttests.md`](write-smarttests.md) for UI SmartTests.

## First run (setup guide)

It is the **first run** when [`get-onboarding-status`](./onboarding-next-step.md) returns `visible: true` and `LAUNCHPAD_STEP_CREATE_RELEASE` is `LAUNCHPAD_TODO`. If the tool is missing or fails, it is not a first run. Check once, during Analyze.

Keep the first run light so the user sees a result quickly:

- Functional tests only: author the smoke plans if the project has none, write the tests, run them.
- When the new tests include UI tests, run [`run-explorechimp.md`](./run-explorechimp.md) on them. The single plan approval covers it; do not ask separately.
- No TrueCoverage work, no nested performance authoring and no performance question.
- UI tests must record video so the user can watch and verify them: ensure the Playwright config has `use.video` mode `'on'`, as in [`template_playwright.config.js`](../assets/template_playwright.config.js). Change only that setting if it is missing or off.

The user can ask for any of the skipped work at any time, and an explicit request wins over this section.

## Primary outcome: automated tests (not manual QA)

The objective of **`/testchimp run QA`** (synonym **`/testchimp test`**) is to **produce and run automated coverage**: **API tests** and **UI SmartTests** (Playwright on web; **Mobilewright** on native mobile when **`project_type`** is **`mobile`**, **`multi-platform`**, or legacy **`ios`/`android`**), with fixtures, seeds, and probes as needed. **Strongly prefer** shipping executable specs over delegating verification to humans.

**Project type:** After locating the SmartTests root (**`.testchimp-tests`**), read that file. **Empty or missing `project_type`** → **`web`**. **`project_type=mobile`** or legacy **`ios`/`android`** → **mobile** (unified `mobilewright.config.ts`, `mobile/e2e/{common,ios,android}/`, `api/`). **`project_type=multi-platform`** → **both** configs + `web/` + `mobile/` + shared `api/`. **Authoring paths, fixture barrels, and `shared/` helpers:** [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md) (required for Plan/Execute). **Mobile UI:** [`mobilewright-smarttests.md`](./mobilewright-smarttests.md) — **`screen`** / **`device`**, **no** ai-wright. **Fixtures:** [`fixture-usage.md`](./fixture-usage.md).

**Platform scope (mobile & multi-platform, PR branch):** Before **Plan** approval, resolve which of **`web`**, **`ios`**, and **`android`** this run covers. **Inform** the user when deduction is confident; **ask** when ambiguous. Persist **`## Platform scope (this run)`** on the branch plan and require **User confirmed: yes** before **Execute**. See [`platform-scope.md`](./platform-scope.md).

## “Run tests” / CI green vs `/testchimp run QA`

- **“Run tests” / CI green** (colloquial or CI-only checks) means at minimum **Phase 4: Validate** is **green** for the relevant automated specs: real runner, scenario links, and agreed validation bar met.
- **`/testchimp run QA`** (synonym **`/testchimp test`**) means this document’s **full phase chain** through **Phase 5 (Smart smoke)**, then **Phase 6 (ExploreChimp)** whenever the PR/branch plan scope includes **new or materially changed UI SmartTests** (specs that drive real UI and use **`markScreenState`** or will once stable—especially when new screen-states are introduced), unless the branch plan records **`N/A`** with a **one-line rationale** under **Phase 2, section 7** (same user approval window as the rest of the plan). **`N/A`** is the **exception** (e.g. API-only change, no UI journey, user declined cost)—not the default. **`/testchimp explore`** remains the path when exploration is the **primary** task; Phase 6 reuses the same playbook after Smart smoke.

- **Recommend manual testing only as a last resort**—when automation is genuinely blocked after documented attempts (e.g. missing credentials the user must supply, hardware-only flows, legal restriction), and the branch plan must state **why** automation was not completed and what remains.
- Do **not** substitute “user should click through X” for missing SmartTests/API tests when the stack and requirements support automation.

## Arrange, Act, Assert: universal shape for every test

**Every** automated test you add or extend—**UI SmartTest** (Playwright) or **API test**—follows **Arrange → Act → Assert** (same order, same meaning):

| Phase | Meaning | What the Plan must capture |
|--------|---------|----------------------------|
| **Arrange** | **World state before the first meaningful step** | What entities, relationships, flags, auth, and external posture must be true *before* **Act** runs. This is where you choose **strategy** (fixtures, seeds, mocks, clock)—not implementation yet. |
| **Act** | **The behavior under test** | Ordered **steps** the user or client performs (navigation, clicks, form fills, API calls). This is the **stimulus** you will automate. |
| **Assert** | **Expected outcomes after Act** | **UI**: what must be visible or absent on screen. **Backend / system**: persisted or async truth the UI might not show—via **probe/read** endpoints when needed. |

**Why the Plan forces three headings per test:** Vague plans skip straight to “write a test” and then discover missing data or no way to verify the backend. Requiring **Arrange**, **Act**, and **Assert** as separate written sections **forces** you to (1) define posture clearly enough for a **fixture / seed audit** to run, (2) bound scope so **Act** is not a grab bag, and (3) decide **how** you will prove success (**DOM-only vs probes**). **Execute** then follows **[Batched order (Execute phase)](#batched-order-execute-phase)**: implement support for **Arrange** (seeds + fixtures) and **Assert** (probes) before coding **Act** in the spec.

**Naming in the branch plan:** Use the exact headings **`### Arrange`**, **`### Act`**, **`### Assert`** under each test (see [Required structure for each proposed test (Plan phase)](#required-structure-for-each-proposed-test-plan-phase)). Do not collapse Arrange into Act or hide assertions inside Act prose.

`/testchimp run QA` (synonym `/testchimp test`) MUST follow this flow in order:

1. **Analyze**
2. **Plan**
3. **Execute**
4. **Validate**
5. **Smart smoke** — [Phase 5](#phase-5-smart-smoke-check): impact analysis → `plans/smart-smoke/<branch>/related-tests.json`, then related-tests-only or budgeted smoke (`TESTCHIMP_SMART_SMOKE_ENABLED`); fix failures in existing tests when needed. When **`k6/journeys`** exists, also write sibling **`related-perf-tests.json`** for CI `k6/scripts/run.sh --impacted`. **Do not** execute load/volume k6 inside run-qa.
6. **ExploreChimp** — [Phase 6](#phase-6-explorechimp): **default-on** for UI SmartTest deltas once **Phase 5** is green; branch plan **`yes`** or documented **`N/A`** ([Phase 2 §7](#7-explorechimp-branch-plan-yes-or-documented-na)). Run on **new + materially changed + smoke-touched** UI specs (see Phase 6).
7. **Cleanup** (see [Phase 7: Cleanup](#phase-7-cleanup-environment-teardown))

Use this as the primary reference for `/testchimp run QA` (synonym `/testchimp test`). During **Plan** and **Execute**, load **[`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md)** first so every proposed test names its **folder**, **fixture barrel**, and **runner**. For SmartTest authoring patterns, load **[`write-smarttests.md`](./write-smarttests.md)**; for **mobile** UI, **[`mobilewright-smarttests.md`](./mobilewright-smarttests.md)**. For **fixtures** (`mergeTests`, `api/fixtures`, `mobile/fixtures`, `web/fixtures`, `shared/` helpers), load **[`fixture-usage.md`](./fixture-usage.md)**. For **test-only seed, teardown, and read** endpoints (discovery, proxy pattern, idempotency, post-UI assertions), load **[`seeding-endpoints.md`](./seeding-endpoints.md)**. For **sign-up / OTP / MFA / magic link / password reset**, load **[`auth-flows.md`](./auth-flows.md)** (prefer provider test mode or guarded flags; record under connect-to-test-env **`## Auth flows`**). For TrueCoverage rules (instrumentation, `plans/events/*.event.md`), load **[`instrument-truecoverage.md`](./instrument-truecoverage.md)** when RUM is in scope. For **ExploreChimp** (UX analytics on UI test pathways), load **[`run-explorechimp.md`](./run-explorechimp.md)** for env vars, operator checklist, and execution details once **Phase 2 §7** is **`yes`** (or when running **`/testchimp explore`**). **Environment:** follow **[Binding: ai-test-instructions (environment and FAQ playbook)](#binding-ai-test-instructions-environment-and-faq-playbook)** below; [`environment-management.md`](./environment-management.md) supplements that file but does **not** override it.

**Per-test planning:** In **Plan**, the agent must **list every test**, then for **each** test write **Arrange → Act → Assert** using the template in [Required structure for each proposed test (Plan phase)](#required-structure-for-each-proposed-test-plan-phase)—see [Arrange, Act, Assert: universal shape for every test](#arrange-act-assert-universal-shape-for-every-test). In **Execute**, follow [Batched order (Execute phase)](#batched-order-execute-phase) so Arrange-supporting seeds and Assert-supporting probes land **once** per batch before fixtures and test code.

### Phase gating (required)

Do **not** advance **Analyze → Plan → Execute → Validate → Phase 5 (Smart smoke) → Phase 6 (ExploreChimp) → Phase 7 (Cleanup)** until the **prior phase’s completion gate** is satisfied. **Nothing implied; nothing skipped silently.**

- For **every** gate line item: mark **done**, **blocked**, or **`N/A`** with a **one-line justification**.
- Record gate outcomes in the **branch plan file** (`<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/run-qa/<workflow_execution_id>.plan.md`) under a short **“Phase N completion”** subsection (or tick inline next to the plan checklist) so reruns are deterministic.

---

## Non-negotiables (agent guardrails for this flow)

Before running **any** Playwright / Mobilewright test command (headed or headless), or authoring **any** `ai-wright` steps (**web only**), the agent MUST follow the flow below and satisfy the gates.

- **`TESTCHIMP_API_KEY` (P0 — required on the runner process):** Any command that runs Playwright/Mobilewright with **`@testchimp/playwright`** must execute with **`TESTCHIMP_API_KEY`** set in **that process’s environment** (Execute, Validate, Phase 5, Phase 6, CI). **IDE/MCP-only** config does **not** satisfy the runner. **Resolution order:** SmartTests-root walk-up → host MCP config → read **`mcpServers.*.env.TESTCHIMP_API_KEY`** (never print) → **export** or **inject** into the shell / CI **`env:`** / wrapper used to spawn tests. If missing, blank, or placeholder, **STOP** with a blocker + fix steps (including: if only MCP was updated, reload MCP **and** ensure the **next** runner spawn inherits the key). **Reporter disabled**, **401**, and “missing key” logs → **same** remediation. If the agent **cannot verify** the key is on the test process env **before** spawning the runner, **halt** — do **not** run tests speculatively. See **`SKILL.md`** Preamble **#4** and [`run-explorechimp.md`](./run-explorechimp.md).

- **`TESTCHIMP_EXECUTION_SOURCE` (P0):** Export **`LOCAL_AGENT`** or **`CLOUD_AGENT`** on **every** runner spawn in this flow (never `CI`). See [`policies-and-traceability.md`](./policies-and-traceability.md)#execution-source-local_agent--cloud_agent.

- **Honor config reporters (P0 — never CLI `--reporter`):** Every Playwright / Mobilewright spawn **MUST** use the project’s SmartTests config as written (`playwright.config.*` / `mobilewright.config.ts`), including **`@testchimp/playwright/reporter`**. **Never** pass CLI **`--reporter`** / **`-r`** (e.g. `--reporter=list`). Playwright **replaces** config `reporter` when that flag is set, which drops TestChimp ingest, SmartTest execution history, and ExploreChimp **`exploration_end` / `journey_execution_end`** — platform explorations stay **In progress** even when specs are green. Use config + `--project` / file filters only; list/html output already comes from the config when configured. See [`run-explorechimp.md`](./run-explorechimp.md)#honor-playwright-config-reporters-p0.

- **Runner / config:** Use the config and `--project` from [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md) (`playwright.config.js` vs `mobilewright.config.ts`, `web` / `api` / `ios` / `android`). Mobile UI projects need **`projects[].use.platform`** (`ios` | `android`) for `@testchimp/playwright` TrueCoverage ([`instrument-truecoverage.md`](./instrument-truecoverage.md)).

- **Read coding-agent conversations before planning stories (REQUIRED):** During **Analyze**, read this conversation and prior conversations the user had with the coding agent about the change, extract requirement-relevant decisions, and list the resulting story/scenario creates and updates in Plan §1. Do **not** author plans from the git diff alone. Full steps: [Requirement updates from coding-agent conversations](#requirement-updates-from-coding-agent-conversations).
- **Hard prerequisite before Analyze/Plan (decision memory):**
  - Before starting **Analyze** or drafting the branch plan, read **`plans/knowledge/policies/connect-to-test-env.policy.md`** (Local Agent / CI Cloud) for environment decisions (local spin-up vs Bunnyshell/EaaS vs staging/branch path, URL resolution, health gates). **Legacy fallback only:** if that policy is missing and **`plans/knowledge/ai-test-instructions.md` already exists**, read **`## Environment Provision Strategy`** there. Do **not** create `ai-test-instructions.md` for this.
  - Also read **`plans/knowledge/policies/global.policy.md`** when present (or **`get-policies --policy-file-name global.policy.md`**): honor the **coverage target** (percent / lifecycle / verification strategy) and **Test suite management → tags** when planning and authoring tests. For each tag (`value`, **`instructions`**), decide which Playwright `tag: '@…'` values each planned test will get, and **add those tags when authoring**. Keep scenario links as `{ type: 'scenario' }` annotations only. Default seed: `@smoke` | `@regression` per instructions. Full rules: [`policies-and-traceability.md`](./policies-and-traceability.md)#global-policy--suite-tags-required-when-authoring-tests and [`write-smarttests.md`](./write-smarttests.md) §6b.
  - The Plan must reflect and preserve those decisions. Do not defer this read until Execute.

- **Plan first (no upfront smoke runs)**:
  - Do **not** start by “running a few smoke tests” or spinning up a local/ephemeral environment just to smoke the app.
  - Go through **Analyze → Plan** first so the plan can decide the required **stories/scenarios** (including updates from coding-agent conversations), **the exact list of tests to author**, and any required **seed/teardown/read (probe) endpoints** and **fixtures**.
  - Only provision/start an environment in **Execute** (after the plan makes infra needs explicit—and **seed/probe endpoint implementations are all done** per [Batched order (Execute phase)](#batched-order-execute-phase), so the backend is not restarted needlessly after each test).
- **Test list in Plan (REQUIRED)**:
  - The Plan MUST include an explicit **enumerated list of tests** to be written (e.g. one bullet or table row per SmartTest/API test, with a working title and mapping intent to scenarios).
- **Per-test Arrange → Act → Assert (REQUIRED)**:
  - For **each** test in the inventory, the Plan MUST use the full structure in [Required structure for each proposed test (Plan phase)](#required-structure-for-each-proposed-test-plan-phase): three top-level sections **in order**—**Arrange** (world state + fixtures plan + seed endpoint updates), **Act** (ordered steps under test), **Assert** (UI validations + backend validations / probes). This is the **same** AAA shape every spec will follow; the Plan is invalid without all three.
  - **Purpose check:** **Arrange** must be rich enough that [World-state → seed/fixture traceability](#world-state--seedfixture-traceability-required) can map every prerequisite to an existing fixture/seed or to **new** work. **Act** must list **concrete** steps (no “exercise the feature”). **Assert** must state **both** UI expectations and whether **backend/probe** checks are required (`N/A` only with rationale).
- **Plan structure guard (REQUIRED)**:
  - Before asking for user approval, the agent MUST **self-check every proposed test**: **Arrange → Act → Assert** headings are present **in that order**, nested subsections (**Fixtures plan**, **Seed endpoint updates**, **UI validations**, **Backend validations**) are filled or honestly **`TBD`**, and **each section is either complete** (plain-English, actionable) **or explicitly marked** as requiring **user input** (with what is missing). When the user later supplies data, those sections MUST be **updated** in the branch plan (no silent gaps).
- **Persist and reuse a per-execution Plan artifact (REQUIRED)**:
  - **Always** create/update this run’s plan at:
    - `<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/run-qa/<workflow_execution_id>.plan.md`
  - **Before planning**, **check for the existence** of that file:
    - If it exists, **read it first**, then update it based on (a) what’s already planned/done, (b) current PR diffs and plan materials, and (c) any additional user context for *this* run.
    - If it does not exist, create it and do the full Plan phase (see Phase 1).
  - The plan file must have YAML frontmatter containing:
    - `workflow_id: run-qa`
    - `workflow_execution_id: <ulid>`
    - `LastRunOnCommit: <commit_sha>` (HEAD when this plan was last updated)
    - `PlanApproved: pending` (set to `yes` after user approval; `yes` + `ApprovedBy: auto` when `--mode=non-interactive`; or `policy-non-interactive` when policy allows)
  - The plan body must contain a **checklist** of action items, where each item is explicitly marked **done** (`- [x]`) or **not done** (`- [ ]`), so reruns are deterministic.
  - **Upsert (BLOCKING):** After writing/updating the plan file (and again after recording approval), call **`upsert-plans-support-file`** with `filePath: knowledge/workflow_plans/run-qa/<ulid>.plan.md` and full content. Do **not** start Execute until upsert succeeds.
- **Get explicit agreement on the Plan**: the agent MUST pause after writing/upserting the plan and wait for user approval before Execute — **unless** the prompt has **`--mode=non-interactive`** (auto-approve with `ApprovedBy: auto`, then Execute + open a PR) **or** the resolved policy sets `allow-execute-without-approval: true` ([`policies-and-traceability.md`](./policies-and-traceability.md)#execution-mode--mode-prompt-arg).
- **Arrange drives infra (no assumptions; world-state first)**:
  - For each planned test, **Arrange** must define the **required world state** as if the environment is **empty** other than what the selected fixtures will establish—that definition is what the **fixture / seed audit** consumes to find gaps.
  - If posture requires data that cannot be created with existing fixtures, the Plan MUST prefer this chain and list the missing pieces as Execute blockers:
    1) **Reuse existing fixtures** (`<tests_root>/fixtures/`) by adding the fixture dependency to the test signature.
    2) **Create/update fixtures** (per-test, retry-safe; `testInfo` scoped) that call seed/probe endpoints (see [`references/fixture-usage.md`](./fixture-usage.md)).
    3) **Create/update seed/probe/teardown endpoints** to support the fixture; document under **Arrange → Fixtures plan → Seed endpoint updates** and batch-implement in Execute per [Batched order (Execute phase)](#batched-order-execute-phase).
  - If seed/probe endpoints or fixtures are missing, that is a **Plan output** and a **hard Execute blocker** until addressed in Execute.
- **Environment and provisioning:** non‑negotiable rules live under **[Binding: test-env contract (policy and legacy FAQ)](#binding-test-env-contract-policy-and-legacy-faq)**—read that subsection before **Execute** and whenever provisioning or validation misbehaves.
- **Environment before test authoring (strict):**
  - In both first-pass execution and reruns, confirm environment provisioning and target URL decisions from **`connect-to-test-env.policy.md`** (legacy: existing `ai-test-instructions.md` Environment Provision Strategy) **before authoring or executing tests** (including fixture-driven test setup). Tests are authored by executing real steps, so environment provisioning must be settled first.
- **TrueCoverage is opt-in** (see the [opt-in rule](./instrument-truecoverage.md#opt-in-rule)). When it is **not** in scope, leave it out of the Plan entirely: no question, no `N/A` row, no app changes.
- **When TrueCoverage is in scope** (web and native mobile), keep it maintained as the PR touches user-facing journeys. This is independent of the org **`TRUE_COVERAGE`** capability check above, which only soft-skips analytics queries:
  - **Web:** `@testchimp/rum-js` in the app bundle, `installTestChimp` on **`fixtures/`** or **`web/fixtures/`**, `plans/events/`, etc.
  - **Mobile native** (**`project_type=mobile`** or legacy **`ios`/`android`**): native RUM SDK ([`instrument-truecoverage.md`](./instrument-truecoverage.md)), URL scheme / intent filter + SDK handlers, `installTestChimp` on **`mobile/fixtures/index.js`** with `{ uiFixture: 'screen' }`, Mobilewright **`device`** for automation URLs.
  - Consider which **key user events** need new or updated emits for the changed behavior, and include them with their `plans/events/*.event.md` updates (including **`## Rationale`** and metadata sections).
- **Mocking belongs in the Plan (always)**:
  - Explicitly decide per test case: **real backend**, **Playwright HTTP mocking** (`page.route` / `context.route`), and (when applicable) **AIMock** for LLM-backed flows.
  - If AIMock is selected, the Plan must include: wiring tasks, enablement mechanism (env flag / config), and how to validate it is actually being used.
- **Fixtures belong in the Plan (always; favor reuse)** (lives under **Arrange → Fixtures plan** for each test):
  - For every planned UI SmartTest, the Plan MUST name the **exact fixture dependencies** (what you will add to the test signature) that establish the posture.
  - The agent MUST **search existing fixtures first** (correct barrel: `api/fixtures/`, `mobile/fixtures/`, `web/fixtures/`, or flat `fixtures/` on **web** — see [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md)) and strongly prefer reuse over creating new fixture modules.
  - Put **cross-platform seed factories** (e.g. `createSeedUser`) in **`shared/`**; wire them from domain `*.fixture.js` files under the appropriate **`fixtures/`** barrel.
  - If reuse is impossible, the Plan MUST specify: new/extended **fixtures**, **seed/probe** needs, and how the fixture proves posture (see **Assert → Backend validations** when probes are required).
  - If new fixtures/endpoints are needed, treat them as **Execute blockers** (not “nice-to-haves”).
- **Batched Execute order (REQUIRED)**:
  - During **Execute**, follow [Batched order (Execute phase)](#batched-order-execute-phase): **first** bump **`@testchimp/playwright`** to latest when behind ([`create-tests.md`](./create-tests.md) upgrade section / Preamble **#8**), then implement **all** seed endpoint updates for **all** planned tests, then **all** probe endpoint updates, then **(re)start the backend** if any endpoints changed, then **all** fixtures, **then** author tests, UI actions, and assertions per the Plan.
- **Re-run is mandatory**:
  - Any new/changed automated test MUST be executed with the real runner (UI: Playwright + browser; API: real HTTP execution) and re-run after fixes until it passes, or is explicitly recorded as failing with next steps. No “assumed pass”.
- **Scenario annotations (required; keep existing platform workflow)**:
  - The existing flow—create/update **user stories** and **test scenarios** via MCP/CLI after plan approval, with **real** `#TS-…` / `#US-…` ids—is **unchanged** and still required.
  - Every SmartTest that represents a scenario MUST include one or more Playwright scenario annotations — `{ type: 'scenario', description: '#TS-<n>' }` in the test’s `annotation` array (see `SKILL.md` guardrails and [`write-smarttests.md`](./write-smarttests.md)). **Do not** author deprecated `// @Scenario:` comments.
  - **Execution-time rule:** when **authoring** each test (per [Batched order (Execute phase)](#batched-order-execute-phase)), add the **scenario annotation(s)** to the test after the corresponding platform ids exist, consistent with the Plan’s story/scenario list.
- **Validation failure triage (REQUIRED):** see [Validation failure triage](#validation-failure-triage).
- **Cleanup (Phase 7) is mandatory**:
  - Any environment created or started during Execute (local stack, dev server, ephemeral/EaaS env) MUST be torn down in **Phase 7**, and the plan must record what was stopped/destroyed (or `N/A` with reason).
- **Blockers must be called out in the Plan**: list every known blocker with (a) owner (agent vs user), (b) the exact action required, and (c) the earliest phase it blocks.

### Binding: test-env contract (policy and legacy FAQ)

**`plans/knowledge/policies/connect-to-test-env.policy.md`** is the **authoritative contract** for how this repo provisions environments for **test authoring** and **validation**. Agents routinely break runs by ignoring it or improvising (wrong compose profile, ad hoc staging URL, skipping health wait). Treat the policy as **law** unless the user explicitly agrees to change it (then **update the policy**, bump `version`, **`upsert-policy`**).

**Legacy:** If **`plans/knowledge/ai-test-instructions.md` already exists**, its **`## Environment Provision Strategy`** and FAQ remain a **read fallback** (and optional FAQ playbook) until migrated — do **not** create that file solely for env connectivity.

**Strict rules**

1. **Read before you provision** — At the start of **Analyze** (env-relevant context) and again at the start of **Execute**, read **`connect-to-test-env.policy.md`** (`## Local Agent` / **`## CI / Cloud`**) enough to apply commands, profiles, env vars, **`BASE_URL` / `BACKEND_URL`** resolution, MCP provision steps, and “healthy” criteria. If the policy is missing and a legacy `ai-test-instructions.md` Environment Provision Strategy exists, use that; otherwise stop and author the policy ([`create-policy.md`](./create-policy.md)).
2. **No freelance environments** — Do **not** switch to a different stack (e.g. “I’ll just use staging”) because it is convenient. If the documented path fails, **fix the path or document a blocker**—do not silently pick another target.
3. **FAQ / learnings on blockers** — Prefer patching **`connect-to-test-env.policy.md`** when bring-up steps were wrong or incomplete. **Only if** `ai-test-instructions.md` already exists: also search **`## Past learnings — authoring & validation (FAQ)`** and append **`### Q:`** / **`**A:**`** entries for novel resolutions.
4. **Update after novel resolutions** — Durable startup/health/`BASE_URL` fixes go into the **policy** (version bump + upsert). Do not create `ai-test-instructions.md` just to store them.
5. **Restart/reprovision** — After seed/probe/backend changes, ensure the running environment includes those changes per the **same** env contract (restart order, reprovision, push-before-EaaS, etc.—see [Batched order (Execute phase)](#batched-order-execute-phase)).

**PR-scoped environment (critical)**

- If the branch/PR includes **backend changes** (business logic, seed/probe endpoints, auth changes, or anything the tests depend on), validation MUST run against a **PR-scoped** environment that includes that code: **local** stack from the current branch **or** **ephemeral/EaaS** from the branch—**as the connect-to-test-env policy (or legacy strategy) prescribes**.
- **Super critical:** Running against a **stable/staging** URL that does **not** include the PR’s backend changes is **not** validating the change. Do **not** use stable backends for that unless the contract explicitly allows it **and** you have verified the change is deployed there. If tests use `.env-*` with a fixed `BASE_URL`, that choice must still match the resolved env contract.

### World-state → seed/fixture traceability (required)

This checklist is the **fixture / seed audit** for **Arrange**: it turns the written world state into a concrete gap list (fixtures, seed routes, teardown, probes). Agents often under-specify **Arrange** and mark **Seed endpoint updates** as `N/A` (“lazy N/A”) while the **world state** actually requires new data, flags, or entities—that breaks **Act** (the run fails or lies) and **Assert** (you prove the wrong post-state). That is a **Plan defect**. For **every** proposed test, before the Plan structure guard passes:

1. **Enumerate entities and flags** implied by **Arrange** (users, orgs, roles, billing state, feature flags, inventory, time windows, third-party stub posture, etc.).
2. **Map each item** to an existing fixture + seed/read API **or** mark it as **missing**.
3. **If any item is missing**, the Plan MUST list **concrete** seed/teardown/read endpoint changes (routes, payloads, guards) and **fixture** file changes—not a vague “may need seed.” **`N/A`** for seed updates is allowed **only** when every Arrange requirement is already satisfied by **existing** fixtures and endpoints (name them).
4. **Cross-check Act**: steps that create or mutate data may require **teardown** or idempotent seed patterns; call that out in the consolidated **System infra updates** section.
5. **Cross-check Assert → Backend validations**: every probe must exist or be listed as new probe work—same batched implementation order as seeds.

During **Analyze**, skim **`fixtures/`** and existing seed routes **before** claiming `N/A`. During **Execute**, do not start fixture or test authoring until seed **and** probe implementations for the batch are done and the stack is restarted if required ([`seeding-endpoints.md`](./seeding-endpoints.md), [`fixture-usage.md`](./fixture-usage.md)).

### Validation failure triage

When **UI** or **backend** validations fail (during Execute or when re-running tests), the agent MUST reason whether the failure is a **bug in the system under test** or a **defect in the test** (wrong steps, incomplete Arrange, wrong expectation, unstable locator, incorrect probe).

- **If it is a system bug:** change the **application implementation** so it meets the correct expected behavior; keep the test aligned with the **intended** product behavior.
- **If it is a test bug:** change the **test** (or fixtures, seed data, or probe expectations)—do not “fix” production code to match a bad test.

---

## Required structure for each proposed test (Plan phase)

The branch plan MUST contain one block **per test** (SmartTest and/or API test), using the template below. Each block is the **written specification** of that test’s **Arrange → Act → Assert** before any code is written—see [Arrange, Act, Assert: universal shape for every test](#arrange-act-assert-universal-shape-for-every-test).

**Do not omit** the three top-level headings **`### Arrange`**, **`### Act`**, **`### Assert`**; use **`TBD (needs user: …)`** inside a subsection when something is still unknown.

### Tests to write (inventory)

First, a short **numbered list of all tests** to be authored in this run (titles only; each numbered item maps to a full **Arrange / Act / Assert** block below). For **`mobile`** / **`multi-platform`**, tag each row with **`web`**, **`ios`**, or **`android`** per [`platform-scope.md`](./platform-scope.md).

For **each** test, include **in this order**:

### Suite tags (from global policy)

**Goal:** Tag the test for suite organization using **`global.policy.md` → Test suite management → tags**.

- List each planned Playwright tag as `@smoke` / `@regression` / custom value, chosen via that tag’s **`instructions`**. A test may receive multiple tags.
- Omit this subsection only when the policy has no `tags:` entries and no legacy `annotations:` (**`N/A`** + one-line note).
- Execute must emit `tag: '@…'` on the test options; scenario links stay on `annotation` ([`write-smarttests.md`](./write-smarttests.md) §6b). Never emit `{ type: 'group' }`.

### Arrange

**Goal:** Make the **starting reality** unambiguous so the team (and the agent in **Execute**) knows **exactly** what must exist before the first step of **Act**. Poor Arrange text is the main reason seed and fixture work is underestimated.

Describe the **world state** in which the test will run: prerequisite entities and the **state they must be in** before any UI/API actions (e.g. “a signed-in user whose saved payment method is an **expired** card”, “org on trial with feature flag X off”).

- **Plain-English only** here—what must be true, not how to code it.
- **Scope:** Include auth/session, feature flags, billing or entitlements, third-party stub posture, and time-sensitive state if the scenario depends on it—anything **Act** assumes is already true.

#### Fixtures plan

**Goal:** Declare **how Arrange becomes true in automation**—which Playwright fixtures (or API client setup) will run before the test body. This is what **Execute** step “fixtures” will implement.

- **Existing fixtures to use** (names/paths; what each contributes toward Arrange).
- **New or updated fixtures** (what to add, and why).
- Reuse-first: prefer extending existing `mergeTests` / fixture modules over duplicating setup.

#### Seed endpoint updates

**Goal:** List every **backend/test-only** change required so **Arrange** is achievable. This feeds the consolidated **System infra updates** section and **Execute** batch 1 (seeds).

List **every** seed/teardown (or test-only data) **API** change required—not only net-new routes but **updates** to existing handlers (new fields, new entity types, new idempotency keys, new guards).

- For each **missing** Arrange dimension identified in the [world-state trace](#world-state--seedfixture-traceability-required), list the **endpoint**, **method/path**, and **what posture** it establishes.
- If you write **`N/A`**, the line must justify that **all** Arrange dimensions are covered by **already-implemented** seeds/fixtures you named in **Fixtures plan**—not “probably fine.”

### Act

**Goal:** Specify the **ordered stimulus**—what the test will *do*—so automation is bounded and reviewable. **Act** is not a second place to describe Arrange; it is **steps only** (user journey or API sequence).

Plain-English **numbered or bulleted** list of actions in **execution order** (navigation, clicks, form fields, API calls, waits that are part of the scenario). This is exactly what Playwright (or an API client) will reproduce.

- One step = one user- or client-visible action (split “open modal then submit” into two steps when both matter).
- If **Act** creates or mutates data that **Assert** will check via the backend, that should already be anticipated under **Assert → Backend validations** (and probes).

### Assert

**Goal:** Split **how you know the test passed** into **surface (UI)** and **truth (backend/async)** so you do not accidentally ship tests that only check the happy path in the DOM while the server is wrong.

#### UI validations

Plain-English: what the test will **verify in the browser** after **Act** (visible text, URL, error banners, disabled buttons, toasts, empty states).

#### Backend validations

Plain-English: the **expected system state** after **Act** (e.g. order **accepted**, message enqueued, row soft-deleted). Include:

- What should be true in persistence, queues, or domain state.
- **Probe / read endpoints:** when state cannot be inferred from the UI, specify **test-only read/probe** HTTP endpoints that return the data the test will assert (DB snapshots, queue depth, record lookups). If new probe endpoints are needed, list them here; implement them in the batched **probe** step in [Batched order (Execute phase)](#batched-order-execute-phase).
- If only UI-level checks are sufficient for a given test, state that backend checks are **`N/A`** with rationale.

### Plan structure guard (before user approval)

For **each** test in the inventory:

- [ ] **Suite tags** planned from **`global.policy.md`** (or **`N/A`** — policy has no tags).
- [ ] **World-state trace** completed: entities/flags from **Arrange** mapped to fixtures/seeds or explicitly listed as new work ([World-state → seed/fixture traceability](#world-state--seedfixture-traceability-required)).
- [ ] **Arrange** states a clear **world state** (not implementation); **Fixtures plan** and **Seed endpoint updates** align with that state.
- [ ] **Fixtures plan** names existing + new/updated fixtures (or `N/A` with justification if no Playwright fixture is used—rare for UI tests).
- [ ] **Seed endpoint updates** is complete or **`N/A`** only with the **strict** justification above (named existing coverage); no “TBD” hidden as `N/A`.
- [ ] **Act** lists **concrete, ordered** steps (the automation script); no Arrange-only prose mixed in as “steps.”
- [ ] **Assert** has **UI validations** and **Backend validations** subsections; probes listed where backend truth matters; each subsection is complete **or** explicitly **`TBD (needs user: …)`** / blocked.

---

## Batched order (Execute phase)

After the user approves the Plan, during **Execute** implement work in this order **across all tests** in the plan (so the backend is not cycled for every test). This order mirrors **Arrange → Act → Assert** in code: **support Arrange** (seeds, then fixtures), **support Assert** (probes), **then implement Act and Assert** in the spec (with **Assert** already specified so you do not author blind).

0. **`@testchimp/playwright` upgrade (autonomous)**  
   Before seeds, fixtures, or any runner invocation: bring **`@testchimp/playwright`** to **npm latest** at the Playwright install root and commit **`package.json` + lockfile** when bumped. Full steps: [`create-tests.md`](./create-tests.md) → *`@testchimp/playwright` upgrade*; also **SKILL.md** Preamble **#8**. Nested **create-tests** skips if this step already completed for the same `workflow_execution_id`.

1. **Seed endpoint updates (implementation)**  
   Add or change **all** seed-related routes/handlers required by **any** test’s **Arrange → Seed endpoint updates**.

2. **Probe endpoint updates (implementation)**  
   Add or change **all** test-only **read/probe** endpoints required by **any** test’s **Assert → Backend validations** (and any read helpers fixtures need).

3. **(Re)start or reprovision the backend**  
   If **any** seed or probe endpoint (or other backend test-only code) was added or changed, bring up the app-under-test **once** with those changes loaded (per `connect-to-test-env.policy.md`, or legacy Environment Provision Strategy if that is still the only contract). **Do not** start the stack before step 1–2 if those steps had work—avoid stale code.

4. **Fixture implementation**  
   Create or update **all** Playwright fixtures (and related helpers) needed so each test can obtain the **Arrange** world state.

5. **Test authoring (per test; follow the plan)**  
   For each test, in spec code—**map 1:1 from the Plan’s Arrange / Act / Assert**:

   - **Arrange (code):** Use the **fixtures** from that test’s **Fixtures plan** so the browser (or client) starts from the documented posture.
   - Add scenario **`annotation`** entries (`{ type: 'scenario', description: '#TS-…' }`) only after stories/scenarios were created in **Execute** (step before fixtures/tests, or earlier in this batch) with **real** ids from MCP/CLI — never invent, never leave plan markdown without `id:`. Do **not** write `// @Scenario:` comments.
   - Add **suite tags** from the plan’s **Suite tags** subsection / **`global.policy.md`** (e.g. `tag: '@smoke'`) — follow each tag’s **`instructions`**; do not invent values outside the policy. Never emit `{ type: 'group', description: '…' }`.
   - **Act (code):** Implement the ordered steps from the Plan’s **Act** section (UI or API automation).
   - **Assert (code):** Implement the Plan’s **Assert** section: **UI validations** plus **probe-based API checks** from **Backend validations** where specified.

6. **Run and triage**  
   Execute the real runner. On failure, apply [Validation failure triage](#validation-failure-triage) (system bug → fix product; test bug → fix test).

**Relationship to phases below:** The checklist subsections in **Phase 3: Execute** follow this order. **Phase 4: Validate** remains for **scenario-link audit** and any cross-cutting anomalies; it does not replace per-test assertions in step 5–6. **Phase 5 (Smart smoke)** runs after Phase 4 is **green** (see [Phase 5](#phase-5-smart-smoke-check)). **Phase 6 (ExploreChimp)** runs after Phase 5 when **Phase 2 §7** is **`yes`** (default for UI SmartTest deltas—see [§7](#7-explorechimp-branch-plan-yes-or-documented-na)); when **`N/A`**, skip Phase 6 per the branch plan ([`run-explorechimp.md`](./run-explorechimp.md)).

---

## Phase 1: Analyze

Goal: gather evidence and inputs needed to produce a high-signal Plan. This phase is *read-only* (no production code changes; no tests authored yet).

**Mandatory pre-step (first action):** Before any Analyze work, open **`plans/knowledge/policies/connect-to-test-env.policy.md`** (and, only if present, `plans/knowledge/ai-test-instructions.md` Environment Provision Strategy / FAQ). Use those pre-agreed decisions as constraints for planning and later execution; do not postpone this read to Execute.

**Requirement updates from coding-agent conversations (required):** The git diff shows what landed in code. Product decisions, changed acceptance criteria, and later corrections often live in the conversations the user had with the coding agent while implementing the change. During Analyze, **read those conversations**, extract requirement-relevant updates, and fold them into the stories and scenarios this run will author or update. Do **not** plan stories/scenarios from the diff and existing plans alone. Full steps: [Requirement updates from coding-agent conversations](#requirement-updates-from-coding-agent-conversations).

### Locate the workflow plan file (always first)

1. **Resolve `<MAPPED_PLANS_ROOT>`**
   - Find the mapped plans root by locating the `.testchimp-plans` marker file (see `SKILL.md` → Marker files). The directory containing `.testchimp-plans` is `<MAPPED_PLANS_ROOT>`.
2. **Mint `<workflow_execution_id>`**
   - Generate one **ULID** for this run (reuse if resuming the same incomplete execution).
3. **Resolve the plan path**
   - `<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/run-qa/<workflow_execution_id>.plan.md`
4. **Plan-file-first behavior**
   - If the file exists for this execution id: read it, then continue planning based on **existing checklist state** + new context.
   - If missing: create it (with required frontmatter), then do the full planning steps below.
   - **Legacy:** older runs may live under `knowledge/branch_test_plans/branch_<slug>.md` — prefer **`workflow_plans/run-qa/`** for new executions.

### Analyze inputs

The Analyze phase must gather:

- **Change context**
  - PR diff vs base (`origin/main...HEAD`), or an explicit fallback if not available.
- **Coding-agent conversations (required)** — Read this conversation and prior conversations the user had with the coding agent about this change, per [Requirement updates from coding-agent conversations](#requirement-updates-from-coding-agent-conversations). Extract requirement-relevant decisions. Record a short summary on the branch plan (not raw transcripts).
- **Relevant plans context**
  - Existing stories/scenarios under `plans/` that match the change context **and** the conversation-derived requirement updates.
  - Whether new stories/scenarios are needed, **or existing ones must be updated** so they match what was agreed in chat.
  - **No plans in the project at all?** Apply [Bootstrap smoke plans](#bootstrap-smoke-plans-project-has-no-plans-yet) (typical on the first run after project-init).
- **Candidate tests and posture (high level; no implementation yet)**
  - A preliminary list of **which tests** might be needed. For each, jot **rough Arrange / Act / Assert** so Phase 2 is not cold-starting—the full three-section template is still required in **Plan**.
- **Smart smoke (reconnaissance for Plan §6)** — From PR diff + existing **`plans/stories/`** and **`plans/scenarios/`** under `<MAPPED_PLANS_ROOT>`, note **likely affected** scenarios (same feature area, shared flows, touched APIs/screens). Record candidate **`#TS-…`** ids for the branch plan; Phase 5 resolves linked tests → TestLocators and writes **`plans/smart-smoke/<branch>/related-tests.json`**.
- **Related perf journeys (reconnaissance for Plan §8)** — If the SmartTests root has **`k6/journeys/**/*.js`**, note which existing journeys may be implicated (journey `scenarios` / `operations` / `paths` vs the same PR scope). Phase 5 writes **`plans/smart-smoke/<branch>/related-perf-tests.json`**. **Do not** run k6 here. Nested **`create-perf-tests`** is **opt-in (default No)** — ask only when coverage is missing; unlike ExploreChimp, do **not** default it on.
- **ExploreChimp (reconnaissance for Plan §7)** — For **UI** changes, note which SmartTests could serve **Phase 6** (**new**, **smoke-touched**, and **materially changed** UI specs; new screen-states). The **`yes`** vs **`N/A`** decision and target list are finalized in the branch plan under **[Phase 2 §7](#7-explorechimp-branch-plan-yes-or-documented-na)** (default **`yes`** for UI SmartTest deltas unless an allowed exception applies); this Analyze bullet is reconnaissance only.
- **Platform scope (mobile & multi-platform only)** — Read **`.testchimp-tests`** `project_type`. If **`mobile`** or **`multi-platform`**, apply [`platform-scope.md`](./platform-scope.md): draft **`## Platform scope (this run)`** on the branch plan (decision, confidence, rationale). **Inform** the user of the chosen platform(s) or **ask** when the PR diff does not clearly imply a single platform. Do not proceed to **Plan** user approval with **User confirmed: pending**.
- **Platform evidence (via TestChimp CLI/MCP when available)**
  - Use **TestChimp CLI** (`testchimp ...`) when MCP tools are not available.
  - **Org capabilities (soft gate):** Before using **TrueCoverage** analytics or **API operation coverage** insight below, call **`get-org-capabilities`** (CLI ≥ **0.1.29**; see [`cli.md`](./cli.md) § `get-org-capabilities`). If **`TRUE_COVERAGE`** is missing and `freeTrialActive` is `false`, skip TrueCoverage MCP/CLI analytics calls this run (note **`N/A`** + reason on the branch plan) — TrueCoverage **instrumentation** Plan work is unaffected (still soft-gated separately per [`instrument-truecoverage.md`](./instrument-truecoverage.md#capability-check-before-instrumenting--soft-gate)). If **`API_CONTRACT_COVERAGE`** is missing and `freeTrialActive` is `false`, skip the **Related API operation gaps** bullet below (note **`N/A`** + reason). If **`PERFORMANCE_TESTING`** is missing and `freeTrialActive` is `false`, skip **`list-related-perf-tests`** / `--include-perf` (note **`N/A`**); still **write** `related-perf-tests.json` from local `k6/journeys` metadata when that tree exists. Any of these gates only skip that one insight source — requirement coverage, execution history, and the rest of Analyze/Plan/Execute continue normally. If the capability call itself fails, proceed as normal (fail open) and note the check could not be confirmed.
  - Suggested queries:
    - `testchimp get-requirement-coverage --folder-path <plans/... or tests/...>` (scoped to the affected area; **omit `--branch-name`** so coverage aggregates across branch copies). On **mobile** / **multi-platform** repos, interpret multiple **`platform`** rows per scenario; add `--platform ios` or `--platform android` when analyzing one stack **in scope** for this run ([`platform-scope.md`](./platform-scope.md)).
    - `testchimp get-execution-history --folder-path <tests/...>` (recent failures/flake; omit `--branch-name` unless you need one branch only). For a single scenario’s runs: `--scenario-id <platform-scenario-uuid>` with optional `--platform web|ios|android` (CLI **≥ 0.1.6**).
    - **Related API operation gaps** (skip if **`API_CONTRACT_COVERAGE`** is gated per above): When the PR/scope touches backend or client API surface and OpenAPI roots are configured, load [`api-testing.md`](./api-testing.md) and use `get-api-operations` / `get-api-operations` to note related coverage gaps for Plan. Include available daily `runtimeObservation` evidence: prioritize uncovered high-volume/high-error operations and nominate elevated p95/p99 operations for performance-test creation/upkeep. Check window/sync freshness; missing telemetry is unknown, not zero. Do not duplicate the full create-tests API-scope playbook.
    - **Feature flag arms** (only when evaluations exist): call **`get-feature-flag-setup-status`**; if `anyEvaluationsIngested` is `false` (or the tool is missing or errors), **skip silently** (note **`N/A`** on the branch plan; no setup nag). Otherwise run `testchimp get-feature-flag-coverage --story-ordinal-ids <stories touched by the PR>` (or `--folder-path <plans/stories/...>`; omit `--branch-name` unless that branch has executions, since an unknown branch is HTTP 400). Note untested arms of flags the PR adds, changes or gates a story with. Close them per [`feature-flag-coverage.md`](./feature-flag-coverage.md). Setup itself is [`setup-feature-flag-coverage.md`](./setup-feature-flag-coverage.md), never part of this run.
    - **Related perf tests** (skip the **platform** query if **`PERFORMANCE_TESTING`** is gated): When **`k6/journeys`** exists, optionally call **`list-related-perf-tests`** and **`get-requirement-coverage --include-perf`**. Local selection still uses journey `scenarios` / `operations` / `paths` vs this PR.
  - Record results (relevant summaries) in the branch plan file (high level; no giant dumps).

### Requirement updates from coding-agent conversations

The implementation chat is often the only place a later correction, extra constraint, or changed UX expectation was agreed. Run-qa **must** read those conversations and fold the requirement updates into the stories and scenarios it authors.

**What to read (Analyze, before Plan):**

1. **This conversation** — product decisions the user made while asking for run-qa, including corrections to earlier assumptions.
2. **Prior coding-agent conversations** about the same change, branch, feature, ticket, or files in scope. Use the host's local session history when you can reach it, for example Cursor agent transcripts for this workspace, Claude Code project chats, Codex sessions, or any other local session store the host exposes. Search recent sessions by feature name, branch, ticket id, or touched paths. Read the user and agent turns that decided behaviour; skip unrelated history.
3. **AgentWatch (optional corroboration)** — if AgentWatch is set up on this machine, you may run a **read-only** `npx -y @testchimp/agentwatch@latest query --project-id <projectId>` and use its `summary` / `affected` / `newStories` / `newScenarios` as extra evidence. Raw chats stay in scope even when AgentWatch is absent or returns `hasDecisions: false`. If a pending AgentWatch plan already exists for this change, fold its proposed story/scenario updates into this run's Plan §1 instead of ignoring them.

**What to extract:** only requirement-relevant decisions: new or changed user-visible behaviour, acceptance criteria, roles and permissions, constraints, error and edge cases, UX expectations, and explicit out-of-scope. Ignore implementation debugging, tool chatter, and secrets. Do **not** paste secrets or customer data from transcripts into plans.

**What to fold in (Plan §1, then Execute):**

- Compare extracted decisions to existing stories/scenarios.
- List every story/scenario to **create** or **update** so the authored plans match what was agreed in chat, including acceptance-criteria edits on existing files.
- Tests in the inventory must target those updated scenarios, not a stale reading of the old plan text.
- Conversation-derived updates still go through the same Plan approval and Execute **create → write with `id:` → update** sequence. Chat evidence does not skip user approval.

**When prior chats are unreachable:** cloud agent with no local session store, permission denied, or no sessions in scope. Record **`N/A`** with a one-line reason on the branch plan, use this conversation plus the change context, and continue. Do **not** skip the read when the session files are available.

**Record on the branch plan:** a short **`## Requirement updates from conversations`** section: sessions read (titles or ids), the decisions that change requirements, and the stories/scenarios those decisions affect. `N/A` + reason when no conversation evidence was available.

### Bootstrap smoke plans (project has no plans yet)

The setup guide sends new projects straight from project-init to run-qa (there is no separate author-plans step), so the first run often finds an empty project. In that case run-qa writes a small starter set of plans itself.

**Trigger:** **both** are empty:

1. No story or scenario markdown under **`<MAPPED_PLANS_ROOT>/stories/`** and **`<MAPPED_PLANS_ROOT>/scenarios/`**.
2. The platform has none either: **`get-requirement-coverage`** with no folder path and `includeNonCoveredUserStories` / `includeNonCoveredTestScenarios` set to `true` returns no scenarios (plans can exist on the platform before they are synced to the repo). If the call fails, rely on (1) and note it on the branch plan.

If either source has plans, skip this section and use the normal change-scoped flow.

**What to plan (Plan §1):**

- **3 to 5 smoke user stories** for the app's **core journeys**: sign-in / sign-up, the primary create → view → edit flow of the main entity, key navigation, and anything the README or landing route calls the main feature. Derive them from the codebase (routes, screens, API handlers, README) **and** from coding-agent conversations when those sessions are available, **not only** the PR diff. Include them even when the diff is empty or the run is on `main` / `develop`.
- **1 to 3 scenarios per story** (happy path first, one meaningful negative or edge case where cheap).
- Put stories in feature-named folders under **`stories/`** and scenarios under the matching **`scenarios/`** folder ([`author-plans.md`](./author-plans.md) layout).
- Add these to **Tests to write (inventory)** with full Arrange / Act / Assert, plus any tests for the actual change scope. Tests for bootstrap scenarios get the smoke tag from **`global.policy.md`** (default **`@smoke`**).
- Record **`## Bootstrap smoke plans: yes`** on the branch plan with the list. The user approves it together with the rest of the plan.

**Execute:** create each story and scenario with the usual **create → write returned content (has `id:`) → update** sequence ([`author-plans.md`](./author-plans.md)); never invent ids. Annotate the tests with the returned **`#TS-…`** ids.

**Keep it small:** this is a starter set so coverage has something to track, not full plan coverage. Point the user at **`/testchimp author plans`** in the final report for broader plans. **§6 Smart smoke** is **`N/A`** (greenfield) for this run.

### Phase 1 completion gate (Analyze → Plan)

Before proceeding to **Plan**, the agent must record **done/blocked/`N/A`** for each item (in the branch plan file):

- [ ] Branch plan exists and was read/created.
- [ ] Change context captured (diff vs base or explicit fallback).
- [ ] **Coding-agent conversations** read for requirement updates (this conversation + prior sessions in scope), decisions summarised on the branch plan under **`## Requirement updates from conversations`**, or **`N/A`** + reason (prior chats unreachable / none in scope). Do **not** mark this done from the diff alone.
- [ ] Relevant existing plan docs identified (stories/scenarios/events/knowledge), including whether conversation-derived decisions require story/scenario **updates**.
- [ ] **Bootstrap smoke plans:** project has no stories/scenarios locally or on the platform → bootstrap set drafted per [Bootstrap smoke plans](#bootstrap-smoke-plans-project-has-no-plans-yet), or **`N/A`** (plans exist).
- [ ] **Fixture/seed discovery:** scanned the correct **`fixtures/`** barrel(s) and **`shared/`** per scaffold type ([`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md)); noted existing seed/read routes (or `N/A` + reason).
- [ ] **`connect-to-test-env.policy.md`:** re-read Local Agent / CI Cloud (or legacy `ai-test-instructions.md` Environment Provision Strategy **only if** that file already exists and policy is missing). Do not create `ai-test-instructions.md` for this — if env contract is missing, stop and recommend `/testchimp create policy connect-to-test-env` / project init.
- [ ] Coverage/execution history queried via CLI/MCP where applicable (or `N/A`).
- [ ] **Org capabilities** checked via `get-org-capabilities` (or noted as failed/skipped); TrueCoverage analytics and API operation gap queries above reflect **`TRUE_COVERAGE`** / **`API_CONTRACT_COVERAGE`** gating when off (soft-skip that insight only, not the rest of Analyze).
- [ ] **Feature flag arms:** `get-feature-flag-coverage` read for the stories in scope, or **`N/A`** (no flag evaluations ingested yet; skipped silently).
- [ ] **Smart smoke:** candidate affected scenarios noted for **Plan §6** (reconnaissance; final list refined in **Phase 5**).
- [ ] **Related perf:** `k6/journeys` present/absent noted for **Plan §8**; candidate impacted journeys (or **`N/A`** — no k6 tree).
- [ ] **ExploreChimp:** candidate UI specs noted for **Plan §7** (reconnaissance only; final **`yes`** / **`N/A`** belongs in **[Phase 2 §7](#7-explorechimp-branch-plan-yes-or-documented-na)** during **Plan**).
- [ ] **Platform scope:** for **`mobile`** / **`multi-platform`**, branch plan **`## Platform scope (this run)`** drafted; user **informed** or **asked** per [`platform-scope.md`](./platform-scope.md) (`N/A` for **web-only** `project_type`).

---

## Phase 2: Plan

Goal: produce a written plan (persisted in the branch plan file) that the user explicitly approves, and that the agent can execute deterministically.

The Plan MUST be written under the branch plan file. It MUST include the following **top-level** sections (in order), **and** the [Required structure for each proposed test (Plan phase)](#required-structure-for-each-proposed-test-plan-phase) for every listed test.

0. **Platform scope (this run)** — **Required** when **`project_type`** is **`mobile`** or **`multi-platform`**. Use the template in [`platform-scope.md`](./platform-scope.md). Filter **Tests to write**, **§6 Smart smoke**, and **§7 ExploreChimp** to platforms in scope. **Web-only** projects: omit this section or mark **`N/A`**.
1. **Test plan updates** (plans layer)
   - Stories/scenarios to create/update.
     - **Never invent IDs** means: never assume fake `#US-...` / `#TS-...` ids, and **never** plan to write story/scenario `.md` files without a platform-issued `id:` (omitting `id` is forbidden).
     - If scenarios / stories are missing for the PR changes, the Plan must explicitly list the **new** stories/scenarios to be created so the platform generates **real IDs**.
     - **Fold in conversation-derived requirement updates:** for each decision recorded under **`## Requirement updates from conversations`**, list the story/scenario to create or update (acceptance criteria, constraints, edge cases, out-of-scope). Do **not** leave a conversation-agreed behaviour only in chat or only in the diff. See [Requirement updates from coding-agent conversations](#requirement-updates-from-coding-agent-conversations).
     - If the project has **no** plans at all, also list the starter smoke stories and scenarios from [Bootstrap smoke plans](#bootstrap-smoke-plans-project-has-no-plans-yet).
     - **Timing rule**: the actual `create-user-story` / `create-test-scenario` calls (and subsequent `update-user-story` and `update-test-scenario`) must be performed **only in Execute**, **after** the user approves the Plan generated. Sequence per artifact: **create (get ordinalId) → write markdown with `id:` already set → update**. See [`author-plans.md`](./author-plans.md).
2. **Tests to write (inventory) + per-test Arrange → Act → Assert**
   - Use **[Tests to write (inventory)](#tests-to-write-inventory)** and, for **each** test, the full template under [Required structure for each proposed test (Plan phase)](#required-structure-for-each-proposed-test-plan-phase). The three sections are **mandatory** so **Arrange** drives the seed/fixture audit, **Act** defines executable steps, and **Assert** commits to UI vs probe proof—see [Arrange, Act, Assert: universal shape for every test](#arrange-act-assert-universal-shape-for-every-test).
   - **Cross-link:** The older **“Posture table”** (prerequisite entities, fixture deps, seed/probe, mocks, post-UI assertions) is **subsumed** by **Arrange** (world state + fixtures + seed updates) and **Assert** (UI + backend + probes). Mocks, if any, can be noted under **Arrange** (e.g. “HTTP mock for payment provider”) or in a short **Notes** line under that test.
   - **Feature flag arms (when Analyze found untested arms):** per test, say which flag arm(s) it runs, how the app is put into each arm (provider targeting as a user step, the app's own override, mocked bootstrap recorded `FORCED`) under **Arrange**, and the arm-specific behaviour under **Assert**. See [`feature-flag-coverage.md`](./feature-flag-coverage.md). Omit when Analyze recorded **`N/A`**.
3. **System infra updates** (product/backend) — *summary / deduplication layer*
   - A consolidated list of all **seed** and **probe** endpoint work (may duplicate what each test’s **Seed endpoint updates** and **Backend validations** already state—intentional for a single “build list”).
   - Teardown routes if needed.
   - TrueCoverage instrumentation changes (events/metadata + docs) when in scope.
4. **Test infra updates** (tests harness) — *summary*
   - Consolidated fixture/mock work (details remain per test under **Arrange → Fixtures plan**).
5. **User approval and plan structure guard**
   - **Explicit user approval:** The agent must stop until the user approves the branch plan. Record approval status in plan frontmatter when the user consents.
   - Run the [Plan structure guard (before user approval)](#plan-structure-guard-before-user-approval) for every test; record pass/fail or `TBD` items.
6. **Smart smoke scope (likely affected scenarios)**
   - List **candidate** scenario ids (**`#TS-…`**) likely affected by the PR, with a **one-line rationale** each (from **`plans/scenarios/`**, parent **`plans/stories/`**, and PR diff—not invented ids).
   - Note that **Phase 5** will resolve linked tests → TestLocators, write **`plans/smart-smoke/<branch>/related-tests.json`**, and prefer **related-tests-only** (`TESTCHIMP_SMART_SMOKE_RELATED_TESTS_ONLY`) unless the plan/user chooses budgeted smoke. Tags for budgeted mode: Playwright **`tag: '@smoke'`** only (see [`run-smart-smoke.md`](./run-smart-smoke.md)).
   - Record **`N/A`** only when the PR is **greenfield** (no existing scenarios in scope, including a [bootstrap smoke plans](#bootstrap-smoke-plans-project-has-no-plans-yet) run) or **no plausible smoke surface** (e.g. docs-only)—with one-line justification.
7. **ExploreChimp branch plan (yes or documented N/A)**
   - **Default:** When the PR/plan scope includes **new or materially changed UI SmartTests** (real UI; **`markScreenState`** in use or planned once stable—especially **new screen-states** in authored tests), record **`yes`** in §7 and list **target UI SmartTest files** (paths or globs). **Phase 6** then runs after **Phase 5: Smart smoke** is green. Treat **§7 as `yes`** in those cases unless the user **explicitly opts out** before plan approval or the case is **`N/A`** with a **one-line rationale** (e.g. **API-only** change, **no UI journey**, **user declined cost**). **`N/A`** must appear on the branch plan (same approval window as the rest of the plan)—do **not** skip Phase 6 silently or treat ExploreChimp as “only if the user asks later.”
   - **ExploreChimp target list (when `yes`):** Include **all** of: (a) **new** UI specs from this PR, (b) **materially changed** UI specs from this PR, and (c) **smoke suite** UI specs that were **run or updated** in **Phase 5** (not only net-new tests). Refresh the list on the branch plan after Phase 5 completes.
   - If **`yes`**: confirm the user accepts **extra runtime / API cost** as part of the same plan approval. Execution: **[Phase 6: ExploreChimp](#phase-6-explorechimp)** and [`run-explorechimp.md`](./run-explorechimp.md).
8. **Related performance journeys (opt-in authoring; always write the artifact)**
   - **When `k6/journeys` exists:** **Phase 5** will run `k6/scripts/select-related.sh` from the **same** impacted `#TS-…` / operations / paths as Smart smoke and write **`plans/smart-smoke/<branch>/related-perf-tests.json`** (k6-relative `file` paths such as `journeys/foo.js`). That file is what **`k6/scripts/run.sh --impacted`** (CI or `/testchimp run-perf-tests`) consumes. **Do not** execute load or volume k6 as part of run-qa.
   - **Nested `create-perf-tests`:** **Ask**, default **No** (unlike ExploreChimp §7). Approve nested authoring only when the user wants **new** journeys for uncovered change-scope. If **No** (or no k6 tree), skip authoring; still write related-perf json from **existing** journeys when the tree exists.
   - Record **`N/A`** when there is **no** `k6/journeys` tree (no perf artifact to write).
9. **Workflow checklists (phase hygiene)**
   - An **Execute checklist** (Phase 3) that mirrors [Batched order (Execute phase)](#batched-order-execute-phase) (including **step 0** `@testchimp/playwright` upgrade) plus environment bring-up, test runs, and triage.
   - A **Validate checklist** (Phase 4): scenario-link comment audit + **`markScreenState`** / atlas remediation.
   - A **Smart smoke checklist** (Phase 5): related-tests.json, related-perf-tests.json (or **`N/A`** — no k6 tree), smoke mode (related-tests-only vs budgeted), run results, fixes.
   - A **Cleanup checklist** (Phase 7): local env/process teardown and/or ephemeral environment destroy, aligned to the environment strategy used.

The Plan MUST also include:

- **Blockers** (if any) per non-negotiables.

### Phase 2 completion gate (Plan → Execute)

Before proceeding to **Execute**, the agent must record **done/blocked/`N/A`** for each (in the branch plan file):

- [ ] Plan includes **Tests to write (inventory)** and **per-test** Arrange / Act / Assert for **each** test.
- [ ] [Plan structure guard (before user approval)](#plan-structure-guard-before-user-approval) satisfied for every test (or only `TBD` with explicit user-input labels—**not** silent blanks).
- [ ] **World-state → seed/fixture** trace done for every test: consolidated **System infra** / **Test infra** lists match per-test **Arrange** (no orphan `N/A` seeds).
- [ ] Stories/scenarios to create **or update** (no fake ids) and timing rule clear.
- [ ] Conversation-derived requirement updates from Analyze are listed in Plan §1 as story/scenario creates or updates (or Analyze recorded **`N/A`** + reason).
- [ ] System infra and test infra summaries align with the per-test subsections.
- [ ] Environment strategy **matches** `plans/knowledge/ai-test-instructions.md` (no improvised alternate URLs); FAQ section **consulted** for known env pitfalls affecting this PR scope.
- [ ] User explicitly approved the plan to proceed (or `--mode=non-interactive` with `PlanApproved: yes` + `ApprovedBy: auto`, or policy `allow-execute-without-approval` + `PlanApproved: policy-non-interactive`).
- [ ] Plan file upserted via **`upsert-plans-support-file`** (`knowledge/workflow_plans/run-qa/<ulid>.plan.md`) — **blocking**.
- [ ] **Platform scope:** **`User confirmed: yes`** on branch plan (or **`N/A`** — web-only project); platform list matches inventory and §6/§7.
- [ ] **Smart smoke:** branch plan **§6** lists candidate affected scenarios (or **`N/A`** + rationale).
- [ ] **ExploreChimp:** branch plan **§7** records **`yes`** vs **`N/A`** (+ target specs when **`yes`**, including new + changed + smoke-touched UI specs); default-on policy for UI deltas applied; matches what the user approved.
- [ ] **Related perf:** branch plan **§8** records `k6/journeys` present/absent; nested create-perf **Yes/No** (default **No**); Phase 5 will write **`related-perf-tests.json`** when the tree exists.

---

## Phase 3: Execute (do the plan)

Preamble before execution: Verify that the plan doc created above is present **and** was upserted to the platform. Verify that it indicates the user has approved (`PlanApproved: yes`), `--mode=non-interactive` auto-approval (`ApprovedBy: auto`), or policy-non-interactive. If not—**PAUSE** and do **not** continue.

**Execute preamble — environment (mandatory):** Immediately after approval, re-open **`plans/knowledge/policies/connect-to-test-env.policy.md`** (legacy: existing `ai-test-instructions.md` Environment Provision Strategy only if the policy is missing) and confirm how this run will provision and target the app (**commands**, **URLs**, **MCP flows**, **health gates**). If anything is ambiguous, resolve it **before** seed/probe work—**do not** guess `BASE_URL`. If you hit a blocker, apply **[Binding: test-env contract](#binding-test-env-contract-policy-and-legacy-faq)** (patch the policy; FAQ only when the legacy file already exists).

**Execute preamble — `TESTCHIMP_API_KEY` (P0):** Before the first **`npx playwright test`** / Mobilewright invocation, confirm the **runner** process will have **`TESTCHIMP_API_KEY`** set (non-blank); resolve via **`SKILL.md`** walk-up + export if needed. If you cannot verify, **halt**—do not run tests to “see what happens.”

**Execute preamble — `@testchimp/playwright` upgrade (REQUIRED):** Before seed/probe work or any runner invocation, complete [Batched order](#batched-order-execute-phase) step **0** / [`create-tests.md`](./create-tests.md) → *`@testchimp/playwright` upgrade* (Preamble **#8**). Record the resulting version (or “already latest”) on the branch plan.

Goal: execute the approved plan in **[Batched order (Execute phase)](#batched-order-execute-phase)**, and keep the branch plan checklists updated so reruns are deterministic.

During Execute, the agent MUST maintain a checklist in the branch plan file and mark each line as **done / blocked / N/A**.

### 0) `@testchimp/playwright` upgrade

- [ ] Registry latest compared to install root; bumped with **`npm install @testchimp/playwright@latest`** when behind; **`package.json` + lockfile** included in this run’s commits when changed (or **done** — already latest / parent already bumped).

### 1) Seed endpoint updates (all tests)

- [ ] All seed endpoints from the Plan (per-test **Arrange → Seed endpoint updates** + consolidated list) are **implemented** in the product/backend code.

### 2) Probe endpoint updates (all tests)

- [ ] All probe/read endpoints from **Assert → Backend validations** (and any fixture read helpers) are **implemented**.

### 3) Environment: load new backend code (if 1 or 2 had changes)

- [ ] If **any** seed or probe (or related test-only) backend code was added or changed: environment is **(re)started or reprovisioned** so the running stack includes that code (per `ai-test-instructions.md`).
- [ ] If no backend endpoint changes in 1–2: record **`N/A`** (no restart solely for this reason).

### 4) Test plan updates (stories/scenarios on platform) — *after code is in place for seeds/probes or in parallel if independent*

- [ ] For **each** new story: **`create-user-story`** → **Write returned `content`** (already has the platform-assigned **`id:`**) → edit body if needed → **`update-user-story`**.
- [ ] For **each** new scenario: **`create-test-scenario`** → **Write returned `content`** (already has the platform-assigned **`id:`** + **`story:`**) → edit body if needed → **`update-test-scenario`**.
- [ ] For **each** existing story/scenario the approved plan updates because of conversation-derived requirement changes: edit the mapped markdown (keep **`id:`** / **`story:`**) → **`update-user-story`** / **`update-test-scenario`** with the full file.
- [ ] **Never** write story/scenario markdown that omits or blanks **`id:`** (that is not a valid “don’t invent ids” workaround). If **`update-*`** errors on missing id/story, fix by using create’s returned content — do not invent ids.
- [ ] Obtain **real** ids for scenario **`annotation`** entries from those create responses (or existing synced plan files).
- [ ] Self-check: every new/changed story/scenario path under the plans root has a non-empty **`id:`** before leaving this step.

### 5) Fixtures (all tests)

- [ ] Create/update **all** fixtures and helpers so each test’s **Arrange** posture is reachable.

### 6) Tests (authoring + validations)

- [ ] For **each** planned test: author SmartTest (and/or API test) using the named **fixtures**; add scenario **`annotation`** entries with real ids **and** suite tags from **`global.policy.md`** / the plan; implement **Act**; implement **Assert** (UI + probe API calls as planned).
- [ ] When the user pastes a platform **Copy test generate prompt** for **`TS-<n>`**: call **`get-test-scenarios`** with that ordinal, then **`get-user-stories`** for linked story ordinals returned (see [`author-plans.md`](./author-plans.md)).
- [ ] When the user pastes a **Copy test generate prompt** / **Copy prompt** / legacy **Copy script generate prompt** from the manual session viewer (or **`/testchimp author test for manual session`**): call **`get-manual-session-details`**, then follow [`author-test-from-manual-session.md`](./author-test-from-manual-session.md) (authoring-only; use **`linkedScenarioOrdinalIds`** for a single **`get-test-scenarios`** batch when plans are not synced).
- [ ] **Insufficient context fallback (only after codebase inference fails):** If a planned scenario is too thin to author and the repo/PR still does not reveal the journey, **do not invent steps** — suggest Chrome-extension manual session capture (scenario selected) and wait for the pasted prompt. Guidance: [`write-smarttests.md`](./write-smarttests.md) § **Insufficient scenario context**; docs: [manual session capture](https://docs.testchimp.io/smart-tests/creating#2-from-manual-session-capture-chrome-extension). Continue other tests that have enough context.
- [ ] **Never** invent scenario ids; only use ids from the platform.
- [ ] Re-run the real Playwright (or API) runner until pass or explicit failure with next steps.

### 7) Dogfooding note (TestChimp testing TestChimp)

If the product-under-test is TestChimp itself (or you are testing a “planning UI” feature), do **not** treat repository `plans/` files as proof of runtime state.
Your tests must establish a **world-state posture** in the target project (seed a test project and create the required plan artifacts like event files via seed endpoints + fixtures), then validate the UI against that seeded state.

### 8) Triage (ongoing)

- [ ] On red runs: apply **system bug vs test bug** reasoning; fix the correct layer; re-run.

---

## Phase 4: Validate (linkage + anomalies)

Goal: ensure the resulting test suite is correctly linked to requirements and can be trusted by TestChimp coverage/reporting. Per-test **Act** and **Assert** checks already ran in **Execute**; this phase closes **gaps in scenario linkage** and **screen/state vocabulary** for traces and atlas-backed tooling.

### What to validate

1. **Scenario-annotation audit (required)**
   - For every SmartTest that should correspond to a scenario (also confirm **suite tags** from **`global.policy.md`** are present when the policy defines tags — e.g. `@smoke` / `@regression`):
     - Confirm there is at least one Playwright annotation `{ type: 'scenario', description: '#TS-<n>' }` on the test options (`description` is **only** the id — no title).
     - Legacy specs may still use deprecated `// @Scenario: #TS-<n> …` comments; treat those as linked for coverage, but **rewrite to annotations** when you touch the file.
2. **Screen-state atlas (SmartTests) — during Validate only**
   - **Do not** spend multi-iteration **Execute** time naming every screen/state; do vocabulary work **here**, after tests pass functionally.
   - **Before** the validation run (or before editing specs for trace quality): load existing project vocabulary with **`testchimp list-screen-states`** in the **shell** (preferred for agents; see [`cli.md`](./cli.md) § **Screen-state atlas**) **or** MCP **`list-screen-states`** when MCP is available. Parse the JSON response and keep **`(screen, state)`** pairs in working memory for reuse.
   - Run the touched UI specs **headed** for this pass when possible (correct config + `--project` per **Non-negotiables**) (per **`SKILL.md`** — e.g. `npx playwright test … --headed`) and **inspect the live UI** at each transition so names match **user-visible** surfaces; do not invent markers from code paths alone. Use trace/screenshot evidence if headed runs are not possible.
   - After **stable** UI following a real transition (navigation, modal, meaningful DOM change), compare to the prior checkpoint; when the UI meaningfully changes, **reuse** an existing **`(screen, state)`** from the list when it fits; otherwise call **`testchimp upsert-screen-states`** (or MCP **`upsert-screen-states`**) **before** editing the spec, then add **`await markScreenState`** with the **exact** strings you registered. Ensure the test callback includes **`markScreenState`** (fixture from **`installTestChimp`** on the merged `test` in **`fixtures/index.js`**), then add **`await markScreenState('<Screen>', '<State>')`** (or omit the second argument for **`default`**) on the correct line so it appears in Playwright traces. **Do not** add `import { markScreenState } from '@testchimp/playwright/runtime'`.
   - **Do not** add or rely on legacy **`// @Screen:`** / **`// @State:`** comment annotations for new or updated work — that path is **legacy**; the **`markScreenState` fixture** is canonical for new specs.
3. **Anomaly handling (required)**
   - If a test is missing a scenario **`annotation`** (and has no deprecated `// @Scenario:` link either):
     - Treat it as an anomaly.
     - Determine whether a relevant scenario already exists (from plans, or by querying TestChimp).
     - If it exists: add the scenario **`annotation`**.
     - If it does not exist: create the scenario via **MCP tools first** (fallback to CLI) using **create → write with `id: TS-…` → update**, then add the annotation using the real returned ID.
   - Never hallucinate `#TS-*` ids - only use ones returned by using create-test-scenario exposed by cli / mcp.
   - Never “fix” a missing scenario by writing `plans/scenarios/**/*.md` without a platform **`id:`**.

### Phase 4 completion gate (Validate → Phase 5)

Record in branch plan file:

- [ ] Scenario-annotation audit completed for all touched/new SmartTests.
- [ ] Suite tags from **`global.policy.md`** present on touched/new SmartTests (or **`N/A`** — policy has no tags).
- [ ] Any missing links remediated (scenario created if needed; annotations added).
- [ ] Screen/state vocabulary: **`testchimp list-screen-states`** (CLI) or MCP **`list-screen-states`** was used before atlas / `markScreenState` edits (or **`N/A`** with reason — e.g. no UI SmartTests touched).
- [ ] Meaningful UI transitions in touched SmartTests have **`markScreenState`** at the right step, or **`N/A`** with reason (no meaningful transitions in scope).
- [ ] **Feature flag arms** (only when Analyze found untested arms): after the final green Validate run, `get-feature-flag-coverage --story-ordinal-ids …` re-read and the closed arms reported (`ARM_TESTED` vs `ARM_TESTED_FORCED`), or **`N/A`**.
- [ ] Any remaining anomalies explicitly listed with next steps (only if blocked).
- [ ] **Handoff to Phase 5:** Confirm **`TESTCHIMP_API_KEY`** on the runner and correct config/`--project` per scaffold (see non-negotiables). If branch plan **§6** is **`N/A`**, record that scenario identification still runs from PR + plans but no linked specs are expected—or skip Phase 5 per plan rationale.
- [ ] **Authored-tests batch URL captured** from the final green Validate spawn (`[TestChimp] Batch invocation view:`) — or **`N/A`** (no new/changed specs). Do **not** reuse Phase 5/6 batch ids.

### Authored-tests PR comment (after Validate, before Phase 7)

When new/changed specs were validated green: upsert one PR/MR comment with the captured batch URL per [`policies-and-traceability.md`](./policies-and-traceability.md)#authored-tests-pr-comment. If the PR is created later (non-interactive `gh pr create`), comment immediately after the PR exists and **before Phase 7**. Soft-fail if no PR or no URL. **`unset TESTCHIMP_BATCH_INVOCATION_ID`** after capturing the Validate URL so Phase 5/6 mint a new batch.

### Mark plan items implementation-done (human-gated, after Validate is green)

After **Phase 4** passes and the user confirms the PR implements the planned stories/scenarios, call **`mark-plan-items-implementation-done`** (MCP) or **`testchimp mark-plan-items-implementation-done`** (CLI) with **`scenarioOrdinalIds`** / **`userStoryOrdinalIds`** — the **numeric** parts of **`TS-<n>`** / **`US-<n>`** only (not platform UUIDs). This updates **`lifecycle_fields.status`** in the DB to **`ready` for scenarios** and **`done` for user stories**; it does **not** write **`status`** into plan markdown frontmatter.

For **prioritization during `/testchimp test` Analyze**, treat a scenario as in-scope for new SmartTests when lifecycle is **`ready`** (or branch-implemented and validated — tests green on the branch). Scenario statuses are **`draft` / `ready` / `blocked` / `archived`** (no scenario **`done`**). **`/testchimp evolve` / upkeep** uses **`get-requirement-coverage`** **`rankedScenarios`** driven by **`global.policy.md` → `lifecycle_status`** (default **`ready`**; Draft+ → `draft,ready`) plus prioritization flags — server skips manual verification by default.

---

## Phase 5: Smart smoke check

> **Full guidance:** [`run-smart-smoke.md`](./run-smart-smoke.md) (`workflow-id: run-smart-smoke`) — scoping (explicit / feature branch / default + `get-workflow-executions` (`workflowId` + `latestOnly=true`) preferring `run-smart-smoke`, one fallback to legacy `run-smart-regression`), depends on connect-to-test-env, plan→approve when standalone, and `report-agent-action` on fixes. **Keep reading this section** so Phase 5 behavior is unchanged if the agent only has this file. Legacy prompt **`/testchimp run smart regression`** is a one-release synonym.

Goal: after **new/changed** tests are **authored and validated** (Phase 4), **analyze impact**, write **related TestLocators**, write **related-perf-tests.json** when **`k6/journeys`** exists (no k6 execution), collaborate on smoke config (**related-tests-only** safe default vs budgeted), enable **`TESTCHIMP_SMART_SMOKE_ENABLED`**, run via the **same** `npx playwright test` (no smart-smoke CLI flags), and **rectify** failures (test vs product per [Validation failure triage](#validation-failure-triage)).

### When to run

**Playwright smart smoke:** **Always** after **Phase 4** is green, unless the branch plan **§6** records **`N/A`** with rationale (e.g. greenfield repo with no existing scenarios, docs-only PR). **Do not** skip silently when existing plans and linked tests exist.

**Related-perf json:** Still run **[§1b](#1b-write-related-perf-testsjson-when-k6journeys-exists-blocking)** whenever **`k6/journeys`** exists, even if §6 is **`N/A`** (docs-only PRs with no Playwright smoke can still impact k6 journeys).

### 1) Analyze impact → write `related-tests.json` (BLOCKING)

**Do not** advance to smoke Execute (or Phase 6) until this file exists for the current branch — unless plan **§6** is **`N/A`** with rationale.

Using **PR diff**, **branch plan §6**, and plan markdown under **`<MAPPED_PLANS_ROOT>`**:

1. Read relevant **`plans/stories/`** and **`plans/scenarios/`** (folder paths give feature context; scenario **`story:`** frontmatter links to parent stories—see [`author-plans.md`](./author-plans.md)).
2. Select scenarios **likely affected** when they share:
   - The same **feature area**, screens, routes, or APIs touched by the PR
   - The same **user journey** or business rules changed in product code
   - **Sibling** scenarios under the same story folder when the story’s scope overlaps the PR
3. Optionally corroborate with MCP/CLI **`get-requirement-coverage`** scoped to affected **`plans/...`** folders (omit **`--branch-name`** unless you need one branch only).
4. Record on the branch plan: **`#TS-…`** id, title, **why** it is in the related set.

**Never invent** `#TS-…` ids—only ids present in plan files or returned by the platform.

From the SmartTests root (directory containing **`.testchimp-tests`**):

1. Search **`*.spec.{js,ts}`** for each affected scenario id using **both**:
   - **Canonical:** `type: 'scenario'` (or `type: "scenario"`) with `description: '#TS-<n>'` (or `"#TS-<n>"`) in the test’s `annotation` array
   - **Deprecated (still linked):** `// @Scenario: #TS-<n>` comments  
   A spec may cover **multiple** scenarios.
2. Build **TestLocators** for each matching test — paths **relative to the SmartTests / mapped tests root**; **`folderPath` must not** prefix `tests/` (e.g. `["auth"]`, not `["tests","auth"]`). Include `fileName`, `testSuite`, `testName`.
3. **Also include** TestLocators for **every new or materially changed SmartTest** authored in this run (even if already covered by a scenario annotation). Nested **`create-tests`** should already have written/updated this file — **refine** it here (merge impact-related + new/changed), do not delete new-test locators.
4. Write **`plans/smart-smoke/<branch>/related-tests.json`** (array or `{ "relatedTests": […] }`). Record the path on the branch plan under **Phase 5 completion**. Create parent dirs as needed.

### 1b) Write `related-perf-tests.json` when `k6/journeys` exists (BLOCKING)

**Do not** run k6 load/volume inside run-qa. This step only **authors the selection file** so a later CI job or `/testchimp run-perf-tests` can run `k6/scripts/run.sh --impacted`.

Skip with **`N/A`** on the branch plan only when there is **no** `k6/journeys` directory (or it contains no `*.js`). Existence of the tree is enough — even if Phase 5 Smart smoke §6 is `N/A`.

From the same impacted **`#TS-…`** list, PR-touched **operations**, and **path templates** (plus optional `list-related-perf-tests` when **`PERFORMANCE_TESTING`** is available):

1. Write a change description next to the smoke artifacts:

```json
{
  "branch": "<current-git-branch>",
  "scenarios": ["#TS-12", "#TS-44"],
  "operations": ["filesList"],
  "paths": ["/files/list"]
}
```

   Path: **`<MAPPED_PLANS_ROOT>/smart-smoke/<branch>/perf-changes.json`**. Use **`#TS-<n>`** strings that match journey `testchimp.scenarios`. Collect `operations` / `paths` from journey metadata that overlaps the PR (OpenAPI / proto / routes touched) and from the Smart smoke scenario set.

2. From the SmartTests root (parent of `k6/`):

```bash
k6/scripts/select-related.sh <MAPPED_PLANS_ROOT>/smart-smoke/<branch>/perf-changes.json
```

   Default output: **`plans/smart-smoke/<branch>/related-perf-tests.json`**. `file` entries are **k6-relative** (`journeys/foo.js`, including nested dirs). Do **not** hand-edit the generated artifact.

3. If **§8** approved nested **`create-perf-tests`**: load [`create-perf-tests.md`](./create-perf-tests.md), author **only** the approved new journeys, then **re-run** `select-related.sh` so the json includes them.

4. **Commit** `related-perf-tests.json` with the PR (same as `related-tests.json`) so CI `--impacted` can see it. Empty `selected: []` still counts as written — `--impacted` **runs nothing** (the change scope hit no journeys). A **missing** file warns and runs all journeys unless `PERF_IMPACTED_STRICT=1`. Merge-gate CI should **skip** (or set `PERF_IMPACTED_STRICT=1`) when the file is missing — do not run the full k6 suite on every PR. Typical merge-gate invocation: `K6_PROFILE=smoke k6/scripts/run.sh --impacted` against the isolated SUT (not staging).

### 2) Collaborate on smoke config

Agree with the user (or record on the plan in non-interactive mode):

- **Related-tests-only** (preferred **safe default**) — `TESTCHIMP_SMART_SMOKE_RELATED_TESTS_ONLY=true` (or `1`): run only locators from `related-tests.json`.
- **Budgeted smoke** — size via `TESTCHIMP_SMART_SMOKE_MAX_TIME_BUDGET_MINS` / `MAX_TESTS` / `SUITE_PERCENTAGE` plus optional `INCLUDE_TAGS` (Playwright **`tag: '@smoke'`** only — not group annotations). Project defaults may live in `use.testchimpSmartSmoke` (`suitePercentage: 20`, `includeTags: ['smoke']`) but **never auto-enable**.

Enable the run with **`TESTCHIMP_SMART_SMOKE_ENABLED=true`** (or `1`). Set **`TESTCHIMP_BRANCH_NAME`** to the current branch when not already set by CI.

### 3) Run the smoke suite

- **`cd`** SmartTests root; export Preamble **#4** + smart-smoke env; run per [`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md) — **same** `npx playwright test` (no `--smart-smoke` / bin flags).
- Prefer **headless** for smoke unless debugging (headed default remains for **authoring** per `SKILL.md`).
- Re-run after fixes until **pass** or each failure is **explicitly blocked** with next steps (keep smart-smoke env on re-runs).

### 4) Rectify failures

Apply [Validation failure triage](#validation-failure-triage):

- **Product regression:** fix application code; keep tests aligned with intended behavior.
- **Test outdated:** update the **existing** spec (fixtures, steps, assertions, probes)—document material changes on the branch plan for **ExploreChimp** handoff.

If a failure reveals a **missing** scenario for new behavior, add it to the branch plan backlog (create in platform during Execute rules if not already done)—do not invent ids in annotations.

### Phase 5 checklist

- [ ] Affected scenarios identified from **plans + PR** (listed on branch plan).
- [ ] **`plans/smart-smoke/<branch>/related-tests.json`** written (TestLocators for **new/changed + impact-related**; no `tests/` prefix on `folderPath`).
- [ ] **`plans/smart-smoke/<branch>/related-perf-tests.json`** written via `k6/scripts/select-related.sh` (or **`N/A`** — no `k6/journeys`). k6 **not** executed.
- [ ] Nested create-perf executed only if **§8** was **Yes** (default **No**).
- [ ] Smoke mode agreed: **related-tests-only** (safe default) or budgeted; `TESTCHIMP_SMART_SMOKE_ENABLED` (+ overrides) set.
- [ ] Smoke suite executed with real runner (**`TESTCHIMP_API_KEY`** on process) via normal `npx playwright test`.
- [ ] Failures triaged; tests and/or product updated; suite re-run to green or explicit blockers recorded.
- [ ] Branch plan **§7 ExploreChimp targets** updated to include **smoke-touched** UI specs (if **§7** is **`yes`**).
- [ ] Best-effort **`report-agent-action`** on mutating smoke fixes (same ULID as the run-qa plan).

### Phase 5 completion gate (Phase 5 → Phase 6)

Record in branch plan file:

- [ ] Affected scenarios + `related-tests.json` documented (or **`N/A`** + rationale per **§6**).
- [ ] **`related-perf-tests.json`** written (or **`N/A`** — no `k6/journeys`). No k6 load/volume run in this workflow.
- [ ] Smoke mode + run results recorded (pass / fail / blocked).
- [ ] Any **materially changed** existing specs noted for **Phase 6** ExploreChimp scope.
- [ ] **Handoff to Phase 6:** If **§7** is **`yes`**, confirm ExploreChimp target list = **union** of new UI specs, changed UI specs, and smoke-updated UI specs with **`markScreenState`** (add markers in Phase 4 or a quick Validate pass on touched smoke specs if UI flows changed).

---

## Phase 6: ExploreChimp

Goal: **UX analytics** along UI SmartTest pathways after **Phase 5** is **green** and **scenario links** + **`markScreenState`** / atlas quality meet the Validate bar on all specs in scope.

### When to run

When the **branch plan** **[§7](#7-explorechimp-branch-plan-yes-or-documented-na)** records **`yes`** and that choice was covered by the **same user approval** as the rest of the plan. **`yes`** is the **default** for PR/plan scope that includes **new or materially changed UI SmartTests** (see §7). If the plan records **`N/A`** with rationale, skip this entire phase and go to **Phase 7**.

### ExploreChimp test selection (required)

Run ExploreChimp on the **union** of:

1. **New** UI SmartTests authored for this PR (branch plan inventory).
2. **Materially changed** UI SmartTests from this PR (edits in Execute/Validate).
3. **Smoke suite** UI SmartTests that were **executed or updated** in **Phase 5** (existing linked specs—not only net-new files).

**Do not** limit Phase 6 to newly authored tests only. Pure API specs remain out of scope ([`run-explorechimp.md`](./run-explorechimp.md)).

### Phase 6 checklist

- [ ] **`TESTCHIMP_API_KEY`** verified on the **same process** that will run Playwright/Mobilewright with **`EXPLORECHIMP_ENABLED`** (P0 — non-negotiables); do not rely on MCP-only config for the child runner.
- [ ] Re-read **`plans/knowledge/ai-test-instructions.md`** (**`## ExploreChimp`** + **Environment Strategy**).
- [ ] **Spawn command honors config reporters (P0):** no CLI **`--reporter`** / **`-r`**; config includes **`@testchimp/playwright/reporter`** — see [`run-explorechimp.md`](./run-explorechimp.md)#honor-playwright-config-reporters-p0.
- [ ] Run ExploreChimp per **[`run-explorechimp.md`](./run-explorechimp.md)** on the **UI specs in the updated §7 target list**: mobile UI projects with **`use.platform`**, **`EXPLORECHIMP_ENABLED`**, **`TESTCHIMP_BATCH_INVOCATION_ID`**, **`TESTCHIMP_API_KEY`**, optional source/regex vars when **`NETWORK`** is included.
- [ ] **Exploration completion gate:** after the runner exits, confirm the exploration for **`TESTCHIMP_BATCH_INVOCATION_ID`** is **`COMPLETED_EXPLORATION`** (or apply the safety-net `exploration_end` per [`run-explorechimp.md`](./run-explorechimp.md)#exploration-completion-required); do **not** treat Phase 6 as done while status is **In progress**.
- [ ] If the plan was **`N/A`**: ensure **`N/A`** + one-line justification is already in the branch plan, then skip execution.

### Phase 6 completion gate (Phase 6 → Phase 7)

Record in branch plan file:

- [ ] ExploreChimp batch **completed** per plan, or **`N/A`** with justification (per **§7**).
- [ ] Platform exploration status is **completed** (not left **In progress**) for the batch id used.
- [ ] Target spec list matches **new + changed + smoke-touched** UI coverage (not new-only).

---

## Phase 7: Cleanup (environment teardown)

Goal: leave the developer machine / CI job in a clean state.

### What to cleanup

- **Local**: stop any local stack or dev servers started for this run (or record `N/A` if none were started).
- **Ephemeral/EaaS**: destroy any ephemeral environments provisioned for this branch (or record `N/A` if none were provisioned).

### Phase 7 completion gate (Cleanup → Done)

Record in branch plan file:

- [ ] Local processes/environments stopped (or `N/A` + reason).
- [ ] Ephemeral environments destroyed (or `N/A` + reason).
- [ ] **[Changed existing SmartTests flagged](./policies-and-traceability.md#flag-changed-tests-for-re-verification)** with `mark-tests-for-review` (or `N/A`: none changed).
- [ ] **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** done (`ACTION_COMPLETED` / `ACTION_FAILED` for `WORKFLOW` + `run-qa`).

---

## Final report (always)

At the end, report:

- What plan items were completed vs blocked.
- **Requirement updates from conversations:** sessions read and the stories/scenarios created or updated from those decisions, or **`N/A`** + reason.
- What changed in system infra (seed/probe/TrueCoverage).
- What changed in test infra (fixtures/mocks).
- What tests were added/updated and their run results.
- **Smart smoke (Phase 5):** related-tests.json path, smoke mode, run pass/fail, and any existing tests updated—or **`N/A`** with rationale.
- **Related perf (Phase 5):** related-perf-tests.json path and selected journey files (or **`N/A`** — no k6 tree). Confirm k6 load/volume was **not** run here.
- **ExploreChimp (Phase 6):** executed per branch plan **§7** (specs targeted: new + changed + smoke-touched) when **`yes`**, or **`N/A`** with rationale on the plan; whether **`## ExploreChimp`** in **`ai-test-instructions.md`** was updated.
- Validate outcomes (scenario-link audit: pass/fail/anomalies fixed).
- Any cleanup done (local env stop, ephemeral env destroy, temp artifacts removed, generated artifacts not committed).
- Whether **`ai-test-instructions.md`** FAQ (**`## Past learnings — authoring & validation (FAQ)`**) was **updated** with any new Q/A entries from this run (or explicitly **none**).

If this run added tests or instrumentation that close gaps in a coverage lens, end the report with that lens's results page link ([`coverage/README.md`](./coverage/README.md#send-the-user-to-the-results)).

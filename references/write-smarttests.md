# /testchimp test

This document explains **how to write SmartTests** for agents during the **Execution phase** of `/testchimp test` (phased flow in [`run-qa.md`](./run-qa.md)). SmartTests are **Playwright-class tests** with optional **intelligent steps** on **web** only. Optional **ExploreChimp** UX analytics reuse the same UI tests when **`markScreenState`** is in place—see **[`run-explorechimp.md`](./run-explorechimp.md)**. Here are the key points:
- Playwright / Mobilewright tests in a **tests** folder mapped in TestChimp platform,
- **Web:** natural language / intelligent steps via **ai-wright** where appropriate. **Mobile:** deterministic Mobilewright steps only (no ai-wright yet).
- scenario linking via Playwright **`annotation`** on the test (for built-in requirement traceability).
- You can use **`@testchimp/cli`** (MCP) to query coverage insights to decide what tests need authoring.

For **full** `ai-wright` API details (options, env vars, troubleshooting), see **[`ai-wright-usage.md`](./ai-wright-usage.md)** — **web projects only**. **Mobile** projects use **Mobilewright** — see **[`mobilewright-smarttests.md`](./mobilewright-smarttests.md)**. **Do not** use **`ai.act` / `ai.verify` / `ai.extract`** on mobile.

For **`plans/`** markdown, see **[`author-plans.md`](./author-plans.md)**.

**Where files go:** Read **`.testchimp-tests`**, then **[`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md)** — spec paths (`web/e2e`, `mobile/e2e/common|ios|android`, `api/`), **`shared/`** seed helpers, and which **`fixtures/index.js`** barrel each spec imports. Required during **Plan** and **Execute** ([`run-qa.md`](./run-qa.md)).

**Fixtures:** Decide **fixture dependencies** per test during planning; extend the correct barrel (`fixtures/`, `api/fixtures/`, `mobile/fixtures/`, `web/fixtures/`) and **`shared/`** helpers—see **[`fixture-usage.md`](./fixture-usage.md)**. Backend assertions: **[`seeding-endpoints.md`](./seeding-endpoints.md)**.

---

## Test writing workflow

1. **Target URL** — Ask for preview URL or local stack URL if unclear. In the `playwright.config.js` we have set  
`baseURL:process.env.BASE_URL,` - so tests should simply specify relative urls, the preview URL should be set as the `BASE_URL` env var so that the test picks up that.

2. **Decide what to write or change** — If the **TestChimp MCP server** (from **`@testchimp/cli`**) is configured in the agent environment, call the MCP tools **`get-requirement-coverage`** and **`get-execution-history`** with the request shapes in [Calling the TestChimp MCP tools](#calling-the-testchimp-mcp-tools). Combine responses with the PR diff, commits, and plan files in the repo to choose scenarios and files to touch. If MCP is not available, infer gaps from plans and existing tests.
3. **Filter manual-verification scenarios** — Once candidate scenario ordinals are known, call **`get-spec-lifecycle-details`** with those ids (`--scenario-ids` / MCP `scenarioIds`; CLI ≥ **0.1.30**). Skip any scenario whose `lifecycleFields.verification_strategy` is **`manual`** (missing → **`auto`**). To change it, put `verification_strategy: auto` or `manual` in the scenario markdown frontmatter and call **`update-test-scenario`** (create defaults to **`auto`**). Read the stored value with **`get-spec-lifecycle-details`** before authoring; a local file edit is not applied until that update succeeds.
4. **Per remaining (`auto`) scenario** — Add or update a test; reuse existing page objects, fixtures, and env conventions in the repo.
5. **Drive the real app with Playwright (no invented steps)** — Human input is often required **before** you start (URLs, accounts, feature flags, which environment to hit) **and sometimes during** a run (unexpected MFA, captcha, missing seed data, “which org should I use?”). Do not guess secrets or one-off values (unless you deem any random suitable guessed value should suffice for a specific step).

   - **Auth flows (sign-up, verify, magic link, OTP, SMS, MFA, password reset):** Load [`auth-flows.md`](./auth-flows.md) before automating real inboxes or SMS. Prefer provider test mode, a guarded app flag, seeded verified users + `storageState`, or TOTP from CI secrets. Record the choice under **`## Auth flows`** in **`connect-to-test-env.policy.md`**. Do not buy numbers or inboxes; do not hardcode codes or TOTP seeds.
   - **Discover values in the repo before asking:** Read **`.env-*`** files under the mapped tests folder (e.g. `.env-QA`) for **test-run** variables: `BASE_URL`, auth-related vars, feature toggles, etc. **Do not** store **`TESTCHIMP_API_KEY`** there — it belongs in the **shell** and MCP **`env`** (see **`SKILL.md`** Preamble **#4**). Skim **`setup/`** scripts and global setup for how auth state or data is created. Open **existing specs** in the same area to see which env vars, fixtures, and URLs peers use. Check **`## Auth flows`** in the connect-to-test-env policy when present.
   - **Ask early when something crucial is missing** — If authentication details, org/project identifiers, or other data the scenario depends on is not discoverable from the repo or plans, **ask the user before** driving the browser. If you only learn what is missing **while** interacting (e.g. login fails, wrong tenant), **stop and ask** rather than fabricating credentials or steps.
   - **Infer from codebase before giving up** — When the scenario itself is thin (e.g. a one-line title/description with no steps), still try to recover enough Arrange/Act/Assert detail from the **codebase and PR/branch changes**: touched routes/screens, UI components, APIs, existing specs/POMs/fixtures/seeds in the same feature area, and sibling scenarios under the same story. Prefer that path over asking the user to re-document the journey. In a **split-repo / multi-root** workspace, search **product workspace roots** for application source (not only the mapped TestChimp repo) — [`split-repo-workspaces.md`](./split-repo-workspaces.md).
   - **Fallback only when still stuck — manual session capture** — If, after reading the scenario/story **and** probing the codebase/changes, you still **cannot** author a credible SmartTest without inventing the user journey, **stop**. Do **not** fabricate steps. Suggest the Chrome-extension **manual session** path below (not headed Playwright takeover — that is for mid-run UI blockers when you already know the journey). Full product guide: [Creating SmartTests — from manual session capture](https://docs.testchimp.io/smart-tests/creating#2-from-manual-session-capture-chrome-extension). When the user pastes the prompt, follow [`author-test-from-manual-session.md`](./author-test-from-manual-session.md).
  - **Run in headed mode by default** — Use a **headed** Playwright run during authoring so the user (and agent) can see the browser (unless the user explicitly requests headless). The objective is to **exercise the real journey** and only write steps that were actually proven to work against the live UI.
    - Prefer running with **`--headed`** during authoring, or setting Playwright config **`use.headless = false`** for the local authoring workflow.
    - Keep CI headless unless explicitly needed; headed is mainly for interactive authoring and debugging.
   - **Multi-pass authoring (recommended):**
     1. **First pass — record behavior:** **Web:** Write the flow as real **`await page…` / `expect(…)`** calls. **Mobile:** Write the flow using **Mobilewright** fixtures (**`screen`**, **`device`**, …) per [`mobilewright-smarttests.md`](./mobilewright-smarttests.md) and upstream docs — not **`page.goto`** for native UI. Where the UI is unclear, add a short **`// intent:`** comment above the line, then the concrete API call. Do not skip on-device verification.
     2. **Second pass — harden brittle steps:** **Web only:** Re-read the spec. Where a selector-based step is likely **brittle** or **non-semantic**, replace it with **`ai.act` / `ai.verify` / `ai.extract`**, using the intent comments as guidance. **Mobile:** Improve selectors and stability using Mobilewright patterns only — **no** ai-wright. Remove redundant intent comments; **keep only comments that demarcate major sections** of the test (long flows, distinct phases).
     3. **Third pass — fit the suite:** Wire in **hooks**, **fixtures**, **`process.env`**, **page objects** (web) or shared helpers (mobile), shared **timeouts**, and project **imports** (e.g. reporter runtime) so the test matches how neighboring files are structured.

### Insufficient scenario context → suggest manual session capture (fallback)

**When this applies (strict):** Only after you have tried to author from (1) scenario + story content and (2) codebase / PR or branch changes / existing harness, and you still lack enough informational context to write Arrange → Act → Assert without guessing the product journey. Thin scenarios alone are **not** enough to trigger this if the repo clearly shows the flow.

**When this does not apply:** Prefer continuing with codebase inference, asking a narrow clarifying question (credentials, which org, feature flag), or [User takeover (headed)](#user-takeover-headed-when-the-agent-gets-stuck) when the journey is known but a live UI segment is hard.

**What to tell the user** (adapt wording; keep the steps and the doc link):

1. Install / open the **TestChimp Chrome extension** and sign in.
2. In the browser, run the journey against the app with the **scenario selected** (recommended: Test Planning → open the scenario → **Create Test** → **Record manual test steps**, then start capture in the extension so project + scenario are pre-linked).
3. Complete **Create Manual Test Record** (environment, release), **Start Capture**, exercise the flow (notes/bugs on steps optional), then **End capture** and mark pass/fail.
4. Open the session (**Executions → Manual Sessions → View**, or **View execution** from the extension).
5. Click **Copy test generate prompt** (also labeled **Copy prompt** / legacy **Copy script generate prompt**) and paste it back into this chat.
6. Point them at: [From manual session capture (Chrome extension)](https://docs.testchimp.io/smart-tests/creating#2-from-manual-session-capture-chrome-extension).

After they paste the prompt, load [`author-test-from-manual-session.md`](./author-test-from-manual-session.md), call **`get-manual-session-details`**, and author using recorded steps, screenshots, and linked scenarios — still reusing fixtures/seeds/POMs rather than blind record-replay.

Mark the blocked scenario on the branch plan (if any) as waiting on a manual session; continue other planned tests that have enough context.

### User takeover (headed) when the agent gets stuck

For **OTP / MFA / email verify / magic link / SMS**, prefer a durable approach from [`auth-flows.md`](./auth-flows.md) (provider test mode, guarded flag, seeded user, or TOTP secret) over repeated human code entry. Use takeover only when that ladder has not yet been approved or as a one-off capture before converting to an automated mechanism.

During interactive authoring, it is valid (and often necessary) to ask the user to temporarily **take over** to complete a journey segment (SSO/MFA, captcha, ambiguous UI, missing context). The key constraint is that the user must perform the actions **inside the same Playwright-controlled browser session** so the agent can incorporate them into the SmartTest.

Recommended takeover loop:

1. **Start capture before asking for takeover**
   - Enable **trace** (at least “retain-on-failure”; during authoring you may keep it on more aggressively).
   - Enable **network capture** if API-test derivation is a goal (request/response logging or HAR).
   - Optionally start **Playwright codegen** when you want high-fidelity step capture. Treat codegen output as a draft: it is often verbose and must be refactored.

2. **Ask user to complete the segment**
   - Tell the user exactly what checkpoint to reach (e.g. “get to the order confirmation screen”).
   - The user interacts with the **headed Playwright window** that the agent opened (not a separate browser).

3. **Convert captured behavior into SmartSteps**
   - Replace brittle literal click/fill chains with **`ai.act`** objectives where appropriate (“Choose an active card”, “Select plan X and continue”).
   - Add stable checkpoints with **`expect(...)`** or **`ai.verify(...)`** for user-visible outcomes.
   - If the objective is API testing, use the captured network data to author API tests (and still keep UI tests as thin smoke when needed).

4. **Validate immediately**
   - Run `npx playwright test` (still in the mapped tests root) to ensure the updated test passes end-to-end.
   - If failures occur, decide: **intended behavior change** (update test + scenario), or **real regression** (call it out; prefer fixing product code over “fixing tests”).
5. **Imports in SmartTest files** — always import from the **correct fixture barrel** ([`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md)):

   | Spec location | Import from |
   |---------------|-------------|
   | `e2e/` (**web** scaffold) | `../fixtures/index.js` (adjust depth) |
   | `web/e2e/` (**multi-platform**) | `../fixtures/index.js` → **`web/fixtures/index.js`** |
   | `api/` | `./fixtures/index.js` or `../api/fixtures/index.js` |
   | `mobile/e2e/**` | `../../fixtures/index.js` → **`mobile/fixtures/index.js`** |

   **Never** import **`test`** from **`@playwright/test`** or **`@mobilewright/test`** in **`*.spec.*`** — only from the barrel where **`installTestChimp`** was applied ([`fixture-usage.md`](./fixture-usage.md), [`instrument-truecoverage.md`](./instrument-truecoverage.md)).

   - **Web UI:** `import { ai } from 'ai-wright'` when using intelligent steps.
   - **Mobile UI:** **`screen`** / **`device`** in the callback; no ai-wright ([`mobilewright-smarttests.md`](./mobilewright-smarttests.md)).

   **`installTestChimp`** lives only in each barrel’s **`index.js`**, not in spec files.

6. **Scenario link** — Pass Playwright **`annotation`** on the test options (second argument to `test(...)`), **not** a body comment:
   - Use the **`#TS-xxx`** id that **already exists** in TestChimp (from plan markdown **`id:`**, or from MCP **`create-test-scenario`** / **`create-user-story`** responses). **Never invent** scenario or story ids: create scenarios (and parent stories if needed) **before** adding annotations so links stay stable and real.

   **Strict format rules (do not deviate):**
   - `type` must be exactly **`scenario`**
   - `description` is **only** `#TS-<n>` (leading `#` required) — **no** free-form title or other text
   - Put annotations in the test’s options object: `test('title', { annotation: [ … ] }, async (…) => { … })`
   - **Do not** write `// @Scenario:` comments (deprecated; still parsed by TestChimp for older specs, but agents must not author them)

   **Multiple scenarios in one test:** If a single test legitimately covers **more than one** scenario (e.g. one end-to-end flow that satisfies two acceptance criteria), add **additional** `{ type: 'scenario', description: '#TS-…' }` entries in the **same** `annotation` array. Do not merge multiple ids into one description.

   **Example (copy/paste shape):**

   ```js
   test('usage graphs show daily usage by project', {
     annotation: [
       { type: 'scenario', description: '#TS-2100' },
     ],
   }, async ({ page }) => {
     // ...
   });
   ```

   **Example (multiple scenario links in one test):**

   ```js
   test('checkout confirms order and sends receipt', {
     annotation: [
       { type: 'scenario', description: '#TS-101' },
       { type: 'scenario', description: '#TS-102' },
     ],
   }, async ({ page }) => {
     await page.goto('/checkout');
     // ... steps for checkout and receipt ...
   });
   ```

6b. **Suite tags from global policy (required when configured)** — In addition to scenario links, tag tests per **`plans/knowledge/policies/global.policy.md`** → **`## Test suite management` → `tags:`** (or **`get-policies --policy-file-name global.policy.md`**). These are Playwright **`tag`** options (`tag: '@smoke'`), **not** custom annotations. They organize the suite so CLI can filter (`npx playwright test --grep @smoke`); they do **not** replace scenario-link annotations.

   **Before authoring any SmartTest** in `create-tests` / `run-qa` / `upkeep` (or nested authorship):

   1. Read the global policy **`tags:`** list (if missing, fall back to legacy **`annotations:`** `values` and treat them as tags).
   2. For **each** configured tag, decide whether to apply it using that entry’s **`instructions`**. A test may receive **multiple** tags.
   3. Emit `tag: '@<value>'` or `tag: ['@a', '@b']` on the test options. Store/read policy values **without** `@`.
   4. Keep `{ type: 'scenario', description: '#TS-…' }` on the `annotation` array for requirement linking only.
   5. **Never** emit `{ type: 'group', description: '…' }` (or other suite-grouping annotations). When touching a spec that still has them, migrate to tags.
   6. Record the planned tags on the workflow plan (so Execute does not skip them).

   **Default policy (`smoke` / `regression`):** apply `@smoke` for critical-path checks intended on every PR; apply `@regression` for broader coverage outside smoke — unless the project’s `instructions` say otherwise.

   ```js
   test('guest can reach checkout with valid cart', {
     tag: '@smoke',
     annotation: [
       { type: 'scenario', description: '#TS-204' },
     ],
   }, async ({ page }) => {
     // ...
   });
   ```

   If the policy has **no** `tags:` entries (and no legacy `annotations:`), skip suite tags (scenario annotations still required). Do **not** invent tag values that are not in the policy. Details: [`policies-and-traceability.md`](./policies-and-traceability.md)#global-policy--suite-tags-required-when-authoring-tests.

7. **Screen / state atlas workflow (`markScreenState`)** — follow this exact sequence (CLI details: [`cli.md`](./cli.md) § **Screen-state atlas**):

   - **Before any Playwright run whose purpose is placing or changing `markScreenState` names:** load the project atlas **first**. In **agent shells**, prefer the **CLI** (after **`testchimp login`**, or CI **`TESTCHIMP_API_KEY`** already in the job env; **never print** the key): run **`testchimp list-screen-states`** (optional **`--environment <s>`**), parse **stdout JSON**, and keep existing **`screen` / `states[]`** pairs in working memory for reuse. **MCP** **`list-screen-states`** is equivalent when the bridge works.

   - **During authoring iterations (Execute):** focus only on getting the test stable and passing. **Do not** finalize atlas vocabulary in those early runs (it slows iteration and causes rename churn).

   - **After the test is functionally green (Validate / Phase 4):** run the spec again **for marker placement**, default **headed** (per **`SKILL.md`** — e.g. `npx playwright test path/to.spec.js --headed`, or **`--debug`**) so you can **inspect the live UI**. **Derive names from what a user would recognize on screen** (app shell, primary heading, selected tab, modal title, obvious step in a flow)—**not** from internal route strings, spec file names, or implementation-only selectors alone. When headed observation is impossible, use **Playwright trace / screenshot** evidence from that validation run instead of guessing.

   - **At each candidate transition** (navigation, modal open/close, tab switch, major content swap, route change, wizard step change):
     1. Wait until the UI is **stable** (avoid naming while the main surface is still a loading skeleton or placeholder).
     2. Compare the visible UI to the **previous** stable checkpoint; if there is **no meaningful user-visible change**, skip a new marker.
     3. If the UI **did** change in a user-meaningful way: pick **`Screen`** and **`State`**. **Reuse** an exact **`(screen, state)`** from the fetched atlas when it still describes the surface truthfully.
     4. If no existing pair fits: **register new vocabulary before editing the spec** — call **`testchimp upsert-screen-states --json-input '…'`** (or MCP **`upsert-screen-states`**) with **`screenStates`**: `[{ "screen": "…", "states": ["…"] }, …]`, then use those **exact** strings in **`await markScreenState('Screen', 'State')`**. Upsert is **idempotent**; calling it when a teammate already added a similar entry is safe.
     5. Ensure the test uses **`async` ({ …, markScreenState })** (see [Screen / state markers](#screen--state-markers-markscreenstate)), then insert **`await markScreenState('Screen', 'State?')`** immediately after the Playwright step that established that stable state.

   - Prefer markers only at **meaningful** boundaries; skip transient overlays-only states.

8. **Test naming (Playwright convention)**:
   - Use a **short, human-readable title** describing the behavior (imperative/statement form).
   - **Do not** include scenario ids (`TS-...`, `#TS-...`, `US-...`) or other IDs in the `test('...')` title.
   - **Do not** use underscores or long machine-style names; prefer spaces.

9. **Mix Playwright and AI** — Prefer plain Playwright for stable, fast paths; use **`ai.*`** when the selector-based step looks brittle or intent-driven steps are clearer (see [AI steps](#ai-steps-ai-wright-when-to-use-what)). AI steps use an agent that observes the screen to fulfill the objective, so they are typically **slower** than direct locators - though more flexible to UI variances.

---

## Recommended tests folder layout

SmartTests live under whatever folder the team mapped as **tests** in TestChimp (the on-disk name may differ; structure below applies **inside** that root). A typical layout:

```text
<mapped-tests-root>/
  pages/           # Page objects — reusable per-page helpers
  fixtures/        # mergeTests entry + domain fixtures ([fixture-usage.md](./fixture-usage.md))
  e2e/             # Many teams put specs here (or use other subfolders)
  setup/           # Global setup (see below)
  assets/          # Files used in tests (e.g. uploads)
  .env-QA          # Example env file; more environment types as needed - QA env is auto created by default
  playwright.config.js <-- unlike typical Playwright structure, in TestChimp, the config file lives inside the tests folder.
```

- **`pages/`** — Encapsulate navigation and selectors per page.
- **`fixtures/`** — Shared **`test.extend`** modules merged via **`mergeTests`**; use for per-test seed/teardown via APIs ([`fixture-usage.md`](./fixture-usage.md), [`seeding-endpoints.md`](./seeding-endpoints.md)).
- **`setup/`** — Global setup runs **before** browser tests via Playwright [project dependencies](https://playwright.dev/docs/test-global-setup-teardown#option-1-project-dependencies). Use for expensive one-time work (e.g. auth storage state). Usually excluded from the main test project with `testIgnore` in config. Auth reuse patterns: [`auth-flows.md`](./auth-flows.md).
- **`e2e/`** (and siblings) — SmartTests use **`*.spec.{js,ts}`** under the tests root.
- **`assets/`** — Static files (uploads, etc.).
- **`.env-*`** — Per-environment variables for **exercising the app under test** (e.g. **`BASE_URL`**); **QA** is a common default. Read with `process.env.VAR_NAME`. **Not** for **`TESTCHIMP_API_KEY`** (local: `testchimp login`; CI: job secret).
- **`playwright.config.js`** — Playwright config; projects using TestChimp add **`@testchimp/playwright`** reporter (≥ **0.2.0** for **`executionContext`** / per-platform coverage rollup).

Keep **`@playwright/test`** and **`playwright`** on the **same** version; use npm `overrides` if dependencies pull mismatched Playwright versions. TestChimp requires **`@playwright/test`** **>= 1.59.0** in **`SKILL.md`**. Agents should run the **Playwright toolchain check** in **`SKILL.md` Preamble checks** before authoring or executing SmartTests so the install is real, not assumed.

**Platform paths vs repo paths:** In API and MCP calls, paths are **platform-rooted**: first segment is `tests` or `plans`, then subfolders (e.g. `["tests","checkout"]`). The repo folder mapped to **tests** might be named `ui_tests` — you still pass `tests/checkout/...` in `scope.folderPath` when scoping coverage to that area.

### Running Playwright (agents)

Always execute from the **mapped SmartTests root** (the directory containing **`.testchimp-tests`**):

```bash
cd /path/to/<mapped-tests-folder>
npx playwright test
```

Use **`npx playwright …`** (install/use the project’s Playwright CLI from that folder). Do not assume the folder is literally named `tests` — resolve the path via the marker file.

---

## Calling the TestChimp MCP tools

These tools are provided by the **`@testchimp/cli`** package when it is installed and registered as an MCP server (e.g. Cursor `mcp.json`). The agent invokes them as **MCP tools** by name; arguments are JSON-shaped objects matching the schemas below. **Shell / CI equivalents** (kebab-case subcommands, flags, **`--json-input @file`**) are listed in [`cli.md`](./cli.md) — including **§ Screen-state atlas** for **`list-screen-states`** and **`upsert-screen-states`**.

**Environment (MCP process):**

| Variable | Required | Purpose |
|----------|----------|---------|
| `TESTCHIMP_API_KEY` | Yes | Authenticates to TestChimp; project is inferred from the key. Set in project **`mcp.json`** **`env`** and in the **shell** for local runs — **not** in **`.env-QA`**. |
| `TESTCHIMP_PROJECT_ID` | For RUM | Stored in the same MCP **`env`** block for TrueCoverage instrumentation (`projectId`); see [`instrument-truecoverage.md`](./instrument-truecoverage.md). |

**Environment (Playwright / ai-wright in the same session):** Export the **same** **`TESTCHIMP_API_KEY`** in the shell when running `npx playwright …` so reporters, **`ai.*`** steps, and MCP-backed flows share one project key. For **ai-wright**, agents should **only** instruct setting **`TESTCHIMP_API_KEY`** (not user PAT / mail-based auth). On **401** responses, configure the key via TestChimp → **Project Settings** → **Key management**.

### Tool: `get-requirement-coverage`

**Purpose:** Requirement / scenario coverage for SmartTests (and plans-scoped resolution when using `plans/...` paths).

**Arguments (all optional unless you need to narrow scope):**

| Field | Type | Description |
|-------|------|-------------|
| `release` | string | Optional release filter. |
| `environment` | string | e.g. `QA` (default behavior on server if omitted is environment-specific). |
| `scope` | object | Narrow by files or folder. Omit to cover the whole project. |
| `scope.folderPath` | string[] **or** string | Platform-rooted path: array of segments **or** a single slash-separated string (e.g. `"tests/checkout"` → `["tests","checkout"]`). |
| `scope.filePaths` | string[] | Paths to SmartTest files **relative to the platform tests folder root** (e.g. `e2e/checkout.spec.ts`). Prefer this over internal file ids. |
| `includeNonCoveredUserStories` | boolean | Include user stories with no coverage. Stories with **zero scenarios** are returned as uncovered whenever this is true, including when `includeNonCoveredTestScenarios` is also true. |
| `includeNonCoveredTestScenarios` | boolean | Include scenarios with no coverage. |
| `branchName` | string | Optional Git branch name when results must be limited to **one** branch. **Omit** for cross-branch coverage (default for Analyze in `/testchimp test`): aggregates all active branch copies; execution jobs are deduped by stable hash of tests-root-relative file path + Playwright test name. |
| `platform` | string | Optional: `web`, `ios`, or `android`. When set, each scenario returns at most one coverage record for that platform. When omitted, rollup follows project scaffold (see [`cli.md`](./cli.md) § Platform execution reporting). Requires **`@testchimp/cli` ≥ 0.1.6** and ingested runs from **`@testchimp/playwright` ≥ 0.2.0**. |
| `scenarioLifecycleStatuses` | string[] | Allowlist of **`draft`**, **`ready`**, **`blocked`** (also **`archived`**, **`suggested`**, **`in progress`**, **`done`**). Empty/omit = no status filter; `rankedScenarios` then leaves out `archived` and `suggested` scenarios. Invalid values such as **`approved`** return a **400** listing valid statuses. |
| `limit` | number | Top N into **`rankedScenarios`** after filter+rank (server clamps to **200**). When omitted, server uses `max_new_tests_per_workflow_execution` from `global.policy.md` if `>0`, else **20**. |
| `considerScenarioPriority` | boolean | Rank by priority high→medium→low→unset. |
| `considerSemanticCoverage` | boolean | Pack `rankedScenarios` by scenario-embedding novelty vs scenarios that already have linked SmartTests (linear-sweep min cosine distance), optionally weighed with `considerScenarioPriority`. |
| `autoVerificationOnly` | boolean | Exclude `verification_strategy=manual`. Server defaults to **true** when unset. |

**Response:** Prefer **`rankedScenarios[]`** for gap work queues when `limit` or any `consider_*` is set. With `considerSemanticCoverage`, server returns **unlinked** scenario gaps packed by embedding novelty (vs scenarios that already have linked SmartTests). Without it, returns execution gaps (empty / not-attempted / partial platform) ordered by gap severity and optional priority. Nested `userStories` / `unmappedScenarios` remain for tree views.

**Example MCP tool call (conceptual):**

```json
{
  "tool": "get-requirement-coverage",
  "arguments": {
    "environment": "QA",
    "scope": { "folderPath": ["plans", "checkout"] },
    "includeNonCoveredTestScenarios": true
  }
}
```

**Minimal call (whole project default window):**

```json
{
  "tool": "get-requirement-coverage",
  "arguments": {}
}
```

**Response identifiers:** Coverage payloads use **`scenarioOrdinalId`** / **`userStoryOrdinalId`** (and lifecycle fields on coverage records), not platform UUID primary keys. MCP/CLI/skills contracts use ordinals only (`TS-<n>` / `US-<n>`). Each **`coverageRecords[]`** entry may include **`platform`** (`web` / `ios` / `android` semantics) when the project has multi-platform rollup.

### Tool: `get-execution-history`

**Purpose:** Recent SmartTest execution history. With no `testId`, `scenarioId`, or scope (`folderPath` / `fileIds` / `filePaths`), returns **project-wide** history, including recent failures. With a scope, limits to tests in that folder or file selection. **`testId`** returns recent runs for one test; **`scenarioId`** returns runs of tests linked to that scenario.

**Arguments:** Same as `get-requirement-coverage` except there are no `includeNonCoveredUserStories` / `includeNonCoveredTestScenarios` fields. Additional fields:

| Field | Type | Description |
|-------|------|-------------|
| `testId` | string | SmartTest UUID (e.g. from `fetch-execution-report`). Recent runs for that one test. Prefer this when you have it. |
| `scenarioId` | string | Platform scenario UUID. Restricts to linked SmartTests; returns device fields (`platform`, `deviceFamily`, `osVersion`, `screenResolution`, `screenOrientation`) per run. |
| `platform` | string | Optional `web` \| `ios` \| `android` — applied as a platform dimension filter. |
| `dimensionFilters` | array | `{ dimension, values[] }` — enum dimension names (e.g. `PLATFORM_EXECUTION_JOB_FILTER_DIMENSION`) and values (`WEB`, `IOS`, `ANDROID`, device family strings, etc.). OR within dimension, AND across dimensions. |
| `limit` | number | Pagination (default 100, max 500). Applied on project-wide and scenario history. |
| `offset` | number | Pagination offset. |

### Tool: `mark-plan-items-implementation-done`

**Purpose:** After validated implementation, mark **scenarios → `ready`** and **user stories → `done`** in platform lifecycle (DB only). Scenarios do not use `done`.

| Field | Type | Description |
|-------|------|-------------|
| `scenarioOrdinalIds` | number[] | Numeric parts of `TS-<n>` ids. |
| `userStoryOrdinalIds` | number[] | Numeric parts of `US-<n>` ids. |

**Example:**

```json
{
  "tool": "mark-plan-items-implementation-done",
  "arguments": {
    "scenarioOrdinalIds": [107],
    "userStoryOrdinalIds": [118]
  }
}
```

**Example (project-wide execution history, including recent failures):**

```json
{
  "tool": "get-execution-history",
  "arguments": {}
}
```

**Example (folder-scoped execution history):**

```json
{
  "tool": "get-execution-history",
  "arguments": {
    "environment": "QA",
    "scope": { "folderPath": "tests/e2e/checkout" }
  }
}
```

(`folderPath` as a string is split on `/` into segments.)

**Example (scenario-scoped, iOS only):**

```json
{
  "tool": "get-execution-history",
  "arguments": {
    "scenarioId": "<platform-scenario-uuid>",
    "environment": "QA",
    "platform": "ios",
    "limit": 100
  }
}
```

Shell equivalent: `testchimp get-execution-history --scenario-id <uuid> --environment QA --platform ios` (see [`cli.md`](./cli.md)).

### Tool: `list-screen-states`

**Purpose:** Load the project’s **screen/state vocabulary** (relational atlas) before naming UI states in SmartTests or aligning with exploration data.

**Arguments (optional):**

| Field | Type | Description |
|-------|------|-------------|
| `environment` | string | Optional; reserved for env-scoped vocabulary when the platform uses it. |

**Minimal call:**

```json
{
  "tool": "list-screen-states",
  "arguments": {}
}
```

### Tool: `upsert-screen-states`

**Purpose:** Merge new or updated screen names and state strings into the project atlas (idempotent).

**Arguments:**

| Field | Type | Description |
|-------|------|-------------|
| `screenStates` | array | Required. Each entry: `{ "screen": "Home", "states": ["Guest", "Member"] }` (proto JSON camelCase). |

**Example:**

```json
{
  "tool": "upsert-screen-states",
  "arguments": {
    "screenStates": [
      { "screen": "Checkout", "states": ["default", "payment"] }
    ]
  }
}
```

During **Validate** (see [`run-qa.md`](./run-qa.md) Phase 4): run **`testchimp list-screen-states`** (or MCP **`list-screen-states`**) **before** marker edits; run the spec **headed** to align names with the live UI; call **`testchimp upsert-screen-states`** (or MCP **`upsert-screen-states`**) **before** adding new **`(screen, state)`** pairs to the spec; then add **`markScreenState`** to the test callback and **`await markScreenState(...)`** on the correct lines ([Screen / state markers](#screen--state-markers-markscreenstate)).

---

## Screen / state markers (`markScreenState`)

**Canonical:** `markScreenState` is registered by **`installTestChimp`** on the merged **`test`** from the **correct fixture barrel** ([`project-types-and-scaffolds.md`](./project-types-and-scaffolds.md), [`fixture-usage.md`](./fixture-usage.md)). **`installTrueCoverage`** is a **deprecated alias** of **`installTestChimp`** (identical behavior). **Do not** named-import `markScreenState` from `@testchimp/playwright/runtime` — it is not exported as a function.

Record which **screen** and **state** the UI is in after meaningful transitions:

```ts
// Spec imports { test, expect } from the barrel for that spec tree (e.g. mobile/fixtures/index.js).

test('settings notifications', async ({ page, markScreenState }) => {
  await page.goto('/settings');
  // After the step that establishes the new UI:
  await markScreenState('Settings', 'Notifications tab');
});
```

- **Second argument optional** — omit it to record a default state: `await markScreenState('Dashboard')` (treated as **`default`** downstream).
- With **`EXPLORECHIMP_ENABLED`**, the same fixture drives **ExploreChimp** local analytics (env vars, sources, network regex, batch id—see **[`run-explorechimp.md`](./run-explorechimp.md)**); with it off, it still emits a **`test.step`** so traces show `ScreenState: …`.
- A **screen** is a logical view (for example login, dashboard, checkout), not strictly URL bound.
- A **state** is a meaningful variant within a screen (for example empty cart vs cart with items).
- Place `markScreenState` only after the UI has settled to a stable state; do not mark loading spinners/skeleton/transient overlays as durable states.
- Marker insertion is expected during the **post-authoring validation pass**, not during the first drafting/debug loops.
- **Strings in code must match the atlas** you fetched with **`list-screen-states`** or registered with **`upsert-screen-states`**—avoid casual drift (e.g. `TeamSettings` vs `Team Settings`) so traces, ExploreChimp, and the relational atlas stay aligned.

**Legacy:** `// @Screen: … @State: …` (and block-comment variants) still parse on old specs; **do not** teach or add these for new work — prefer the **`markScreenState` fixture** only.

---

## AI steps (`ai-wright`): when to use what

**Web projects only.** On **mobile** / **multi-platform** native UI, skip this section — use Mobilewright ([`mobilewright-smarttests.md`](./mobilewright-smarttests.md)).

### Standard Playwright (locators, actions, `expect`)

**Pros:**

- Fast runs; predictable, repeatable steps.
- Excellent traces: you see exactly which locator ran.
- Works well with semantic locators: `getByRole`, `getByLabel`, `getByTestId` you own.
- No extra services for basic automation.

**Cons:**

- Selectors break when markup, CSS classes, or DOM depth change without user-visible change.
- Third-party widgets, shadow DOM, and canvas/video are often awkward to target cleanly.
- Brittle patterns: long CSS chains, nth-child gymnastics, text tied to copy that changes often.
- Asserting *how* something looks (layout-only) vs *what* the user sees can force non-semantic selectors.

### AI steps (`ai.act`, `ai.verify`, `ai.extract`)

See **[`ai-wright-usage.md`](./ai-wright-usage.md)** for detailed guidance on writing AI steps.

**Pros:**

- Good when the goal is stable but the DOM path is not (dynamic lists, restyled components, modals).
- Natural-language intent can replace fragile selectors.
- Strong for “does the screen show X?” style checks when DOM structure varies.

**Cons:**

- Slower than pure Playwright; depends on LLM vision.
- Failures can be harder to bisect than a single broken locator.
- Overuse can hide missing test ids or accessibility gaps you should fix in the app.

### Choosing for each step

- **Default to standard Playwright** when you can express the step with **stable, semantic** locators (`getByRole`, `getByLabel`, `getByPlaceholder`, your own `data-testid`) and straightforward assertions.
- **Prefer AI steps** when you judge that a Playwright-selector approach for **that specific step** is likely to be **brittle** (unstable structure, heavy styling hooks, vendor UI) or **non-semantic** (you would be asserting implementation details or layout instead of user-visible behavior).
- Reserve AI steps for those hotspots; keep deterministic Playwright on hot paths so tests stay fast and traces stay precise.

| API | When to use | Role |
|-----|-------------|------|
| **`ai.act(objective, { page, test })`** | Perform **actions** described in natural language when the UI is unstable or easier to specify by **intent** than by selectors. | Dismiss modals, multi-step micro-flows, coarse objectives. |
| **`ai.verify(requirement, { page, test }, options?)`** | **Assert** what appears on screen when DOM assertions are fragile. | Optional `confidence_threshold` (e.g. `85`) for stricter passes. |
| **`ai.extract(requirement, { page, test }, options?)`** | **Read** values from the page into variables. | `return_type`: `'string' \| 'string_array' \| 'int' \| 'int_array'`. |

**Always pass `{ page, test }`** to every `ai.*` call.

**Examples:**

```ts
await ai.act('Click on the top left menu icon', { page, test });

await ai.verify('Verify no error messages are shown', { page, test });

const title = await ai.extract(
  'Name displayed in the dashboard title',
  { page, test },
);
```

---

## More on linking tests to scenarios

- Format: Playwright `annotation: [{ type: 'scenario', description: '#TS-<n>' }]` with id from plans (e.g. `#TS-102`).
- `description` is **only** the ordinal id — no title text.
- Keeps traceability **in the repo** and helps agents and TestChimp associate runs with scenarios.
- Deprecated: `// @Scenario: #TS-<n> …` comments are still parsed for existing specs; **do not** author new ones.
- Also add **suite tags** from **`global.policy.md`** when configured (see §6b above) — e.g. `tag: '@smoke'` — separate from scenario `annotation` entries.

---

## Example SmartTest (full file)

Illustrative end-to-end shape: **`test` / `expect` from the correct `fixtures/index.js` barrel** (merged `test` wrapped with **`installTestChimp`**), scenario annotation + suite tag (`@smoke`), plain Playwright plus one AI step. Adjust the relative import and selectors to match the repo scaffold.

```ts
import { test, expect } from '../fixtures/index.js';
import { ai } from 'ai-wright';

test.describe('Checkout (illustrative)', () => {
  test('guest can reach checkout with valid cart', {
    tag: '@smoke',
    annotation: [
      { type: 'scenario', description: '#TS-204' },
    ],
  }, async ({ page, test, markScreenState }) => {
    await page.goto(`/shop`);
    await page.getByRole('link', { name: 'Add to cart' }).first().click();

    // Intent preserved as ai.act when the cart drawer markup is unstable across releases:
    await ai.act('Open the cart and proceed to checkout', { page, test });

    await expect(page.getByRole('heading', { name: /checkout/i })).toBeVisible();
    await markScreenState('Checkout', 'default');
    await ai.verify('Shipping form is visible with empty fields', { page, test });
  });
});
```

---

## Further reading in this bundle

- **[`ai-wright-usage.md`](./ai-wright-usage.md)** — Full `ai-wright` install, options, env vars, and hybrid vs fully-agentic tradeoffs.
- **[`SKILL.md`](../SKILL.md)** — Overview and command routing for `/testchimp` flows.

# TestChimp CLI (`@testchimp/cli`)

Use the **CLI** when the agent runs **shell commands** (CI, scripts, or hosts without MCP). Use **MCP** when the IDE/agent host exposes MCP tools. Both call the same TestChimp **`/api/mcp/*`** HTTP APIs.

**MCP API 2.0.0 / CLI ≥ 2.11.0:** this skill (`metadata.required_mcp_version` **2.0.0**, `metadata.required_cli_version` **2.11.0**) documents the **2.0.0** tool names, the **2.0.1** **`--release`** flag, **`ask-user-question-async`** (CLI **2.0.2**), **`create-security-scan`** + `upsert-release` **`focusAreas`** (CLI **2.0.3**), **`get-onboarding-status`** + **`WORKFLOW_STARTED`** + `user-id` header (CLI **2.0.5**), and **2.11.0** TrueCoverage consolidation (**`query-truecoverage`**, **`list-truecoverage-dimensions`**; legacy TrueCoverage subcommands remain callable). Prefer the consolidated TrueCoverage tools when listed; if a connected MCP server does not expose them yet (or returns unknown tool / method not found), use the legacy per-view names in the [2.11.0 migration map](#mcp-2110-truecoverage-consolidation). Hosted MCP at `https://mcp.testchimp.io/mcp` must be on **2.0.0**. Old `/api/mcp/*` paths remain hidden aliases for one client release. Release-catalog CLI flags use **`--release <label>`** (alias **`--release-version`**) and map to MCP field **`version`**. Do not pass a release label as `--version`: that is the global CLI package-version flag.

This page lists **every subcommand and flag** as implemented in the CLI (kebab-case flags; request bodies use **camelCase**). **`--json-input`** is available on every tool subcommand below except where noted; it merges **over** flags (JSON wins on conflicts).

**Screen-state atlas** (for **`markScreenState`** / ExploreChimp vocabulary): see § [**Screen-state atlas (SmartTests, traces, ExploreChimp)**](#screen-state-atlas-smarttests-traces-explorechimp) — **`list-screen-states`**, **`upsert-screen-states`**.

**Release catalog** (Release Checks / ExploreChimp targeting a release / **`/testchimp create release`**): **`upsert-release`** (create or update; optional `focusAreas`) — see § [**upsert-release**](#upsert-release); **`create-security-scan`** — see § [**create-security-scan**](#create-security-scan); **`get-release`** (omit `version` to list; pass `version` for catalog metadata; `version` + `detail=GATE` for release gating) — see § [**get-release**](#get-release); **`manage-test-run`** (omit `id` to create; `commitRange` `FIND` \| `LINK`) — see § [**manage-test-run**](#manage-test-run).

## MCP 2.0.0 migration map

Old 1.x tool names are gone. Use the 2.0.0 name and params below (same table as `@testchimp/cli` `MIGRATION.md`).

| Old tool | New tool | Notes |
|---|---|---|
| `get-eaas-config` | unchanged | standalone connectivity check; `POST /api/mcp/get_eaas_config` |
| `provision-ephemeral-environment` | `ephemeral-environment` | `action=PROVISION`, `wait=false` |
| `provision-ephemeral-environment-and-wait` | `ephemeral-environment` | `action=PROVISION` (`wait` defaults true) |
| `get-ephemeral-environment-status` | `ephemeral-environment` | `action=STATUS`, `bnsEnvironmentId` |
| `destroy-ephemeral-environment` | unchanged | still destructive |
| `report-dast-findings` | `report-scan-findings` | `scanner=DAST`, `scanId` |
| `report-sast-findings` | `report-scan-findings` | `scanner=SAST`, `scanId` |
| `report-deps-findings` | `report-scan-findings` | `scanner=DEPS`, `scanId` |
| `report-secrets-findings` | `report-scan-findings` | `scanner=SECRETS`, `scanId` |
| `list-workflow-executions` | `get-workflow-executions` | same list filters |
| `get-workflow-execution` | `get-workflow-executions` | `workflowExecutionId` |
| `get-last-run-workflow-detail` | `get-workflow-executions` | `workflowId` + `latestOnly=true` |
| `get-policy` | `get-policies` | `policyFileName` |
| `list-policies` | `get-policies` | omit `policyFileName` |
| `list-api-operation-services` | `get-api-operations` | no identity args |
| `list-api-operations` | `get-api-operations` | `rootFilePath` / `serviceKey` |
| `get-api-operation-detail` | `get-api-operations` | `id`, or `oasOperationId`, or method+path |
| `list-meeting-filter-options` | `list-meetings` | `includeFilterOptions=true` |
| `get-meeting-set` | `list-meetings` | `meetingSetId` |
| `mark-entity-distinct` | `set-entity-distinct` | `distinct` defaults true |
| `unmark-entity-distinct` | `set-entity-distinct` | `distinct=false` |
| `mark-semantic-tests-distinct` | `set-entity-distinct` | `entityType=TEST` + the two locators |
| `get-batch-view-url` | `fetch-execution-report` | response includes `batchViewUrl` |
| `get-suite-execution-stats` | `get-execution-history` | `aggregate=true` |
| `get-perf-run` | `list-perf-runs` | `runId` (+ `includeRaw`) |
| `get-release-details` | `get-release` | `version` + `detail=GATE` |
| `create-issue` | `upsert-issue` | omit `issueId`; `title` required |
| `update-issue-status` | `upsert-issue` | `issueId` + patch fields |

**Kept unchanged:** **`get-eaas-config`** is still the connectivity / first-run / auth-gate check (empty body; empty `{}` is OK, **401** is not). Do **not** replace it with `ephemeral-environment action=CONFIG`. See § [**get-eaas-config**](#get-eaas-config).

New / reshaped in 2.0.0: `list-issues`, `upsert-release`, `manage-test-run`, `ingest-scenario-execution`, `list-execution-job-dimension-values`, `list-test-planning-trends`, `select-smart-smoke-tests`. `get-org-capabilities` is unchanged as a tool name (empty body) and now includes `planLabel`, trial fields, and `chimphandsCredits`. Product Q&A tools **`ask-about-testchimp`** and **`ask-testchimp-question`** are a last-resort lookup — see § [**ask-about-testchimp**](#ask-about-testchimp--ask-testchimp-question).


## TrueCoverage fallback (from SKILL.md)

Read this section when TrueCoverage analytics are in scope and `query-truecoverage` / `list-truecoverage-dimensions` are not on the connected MCP tool list, or a call returns "unknown tool" / "method not found".

When TrueCoverage analytics are in scope, prefer **`list-truecoverage-dimensions`** then **`query-truecoverage`**; if those names are not on the connected MCP tool list, use the legacy names (`list-rum-environments`, `get-truecoverage-events`, and the other per-view tools).

If the missing name is a consolidated TrueCoverage tool (`query-truecoverage` / `list-truecoverage-dimensions`), or those names are absent from the connected tool list, use the legacy per-view tools in [`references/cli.md`](cli.md#mcp-2110-truecoverage-consolidation) instead of treating the host as too old.

Prefer **`query-truecoverage`** / **`list-truecoverage-dimensions`** and **`get-code-coverage`**. Legacy TrueCoverage names and **`get-release-code-coverage`** remain callable. If the connected MCP tool list does not expose `query-truecoverage` / `list-truecoverage-dimensions` yet, or a call returns "unknown tool" / "method not found", use the legacy per-view tools in [`references/cli.md`](cli.md#mcp-2110-truecoverage-consolidation) (`list-rum-environments`, `get-truecoverage-events`, and the other old names).

## MCP 2.11.0 TrueCoverage consolidation

Prefer the listed tools below when the connected MCP server exposes them. Older TrueCoverage tool names and CLI subcommands **remain callable**. If hosted MCP does not list the new names yet (or a call returns unknown tool / method not found), use the **Old** column until the host reloads a CLI ≥ **2.11.0** server. See § [**TrueCoverage**](#truecoverage).

| Old MCP tool / CLI subcommand | New MCP tool / CLI | Notes |
|---|---|---|
| `list-rum-environments` | `list-truecoverage-dimensions` | `kind=environments` (CLI `--kind environments`) |
| `get-truecoverage-session-metadata-keys` | `list-truecoverage-dimensions` | `kind=session-metadata-keys` (CLI `--kind session-metadata-keys`) |
| `get-truecoverage-event-metadata-keys` | `list-truecoverage-dimensions` | `kind=event-metadata-keys` + **`eventTitle`** (CLI `--kind event-metadata-keys` + `--event-title`) |
| `get-truecoverage-events` | `query-truecoverage` | `view=events` (CLI `--view events`) |
| `get-truecoverage-event-details` | `query-truecoverage` | `view=event-details` + **`eventTitle`** |
| `get-truecoverage-event-time-series` | `query-truecoverage` | `view=time-series`; optional **`metricType`** |
| `get-truecoverage-event-transition` | `query-truecoverage` | `view=transition` + **`eventTitle`** + **`nextEventTitle`** |
| `get-truecoverage-child-event-tree` | `query-truecoverage` | `view=child-tree` + **`eventTitle`** |
| `get-release-code-coverage` | `get-code-coverage` | Release optional on **`get-code-coverage`**; `coverageScope` **`CHANGED`** \| **`ALL`** (alias fixed **`CHANGED`** only) |

Scope JSON: prefer **`baseScope`** / **`comparisonScope`** on transition and child-tree views; **`baseExecutionScope`** / **`comparisonExecutionScope`** remain accepted on list/detail/time-series views; **`coverageScope`** remains on child-tree and transition (legacy names merge the same way in **`--json-input`**).

## Install

```bash
npm install -D @testchimp/cli@latest
```

Invoke with `npx -y @testchimp/cli@latest <subcommand>` ([`agent-quick-answers.md`](./agent-quick-answers.md#resolving-the-cli-to-run)).

**Platform execution reporting** needs the latest `@testchimp/playwright` on the SmartTests package (the reporter sends `executionContext` on each test end).

## Authentication and API host (`TESTCHIMP_API_KEY`, `TESTCHIMP_BACKEND_URL`, `TESTCHIMP_INGRESS_URL`)

The CLI reads **`process.env.TESTCHIMP_API_KEY`** and, when set, **`process.env.TESTCHIMP_BACKEND_URL`**. Agent-run shells often **do not** inherit the IDE MCP process environment. Playwright runners additionally use **`TESTCHIMP_INGRESS_URL`** (when set) for CI ingest — export it from the same MCP `env` into runner shells (see **`SKILL.md`** Preamble **#4**).

With `.testchimp/project.json` the CLI (2.9.0 or later) uses your `testchimp login` and nothing needs exporting; on a **401** run `testchimp whoami`, then `testchimp login`. **In older setups, before every CLI invoke** (and on any **401**), resolve env from **`.testchimp/creds.json`** (walk up from the working directory; see the fallback below) or, when there is none, from the project MCP config:

1. Resolve the **same project-scoped MCP config** used for TestChimp (the file where the user placed the key at init, or the cloud `mcp.json` that references `${TESTCHIMP_API_KEY}`). Paths are **host-specific** — see **Finding project MCP config** in **`SKILL.md`** (`.cursor/mcp.json`, `.mcp.json`, root `mcp.json`, etc.). **`.cursor` is an example, not universal.**
2. From the **SmartTests root** (folder containing `.testchimp-tests`), walk **up** the directory tree and check each candidate MCP config file until you find `mcpServers` with a **`testchimp`** server entry (or any server whose `args` include `@testchimp/cli`). If walk-up fails, search the repo for `mcp.json` / `.mcp.json` as described in **`SKILL.md`**.
3. Read from that entry’s **`env`**:
   - **`TESTCHIMP_API_KEY`** (required for auth)
   - **`TESTCHIMP_BACKEND_URL`** when present — **must** be exported for CLI/MCP; do **not** fall back to the package default prod host when this is set (staging / enterprise / self-hosted). Keys are environment-scoped; calling prod with a non-prod key yields **401**.
   - **`TESTCHIMP_INGRESS_URL`** when present — **must** be exported into Playwright/Mobilewright runner shells (CI ingest host; parallel to backend URL in mcp.json)
   - **`TESTCHIMP_PROJECT_ID`** when present (TrueCoverage RUM wiring; not required for CLI auth)
4. **`export`** those variables in the **same shell** that will run `testchimp` or Playwright (e.g. one block: `export TESTCHIMP_API_KEY=... TESTCHIMP_BACKEND_URL=... TESTCHIMP_INGRESS_URL=... TESTCHIMP_EXECUTION_SOURCE=LOCAL_AGENT` then the command). For Playwright/Mobilewright also export **`TESTCHIMP_EXECUTION_SOURCE=LOCAL_AGENT`** or **`CLOUD_AGENT`** (never `CI` from the skill) — see [`policies-and-traceability.md`](./policies-and-traceability.md)#execution-source-local_agent--cloud_agent.
5. **Never print the key** in chat, logs, or echoed commands.

**`TESTCHIMP_BACKEND_URL`:** When set in MCP `env`, it overrides the default API host (see `testchimp --help` footer). When **absent**, the CLI default (SaaS prod) is correct. On **401**, re-check that a configured backend URL was exported before assuming a bad key.

**`TESTCHIMP_INGRESS_URL`:** When set, `@testchimp/playwright` uses it for CI ingest. When absent, the reporter defaults to `https://ingress.testchimp.io` or rewrites SaaS `featureservice*` → `ingress*`.

**OAuth + bot identity (CLI ≥ 0.1.85):** `TESTCHIMP_OAUTH_TOKEN` (an OAuth access token issued by featureservice) is sent as `Authorization: Bearer`; when set, `TESTCHIMP_API_KEY` is optional. When both are sent, the bearer names the user and the key names the project. QA bots: see [QA bots § Project binding](#project-binding-cli--0188) (`--bot <botId>`). `TESTCHIMP_BOT_ID` (1–64 printable ASCII, no spaces) is sent as the `bot-id` header for QA-bot attribution; invalid values are ignored with a single stderr warning. Never print either value.

**401 remediation order:** (1) export `TESTCHIMP_BACKEND_URL` / `TESTCHIMP_INGRESS_URL` from MCP if configured → (2) export `TESTCHIMP_API_KEY` from the same entry → (3) retry. Remote MCP setups: re-run **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)) to refresh `.testchimp/creds.json` — never put the key on a command line.

**`.testchimp/creds.json` fallback (CLI ≥ 2.0.6; legacy `.testchimp/mcp.json` since 0.1.90):** When neither `TESTCHIMP_API_KEY` nor `TESTCHIMP_OAUTH_TOKEN` is set (and no `--bot` / `TESTCHIMP_BOT_ID`), the CLI itself reads the nearest `.testchimp/creds.json` at or above the current directory — else a legacy `.testchimp/mcp.json` in the same walk — and notes the file on stderr. creds.json fields map to env: `projectApiKey`→`TESTCHIMP_API_KEY`, `projectId`→`TESTCHIMP_PROJECT_ID`, `userId`→`TESTCHIMP_USER_ID`, `backendUrl`→`TESTCHIMP_BACKEND_URL`, `ingressUrl`→`TESTCHIMP_INGRESS_URL`; an optional `cliVersion` is read by the skill (run `npx @testchimp/cli@<version>`), not exported. Exported variables always win. The file must be mode 0600 (directory 0700); other copies are ignored with a stderr warning. Playwright / Mobilewright / k6 do **not** read the file — keep exporting for runners per steps 1–4.

### Remote MCP (OAuth), the connector and the plugin

Remote MCP is an **additional** way to connect; manual `npx` + `env` and Studio setups keep working unchanged.

- **Global URL (plugin, connector, extension):** `https://mcp.testchimp.io/mcp`. The sign-in names the **user**; one install serves every project. The **project comes from the repo**: pass `projectId` from `.testchimp/project.json` (or legacy `creds.json`) as the tool argument on every hosted call (CLI: the file is read for you). TestChimp checks the user is a member of that project. A QA bot's `projectApiKey` argument still wins.
- **Create a project (CLI ≥ 2.8.0, OAuth only, organisation admins):** `testchimp create-project --project-name <name> [--project-type web] [--initial-url <url>]` (MCP **`create-project`**, `POST /api/mcp/create_project`). Run `list-projects` first and confirm the name with the user. Returns `{projectId, projectName, workspaceUrl, created, nextStep}`, no API key. `list-projects` marks the sample project with `isDemo`.
- **Link a repo:** `/testchimp connect-project` ([`connect-project.md`](./connect-project.md)) lists the user's projects (`list-projects`), writes `.testchimp/project.json` and verifies over MCP (`testchimp login` is only for the CLI and local test runs).
- **Optional per-project URL (non-plugin hosts):** `https://mcp.testchimp.io/mcp?projectId=<id>` in a project MCP file still works; the `projectId` argument overrides it per call.
- **Never** run `testchimp workspace save-creds <key>` (no key as an argument). Agents use the MCP tools and the file-write path, not that CLI command.

## Quick invoke

```bash
testchimp --help
testchimp get-requirement-coverage --branch-name main
testchimp create-user-story --platform-file-path plans/stories/auth.md --title "Auth"
testchimp list-screen-states
testchimp upsert-screen-states --json-input @screen-states.json
testchimp <subcommand> -h   # flags for installed package version
```

Subcommand help is the **runtime** source of truth if a flag is added in a newer `@testchimp/cli` than this doc.

## Output contract

- **stdout:** Final JSON response from the API (machine-parseable).
- **stderr:** Human-readable progress for long operations, especially **`ephemeral-environment` (`action=PROVISION`)** (poll / “still waiting” lines). Errors go to stderr with a non-zero exit code.

## Global CLI

| Flag | Description |
|------|-------------|
| `-V`, `--version` | CLI package version (`testchimp --version`). Not a release-catalog flag. |
| `-h`, `--help` | Help for the root program or a subcommand (`testchimp <cmd> -h`). |

---

## `--json-input` (all tool commands)

| Flag | Description |
|------|-------------|
| `--json-input <json>` | Inline JSON **object** merged on top of other flags; **JSON wins** on key conflicts. |
| `--json-input @path/to/file.json` | Read JSON from disk (leading **`@`**). |

Use when nested fields are not exposed as flags (e.g. coverage **`includeNonCoveredUserStories`**, TrueCoverage **`baseExecutionScope`**), or to send the full body for TrueCoverage commands.

---

## `mcp`

Start the TestChimp MCP server (stdio transport). Typically invoked as `npx -y @testchimp/cli@latest mcp` from MCP config.

**Remote (CLI ≥ 0.1.85):** `testchimp mcp --http [--port <n>] [--host <h>]` serves stateless Streamable HTTP at `POST /mcp` (default port `PORT` env or 8080, host `0.0.0.0`). Every request needs `Authorization: Bearer <OAuth access token>`; the caller's token is forwarded to TestChimp per tool call (the server's own API key is never used). Also serves `GET /.well-known/oauth-protected-resource` and `GET /healthz`. Env: `TESTCHIMP_MCP_PUBLIC_URL`, `TESTCHIMP_OAUTH_ISSUER`, `TESTCHIMP_BACKEND_URL`, `TESTCHIMP_INGRESS_URL`. The CLI repo's `Dockerfile` packages this for Cloud Run.

---

## `get-org-capabilities`

Requires `@testchimp/cli` ≥ **0.1.29**.

**API:** `POST /api/mcp/get_org_capabilities`

Fetch the organization's enabled **capabilities**, **`planLabel`**, trial window, and ChimpHands credits. Call this **before** relying on TrueCoverage or API contract coverage insights so playbooks can **soft-skip** gated work instead of failing — see [`instrument-truecoverage.md`](./instrument-truecoverage.md), [`upkeep.md`](./upkeep.md), and [`run-qa.md`](./run-qa.md). Bonobi calls it at start to adapt onboarding (indie assumes dev and enables everything) — see [`bot-playbook.md`](./bot-playbook.md) § Tier handling.

| Flag | Required | Notes |
|------|----------|-------|
| `--json-input …` | No | Body is empty; JSON merge rarely needed. |

**Response (camelCase):**

| Field | Type | Notes |
|-------|------|-------|
| `organizationId` | string | |
| `capabilities` | string[] | Enabled capability names: `TRUE_COVERAGE`, `API_CONTRACT_COVERAGE`, `PERFORMANCE_TESTING`, `OBSERVABILITY`, `MEETING_BOTS`, `TRACE_COVERAGE` (enterprise only, never from a trial). Treat unlisted capabilities as **off**. |
| `planLabel` | string | Plan tier: `trial` / `indie` / `teams` / `growth` (treat case-insensitively). Bonobi uses this for role/capability onboarding. Distinct from `orgPlan` (`TEAM_PLAN` \| `INDIE_PLAN` \| `GROWTH_PLAN`) and `orgTier` (`FREE_TIER` \| `PRO_TIER`). |
| `freeTrialActive` | boolean | When `true`, gated capabilities may still be usable under trial even if not listed — do not hard-fail solely on capability absence without also checking this flag. |
| `freeTrialExpiryTimestampMillis` | string | Trial end, epoch millis (protobuf int64 JSON string). Present when a trial window is known. |
| `trialDaysRemaining` | number | Whole days left on the trial window. |
| `organizationName` | string | Org display name. |
| `chimphandsCredits` | object | `{ includedUsd, onDemandMaxUsd, onDemandEnabled, usedUsd, remainingUsd, effectiveMaxUsd }`. Context only; do not invent a spend policy. |

**Example:**

```bash
testchimp get-org-capabilities
# stdout: {"organizationId":"...","capabilities":["TRUE_COVERAGE","API_CONTRACT_COVERAGE"],"planLabel":"indie","freeTrialActive":true,"freeTrialExpiryTimestampMillis":"1790000000000","trialDaysRemaining":12,"chimphandsCredits":{"remainingUsd":40,"includedUsd":50,"usedUsd":10,"onDemandEnabled":false}}
```

**Agent rule:** Soft-gate features from **`capabilities`** plus **`freeTrialActive`**. Do **not** skip TrueCoverage / API contract / perf solely from `planLabel`. When a capability is missing **and** `freeTrialActive` is `false`, soft-skip only the gated insight/analysis (mark **N/A** + reason); never abort the surrounding workflow. **Exception:** `TRACE_COVERAGE` (pathway coverage) is enterprise only and ops grant it, so `freeTrialActive` never enables it: skip it whenever it is not listed. Bonobi reads **`planLabel`** for indie vs role-card onboarding.

## `ask-about-testchimp` / `ask-testchimp-question`

Last-resort MCP/CLI tools for official TestChimp product and value-prop answers. Answer from this skill pack (`SKILL.md` and `references/`) first. Call these only when that pack cannot answer. Do not invent marketing copy. Do not use them as a first lookup.

**Limits:** ≤ **2,000** characters per question; **20** questions per project per hour (HTTP 429 beyond that). Keep each question short and specific.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--question <text>` | **Yes** | `question` | The product / value-prop question (≤ 2,000 characters). |
| `--json-input …` | No | (merge) | May supply **`question`**. |

Call either name (`ask-about-testchimp` or `ask-testchimp-question`); they are the same family. Prefer the name your connected MCP lists; if both exist, `ask-about-testchimp` is enough. When to call: [`agent-quick-answers.md`](./agent-quick-answers.md) § Product Q&A.

```bash
testchimp ask-about-testchimp --question "Why does TestChimp do QA posture instead of replacing the test runner?"
testchimp ask-testchimp-question --question "What is TrueCoverage for a growth-plan team?"
```

**Not capability-gated:** Only the capabilities listed in the response gate anything. **ExploreChimp has no org capability** (there is no `EXPLORECHIMP` value) — never skip or block ExploreChimp because it is absent from `capabilities`. ExploreChimp is limited only by org **credits**; when credits run out, analyze calls return a `…_CREDIT_LIMIT` skip status rather than an HTTP error (see [`run-explorechimp.md`](./run-explorechimp.md#availability-no-org-capability-required)).

---

## Coverage and execution

### `get-requirement-coverage`

**API:** `POST /api/mcp/list_requirement_coverage`

Answers: **which top N scenarios should we cover next?** Agents should expand **`global.policy.md`** Coverage target + Prioritization signals into the flags below and prefer **`rankedScenarios[]`** as the work queue.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--release <s>` | No | `release` | |
| `--environment <s>` | No | `environment` | |
| `--branch-name <s>` | No | `branchName` | Optional Git branch; omit for cross-branch coverage (recommended for `/testchimp test` Analyze). |
| `--platform <web\|ios\|android>` | No | `platform` | Optional filter: latest coverage for that platform only (`web`, `ios`, or `android`). |
| `--record-types <csv>` | No | `recordTypes` | Coverage sources: `smart_test`, `manual`, and/or `perf_test`. Default (omit): `smart_test` only. |
| `--include-manual` | No | `recordTypes` | Convenience: include manual **session** coverage in addition to automated (equivalent to `--record-types smart_test,manual`). Not the default. |
| `--include-perf` | No | `recordTypes` | Convenience: include **PERF_TEST** journey coverage in addition to automated. Opt-in; does not replace SMART_TEST/MANUAL. |
| `--manual-only` | No | `recordTypes` | Convenience: manual-only coverage (equivalent to `--record-types manual`). |
| `--lifecycle-statuses <csv>` | No | `scenarioLifecycleStatuses` | Allowlist. Empty/omit = no status filter (UI Insights). Agent: policy **`ready`** → `ready`; policy **Draft+** / `lifecycle_status: draft` → `draft,ready`. Blank scenario status is treated as `ready`. |
| `--limit <n>` | No | `limit` | After filter+rank, return only top N **gaps** in **`rankedScenarios`**. Server clamps to **200** (also the max when only `consider_*` is set without `--limit`). |
| `--consider-scenario-priority` | No | `considerScenarioPriority` | Rank high → medium → low → unset (from policy `scenario_priority`). |
| `--consider-semantic-coverage` | No | `considerSemanticCoverage` | Pack ranked gaps by scenario-embedding novelty vs scenarios that already have linked SmartTests. Pass when policy `semantic_coverage: true`. |
| `--auto-verification-only` | No | `autoVerificationOnly` | Exclude `verification_strategy=manual`. Server already defaults to **true** when unset. |
| `--include-manual-verification` | No | `autoVerificationOnly: false` | Escape hatch to include manual-verification scenarios (overrides `--auto-verification-only`). |
| `--file-paths <csv>` | No | `scope.filePaths` | Comma-separated paths under **platform tests or plans** root. |
| `--folder-path <path>` | No | `scope.folderPath` | Slash-separated folder under tests or plans root; sent as normalized path segments. Omit both `--folder-path` and `--file-paths` to cover the whole project. |
| `--json-input …` | No | (merge) | e.g. `includeNonCoveredUserStories`, `includeNonCoveredTestScenarios`, or `scope.folderPath` as **array** of segments. |

**`rankedScenarios[]` shape (when `--limit` or any `consider_*` is set):** flat, server-sorted list of **gap** scenarios only (empty coverage, only `NOT_ATTEMPTED`, or partial multi-platform gaps with at least one `NOT_ATTEMPTED`). Fully covered scenarios are omitted. `archived` and `suggested` scenarios are left out unless `--lifecycle-statuses` lists them. Each row has `scenarioOrdinalId`, `scenarioTitle`, `scenarioLifecycleStatus`, `scenarioPriority`, and `coverageRecords`. Sort: full gaps before partial gaps; then priority when requested; tie-break ordinal ascending. Nested `userStories` / `unmappedScenarios` remain for tree views — agents targeting gaps prefer **`rankedScenarios`** (eligibility = present there).

**Example — top-N gaps from global policy (Ready + priority + semantic flags):**

```bash
testchimp get-requirement-coverage \
  --lifecycle-statuses ready \
  --consider-scenario-priority \
  --consider-semantic-coverage \
  --limit 20 \
  --json-input '{
    "includeNonCoveredUserStories": true,
    "includeNonCoveredTestScenarios": true
  }'
```

### `get-execution-history`

**API:** `POST /api/mcp/list_execution_history`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--release <s>` | No | `release` | |
| `--environment <s>` | No | `environment` | When **omitted**, history is **not** env-scoped (all envs). Prefer omitting for flake analysis / `fix-test-execution`. When set, filters to that env. |
| `--branch-name <s>` | No | `branchName` | |
| `--scenario-id <id>` | No | `scenarioId` | When set, returns runs for tests linked to this scenario (Insights execution history). |
| `--test-id <id>` | No | `testId` | SmartTest id (e.g. from `fetch-execution-report`). Returns top 5 recent runs for that test. No folder/scenario scope required. Requires CLI ≥ **0.1.25**. |
| `--platform <web\|ios\|android>` | No | `platform` | Optional platform filter (`web`, `ios`, `android`). Prefer `dimensionFilters` for device/OS/resolution/orientation. |
| `--file-paths <csv>` | No | `scope.filePaths` | Comma-separated under platform tests or plans root. |
| `--folder-path <path>` | No | `scope.folderPath` | Slash-separated; same normalization as coverage. |
| `--json-input …` | No | (merge) | e.g. `dimensionFilters` (`[{ "dimension": "PLATFORM_EXECUTION_JOB_FILTER_DIMENSION", "values": ["WEB"] }]`), `limit`, `offset`. |
| `--aggregate` | No | `aggregate` | `true` rolls up full-suite duration / test-count (`testCount`, `sumSuccessMeanSecs`, `slowTestCount`, …) for bloat checks vs `global.policy.md`. Same filters as the list. |

**`aggregate=true`:** full-suite execution rollup for **bloat checks** against **`global.policy.md`** (`max_full_suite_duration_minutes`, `max_test_count`). Soft notify (not a hard blocker) when planning/authoring new tests (`upkeep`, `create-tests`, `run-qa`). Treat **`0`** as unlimited. Call before planning large suite growth in **`/testchimp upkeep`**. Compare `sumSuccessMeanSecs` / `testCount` to policy yourself (this tool only returns stats). Example: `testchimp get-execution-history --aggregate --folder-path tests`.

**There is no separate “list failing tests” command.** For **`/testchimp upkeep`** / fix-recent-failures discovery: call with `--folder-path tests` (or scoped paths), group `records[]` by `testId`, keep tests whose **latest** `status` is `SMART_TEST_EXECUTION_FAILED`, then deepen with **`fetch-execution-report --job-id <executionJobId>`** and optional **`--test-id`** history. See [`upkeep.md`](./upkeep.md) § Recently failing tests and [`fix-test-execution.md`](./fix-test-execution.md) §0.

**Example — discover recently failing tests (upkeep):**

```bash
testchimp get-execution-history --folder-path tests
# Then for each latest-failed test's executionJobId:
testchimp fetch-execution-report --job-id "<execution-job-id>"
testchimp get-execution-history --test-id "<test-uuid>"
```

### `fetch-execution-report`

**API:** `POST /api/mcp/fetch_execution_report`

Used by [`fix-test-execution.md`](./fix-test-execution.md). Provide **exactly one** of:

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--batch-invocation-id <id>` | `batchInvocationId` | Batch run from the webapp URL. |
| `--job-id <id>` | `jobId` | Single test execution job. |

Returns only **failing** tests: `jobId`, `testId`, `testName`, `testFilePath`, `errors[]`, `traceViewerUrl` (when available). When called with `--batch-invocation-id`, the response also includes **`batchViewUrl`** — the batch execution viewer deeplink (prefer this over hand-building URLs).

```bash
testchimp fetch-execution-report --batch-invocation-id "<id>"
testchimp fetch-execution-report --job-id "<id>"
```

### `upload-attachment`

**API:** `POST /api/mcp/upload_attachment`

Upload a local file (e.g. agent screenshot evidence) to explore-snaps. Returns a stable **`viewUrl`** (`{app.url}/artifact?gcs_path=...`) to paste in chat; users open it in the app (ChimpHands shows an in-app preview modal).

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--file <path>` | `file` (CLI reads disk → `fileBase64` in API body) | Required. |
| `--filename <name>` | `filename` | Optional; defaults to basename of `--file`. |
| `--content-type <type>` | `contentType` | Optional MIME type. |

**Response:** `gcpPath`, `viewUrl`.

```bash
testchimp upload-attachment --file /tmp/evidence.png
```

### Platform execution reporting

**Ingest:** `@testchimp/playwright` reporter attaches **`executionContext`** on each test end (platform from Mobilewright **`projects[].use.platform`** or web project config; device fields from viewport or mobile device annotations). TestChimp stores this on the execution job and denormalized columns for queries.

**Requirement coverage (`get-requirement-coverage`):**

| `platform` | Behavior |
|------------|----------|
| omitted | Rollup per project scaffold: **web** → one coverage row per scenario (WEB); **mobile** → up to **iOS** + **Android** rows; **multi-platform** → **web** + **iOS** + **Android**. Missing platform in time window → `NOT_ATTEMPTED` status for that platform. |
| `web` / `ios` / `android` | Latest job for that platform only (one row per scenario). Invalid platform for project type → empty result (not HTTP 400). |

Coverage records include a **`platform`** field when multiple platforms are returned. Dedup key is **(logical test path + name, platform)**.

**Execution history (`get-execution-history`):**

| Mode | How |
|------|-----|
| Test id | `testId` / `--test-id` = SmartTest UUID (from `fetch-execution-report`). Top 5 recent runs. Prefer omitting `environment`. |
| Folder scope | `scope.folderPath` / `scope.filePaths` (same as coverage). Top 5 recent runs per test. |
| Scenario scope | `scenarioId` = platform scenario UUID (Insights execution history). Omit folder scope or combine per server rules. |
| Platform filter | `--platform web\|ios\|android` **or** `dimensionFilters` with `PLATFORM_EXECUTION_JOB_FILTER_DIMENSION` and values `WEB`, `IOS`, `ANDROID`. |
| Device drill-down | `dimensionFilters` in JSON: `DEVICE_FAMILY`, `OS_VERSION`, `SCREEN_RESOLUTION`, `SCREEN_ORIENTATION` (enum dimension names + string values). OR within a dimension, AND across dimensions. |

**Example — recent history for one failing test (fix-test-execution):**

```bash
testchimp get-execution-history --test-id "<test-uuid>"
```

**Example — iOS-only coverage for a plan folder:**

```bash
testchimp get-requirement-coverage \
  --environment QA \
  --folder-path plans/checkout \
  --platform ios
```

**Example — scenario execution history with platform filter:**

```bash
testchimp get-execution-history \
  --scenario-id "<scenario-uuid>" \
  --environment QA \
  --release default \
  --platform ios \
  --json-input '{"limit":100}'
```

**Example — dimension filters (MCP or `--json-input`):**

```json
{
  "scenarioId": "<scenario-uuid>",
  "environment": "QA",
  "dimensionFilters": [
    { "dimension": "PLATFORM_EXECUTION_JOB_FILTER_DIMENSION", "values": ["IOS"] },
    { "dimension": "DEVICE_FAMILY_EXECUTION_JOB_FILTER_DIMENSION", "values": ["iPhone 15"] }
  ],
  "limit": 100
}
```

### `mark-plan-items-implementation-done`

**API:** `POST /api/mcp/mark_plan_items_implementation_done`

After Validate (run-qa), marks planned items implemented in DB lifecycle fields (does **not** write status into plan markdown):

- **Scenarios** → **`ready`** (idempotent if already ready). Scenarios do **not** use `done`.
- **User stories** → **`done`**.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--scenario-ordinal-ids <csv>` | No* | `scenarioOrdinalIds` | Numeric parts of `TS-<n>`. |
| `--user-story-ordinal-ids <csv>` | No* | `userStoryOrdinalIds` | Numeric parts of `US-<n>`. |
| `--json-input …` | No | (merge) | |

\*At least one of the ordinal id lists should be non-empty.

### `update-plan-items-lifecycle-status`

**API:** `POST /api/mcp/update_plan_items_lifecycle_status`

Sets **`lifecycle_fields.status`** for **one** user story or test scenario (DB only; does not rewrite plan markdown). Used after **`/testchimp implement`** to move items to **`ready`** (unless policy overrides). Requires CLI ≥ **0.1.22**.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--entity-type <type>` | Yes | `entityType` | `story` \| `scenario` (also accepts `user_story` / `USER_STORY` / `SCENARIO`). |
| `--ordinal-id <n>` | Yes | `ordinalId` | Numeric part of `US-<n>` / `TS-<n>`. |
| `--status <status>` | Yes | `status` | `draft` \| `ready` \| `in progress` \| `blocked` \| `done` \| `archived`. |
| `--json-input …` | No | (merge) | |

**Examples:**

```bash
testchimp update-plan-items-lifecycle-status --entity-type story --ordinal-id 181 --status ready
testchimp update-plan-items-lifecycle-status --entity-type scenario --ordinal-id 2205 --status ready
```

Call once per story/scenario when multiple entities were implemented in the same run.

---

## Screen-state atlas (SmartTests, traces, ExploreChimp)

Project **screen / state vocabulary** for **`markScreenState`** checkpoints. Same HTTP APIs as MCP **`list-screen-states`** and **`upsert-screen-states`**. **Agents in shell** should use these commands after **`TESTCHIMP_API_KEY`** is exported (see [Authentication](#authentication-testchimp_api_key)); parse **stdout JSON** for machine use (see [Output contract](#output-contract)).

**When to run:** **before** adding or renaming **`markScreenState`** calls in specs (Validate / Phase 4), per [`write-smarttests.md`](./write-smarttests.md) §7 — fetch atlas first, run the spec **headed** to align names with the live UI, **`upsert-screen-states`** for any new **`(screen, state)`** pairs, then edit the test.

Authoring workflow (headed UI inspection, order of operations): [`write-smarttests.md`](./write-smarttests.md) §7 and **Phase 4** in [`run-qa.md`](./run-qa.md).

### `list-screen-states`

**API:** `POST /api/mcp/list_screen_states`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--environment <s>` | No | `environment` | Forward-compatible env tag. |
| `--json-input …` | No | (merge) | Rarely needed; use for extra body fields. |

**Example (from SmartTests root or any cwd with key in env):**

```bash
export TESTCHIMP_API_KEY=…   # from MCP config walk-up; never echo
testchimp list-screen-states
# stdout: JSON payload describing existing screens and their state strings — reuse exact strings in markScreenState(...)
```

With **`--environment <s>`** when your project uses env-scoped vocabulary (forward-compatible; optional on v1).

### `upsert-release`

**API:** `POST /api/mcp/upsert_release`

Create a catalog release when `version` is new, or update fields and lifecycle status when it already exists. **No `action` enum.** Response is `{ release, created }`. There is **no** `agentTraceability` on this tool. CLI ≥ **2.0.1** uses **`--release <label>`** (alias **`--release-version`**) for the catalog label; MCP field remains `version`.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--release <label>` | **Yes** | `version` | Release catalog label. Alias `--release-version`. Do **not** use `--version` here (that is the global CLI package-version flag). |
| `--git-commit-sha <sha>` | No | `gitCommitSha` | Cut SHA. `--git-sha` is a CLI alias that also sets `gitCommitSha`. |
| `--prior-release-version <version>` | No | `priorReleaseVersion` | Previous catalog version. |
| `--release-type MAJOR\|MINOR\|HOTFIX` | No | `releaseType` | Omit when the user did not name one. |
| `--lifecycle-status <status>` | No | `lifecycleStatus` | Omit when the user did not name one; let the platform default. |
| `--environment <name>` | No | `environment` | **Create only.** |
| `--due-date-millis <ms>` | No | `dueDateMillis` | **Update only.** UTC epoch millis (int64 JSON string). |
| `--branch-id <id>` | No | `branchId` | **Update only.** int64 JSON string. |
| `--focus-areas <json>` | No | `focusAreas` | JSON array of plans `FileScope` entries. Prefer `--json-input`. Non-empty replaces; omit on create = full; omit/empty on update = unchanged. |
| `--json-input …` | No | (merge) | Optional extra body fields (preferred for `focusAreas`). |

There is no `name`, `gitSha`, or `priorVersion` field on this API. CLI ≥ **2.0.3** for `focusAreas`.

**Agent default for “full” / include-all:** prefer an explicit root stories folder (do **not** list individual scenarios):

```bash
testchimp upsert-release --release '2026.10' --git-commit-sha abcdef1 --prior-release-version '2026.09' --release-type MAJOR \
  --json-input '{"focusAreas":[{"folderPath":["plans","stories"],"artifactType":"USER_STORY_ARTIFACT"}]}'
```

Omitting `focusAreas` on create also means full, but agents following **`/testchimp create release`** should send the root `plans/stories` entry so the catalog shows an explicit whole-set scope. Narrow with story-area folders only when the user asks; never expand to per-scenario `ids` / file paths by default — see [`create-release.md`](./create-release.md).

**Example (minimal create without focus areas):**

```bash
testchimp upsert-release --release '2026.10' --git-commit-sha abcdef1 --prior-release-version '2026.09' --release-type MINOR
```

Used by **`/testchimp create release`** — see [`create-release.md`](./create-release.md) and [`bot-playbook.md`](./bot-playbook.md) § Release DevX.

### `create-security-scan`

**API:** `POST /api/mcp/create_security_scan`

**Requires `@testchimp/cli` ≥ `2.0.3`.**

Create a queued security scan on a release. Provide **exactly one** of `dastCheckConfig`, `sastCheckConfig`, `depsCheckConfig`, or `leaksCheckConfig`. Response is `{ scanId, prompt }`. Then run [`run-release-check.md`](./run-release-check.md) / `/testchimp run security scan for <scanId>`. **Ask before creating DAST scans.**

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--release <label>` | **Yes** | `version` | Release catalog label. Alias `--release-version`. |
| `--json-input …` | Usually | (merge) | Supply the check config body here. |

**Example:**

```bash
testchimp create-security-scan --release '2026.10' --json-input '{"sastCheckConfig":{"scope":"RELEASE_SCOPED","rules":"STANDARD"}}'
```

### `upsert-release-note`

**API:** `POST /api/mcp/upsert_release_note`

Upsert markdown release notes for an **existing** catalog release. Writes the knowledge support file at `knowledge/release-notes/<label>.release.md` and sets `releaseNotesSupportFileId` on the release row (content is not duplicated on the row). Prefer MCP when the CLI wrapper is not yet available.

| Field (JSON / MCP) | Required | Notes |
|------|----------|-------|
| `version` | **Yes** | Release catalog label. |
| `content` | **Yes** | Full markdown body. |

**Response:** `{ supportFileId, filePath, created, release }` — `release` includes joined `releaseNotesMarkdown` when present.

**Agent rule:** Also write the same content to the local mapped path `plans/knowledge/release-notes/<label>.release.md` so git and the platform stay aligned. Consult `plans/knowledge/policies/release-notes.policy.md` before drafting — see [`write-release-notes.md`](./write-release-notes.md).

### `get-release-note`

**API:** `POST /api/mcp/get_release_note`

Fetch release notes for a catalog label (linked support file, with canonical-path fallback).

| Field (JSON / MCP) | Required | Notes |
|------|----------|-------|
| `version` | **Yes** | Release catalog label. |

**Response:** `{ found, supportFileId, filePath, content }`.

### `get-release`

**API:** `POST /api/mcp/get_release`

**Requires `@testchimp/cli` ≥ `2.0.1`** for **`--release`** / **`--release-version`** (maps to MCP `version`). Older CLIs used `--version <label>`, which collided with the global CLI `--version`.

When `version` is set, return that catalog entry. **Omit `version` to list** releases (Bonobi uses the list to pick `priorReleaseVersion` and avoid clobbering a name). `get-release` with `version` + `detail=GATE` returns gate-oriented stats (scope, per-environment stats, open-issue stats, scan summaries).

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--release <label>` | No | `version` | Release catalog label. Alias `--release-version`. Omit to list. Required when `detail=GATE`. Do **not** use `--version` here (that is the global CLI package-version flag). |
| `--detail CATALOG\|GATE` | No | `detail` | Agent-facing `CATALOG` / `GATE` (sent as `MCP_RELEASE_VIEW_*`). |
| `--environment <name>` | No | `environment` | List filter. |
| `--page-size <n>` | No | `pageSize` | List page size. |
| `--page-token <token>` | No | `pageToken` | List page token. |
| `--exclude-archived` | No | `excludeArchived` | List: omit archived releases. |
| `--json-input …` | No | (merge) | Optional extra body fields. |

**Response:** `release` (when `version` is set), or `releases[]` + `nextPageToken` when listing. `detail=GATE` adds `label`, `scope`, `summary`, `detailedResults`.

**Example:**

```bash
export TESTCHIMP_API_KEY=…   # from MCP config walk-up; never echo
testchimp get-release
# stdout: JSON list of catalog releases
testchimp get-release --release '1.2.0'
# stdout: JSON McpGetReleaseResponse with full ReleaseDetail
testchimp get-release --detail GATE --release '1.2.0'
# stdout: JSON gate-oriented summary + detailedResults
```

### `manage-test-run`

**API:** `POST /api/mcp/manage_test_run`

Create or reuse a named test run on a release, update its status, and/or link batch executions. **There is no `action` enum.** Omit `id` to create (`release` required): if a non-archived run already exists with the same release + title + environment, that run is returned (`created=false`) instead of inserting another. Pass **`title: default`** for create-release (omitting title uses the release label as the title). There is **no** `agentTraceability` on this tool.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--id <id>` | No | `id` | Existing run id. Omit to create. |
| `--release <label>` | **Yes** to create | `release` | Catalog version the run belongs to. |
| `--title <title>` | No | `title` | Test run title (not `name`). |
| `--environment <name>` | No | `environment` | Env tag; server defaults QA. |
| `--due-date <date>` | No | `dueDate` | YYYY-MM-DD, ISO datetime, or epoch millis (sent as int64 string). |
| `--status ACTIVE\|COMPLETED\|ARCHIVED` | No | `status` | Close a run with `COMPLETED`; archive with `ARCHIVED`. |
| `--batch-invocation-ids <csv>` | No | `batchInvocationIds` | Explicit ids are always linked when provided. |
| `--commit-range FIND\|LINK` | No | `commitRange` | `FIND` lists batches between the prior release cut SHA and this release without attaching. `LINK` attaches the unlinked ones. Sent as `MCP_TEST_RUN_COMMIT_RANGE_*`. |
| `--limit-when-no-prior <n>` | No | `limitWhenNoPrior` | Max batches when no prior release cut exists. |
| `--json-input …` | No | (merge) | Optional extra body fields. |

There is no `action`, `namedTestRunId`, `name`, `assignee`, or `scenarioOrdinalIds` field on this API.

**Response:** `id`, `summary`, `created`, `linkedCount` / `alreadyLinkedCount` / `failedCount`, `linkResults[]`, `gitCommitSha`, `priorReleaseVersion`, `priorGitCommitSha`, `discoveredBatchInvocationIds[]`, `unlinkedBatchInvocationIds[]`.

**Bonobi sequence:** create (omit `id`, `release` required) → `commitRange=FIND` → show discovered batches to the user and ask → `commitRange=LINK` (or explicit `batchInvocationIds`). Close with `--status COMPLETED`. See [`bot-playbook.md`](./bot-playbook.md) § Release DevX.

**Example:**

```bash
testchimp manage-test-run --release '2026.10' --title 'RC1'
testchimp manage-test-run --id 01TESTRUN0000000000000001 --commit-range FIND
testchimp manage-test-run --id 01TESTRUN0000000000000001 --commit-range LINK
testchimp manage-test-run --id 01TESTRUN0000000000000001 --status COMPLETED
```

### `get-security-scan-config`

**API:** `POST /api/mcp/get_security_scan_config`

**Requires `@testchimp/cli` ≥ `0.1.14`.**

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--id <scanId>` | **Yes** | `scanId` | CLI `--id` is an alias; MCP body field is **`scanId`**. |

**Response (camelCase):**
- Top-level: `scanId`, `status` (enum name string), `releaseLabel`, `environment`, **`dastCheckConfig`** when DAST (preferred), deprecated mirrors `allowActiveScan` / `useEphemeralSandbox`
- `detail` (`ScanDetailProto`): exactly one of **`dastCheckConfig`**, **`sastCheckConfig`**, **`depsCheckConfig`**, **`leaksCheckConfig`** (optional legacy `securityScanDetail`)

**`dastCheckConfig` fields:** `environment` (env tag), `allowActiveScan`, `useEphemeralSandbox` (only meaningful when `allowActiveScan` is true; server clears otherwise), `scope` (`RELEASE_SCOPE` \| `SMOKE` \| `FULL`; default `RELEASE_SCOPE`).

**`sastCheckConfig` fields:** `scope` (`RELEASE_SCOPED` \| `FULL_REPOSITORY`), `rules` (`ESSENTIAL` \| `STANDARD` \| `COMPREHENSIVE`), `severities` (`BugSeverity` list), `baselineGitCommitSha` (required for release-scoped).

**`depsCheckConfig` fields:** `scope` (`RELEASE_DEPENDENCIES` \| `FULL_DEPENDENCY_TREE`), `securityProfile` (`ESSENTIAL` \| `STANDARD` \| `COMPREHENSIVE`), `ignoreVulnerabilitiesWithoutFixes` (default true), `baselineGitCommitSha` (required for release dependencies).

**`leaksCheckConfig` fields:** `scope` (`RELEASE_CHANGES` \| `ALL_REPOSITORY_SECRETS`), `baselineGitCommitSha` (required for release changes).

Agents must **honour** the matching playbook under [`security/`](./security/). Scanners run locally — there are no `run-*-scan` tools; use `report-scan-findings` only.

See [`run-release-check.md`](./run-release-check.md).

### `update-scan-progress`

**API:** `POST /api/mcp/update_scan_progress`

**Requires `@testchimp/cli` ≥ `0.1.14`.** Status: `QUEUED` \| `IN_PROGRESS` \| `COMPLETED` \| `EXCEPTION`.
Each scan is a **single** checker type; the category playbook sets `COMPLETED` after a successful `report-scan-findings` (or `EXCEPTION` on hard failure).

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--id <scanId>` | **Yes** | `scanId` | CLI `--id` is an alias; MCP body field is **`scanId`**. |
| `--status <status>` | **Yes** | `status` | `QUEUED` \| `IN_PROGRESS` \| `COMPLETED` \| `EXCEPTION`. |

### `report-scan-findings`

**API:** `POST /api/mcp/report_scan_findings`

**Requires `@testchimp/cli` ≥ `0.1.14`** (SAST / SECRETS / DEPS ≥ **0.1.15**). One tool for every scanner. Set **`scanner`** to `DAST` (ZAP Traditional JSON), `SAST` (Semgrep CLI JSON), `SECRETS` (Gitleaks JSON; server redacts secret payloads), or `DEPS` (Trivy JSON). Agent-facing short names; the client sends `MCP_SCAN_FINDER_*`. Reads the report from disk (not argv) or accepts `reportJson`. Does **not** set scan status unless `markCompleted=true` — the matching playbook otherwise calls `update-scan-progress COMPLETED` after success.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--scan-id <scanId>` | **Yes** | `scanId` | MCP body field is **`scanId`**. `--id` is a CLI alias. |
| `--scanner <DAST\|SAST\|DEPS\|SECRETS>` | **Yes** | `scanner` | Client sends `MCP_SCAN_FINDER_*`. |
| `--report-file <path>` | Yes\* | (file → `reportJson`) | \*or pass `reportJson` in `--json-input`. |
| `--mark-completed` | No | `markCompleted` | Sets the scan `COMPLETED` after a successful ingest. |

See [`run-release-check.md`](./run-release-check.md).

### `upsert-screen-states`

**API:** `POST /api/mcp/upsert_screen_states`

Merge **`screenStates`** into the relational atlas (idempotent). Body uses **camelCase** per tool schema.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|-------|
| `--json-input <json>` | **Yes** (typical) | `screenStates` | Array of `{ "screen": "…", "states": ["…", …] }`. |

**Example (inline JSON):**

```bash
testchimp upsert-screen-states --json-input '{"screenStates":[{"screen":"TestPlanning","states":["explorer_ready","insights_tab_open"]}]}'
```

**Example (body from file — avoids shell quoting issues):**

```bash
testchimp upsert-screen-states --json-input @./screen-states.json
```

`screen-states.json` should be a JSON object containing **`screenStates`**: `[{ "screen": "…", "states": ["…"] }, …]` (camelCase). The command is **idempotent**: safe to re-run when extending **`states`** for an existing **`screen`**.

---

## Plans (user stories and scenarios)

### `get-user-stories`

**API:** `POST /api/mcp/get_user_stories`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--user-story-ordinal-ids <csv>` | **Yes**\* | `userStoryOrdinalIds` | Numeric parts of **`US-<n>`** (e.g. `118` for `US-118`). |
| `--json-input …` | No | (merge) | May supply **`userStoryOrdinalIds`** array instead of flag. |

\*At least one ordinal id is required (via flag or JSON).

**Response:** `userStories[]` with `ordinalId`, `title`, `platformFilePath`, `content` (full markdown). Missing ids appear in `errors[]`.

**Example:**

```bash
testchimp get-user-stories --user-story-ordinal-ids 118,120
```

### `get-test-scenarios`

**API:** `POST /api/mcp/get_test_scenarios`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--scenario-ordinal-ids <csv>` | No\* | `scenarioOrdinalIds` | Numeric parts of **`TS-<n>`** (e.g. `107` for `TS-107`). |
| `--external-ids <csv>` | No\* | `externalIds` | Full TMS ids including prefixes (e.g. `C12345`, `PROJ-101`). Server matches exact `external_id` first, then strips prefixes and matches the **numerical** part. |
| `--json-input …` | No | (merge) | May supply **`scenarioOrdinalIds`** and/or **`externalIds`** arrays. |

\*Provide **at least one** of `--scenario-ordinal-ids` or `--external-ids` (via flag or JSON). Requires `@testchimp/cli` ≥ **0.1.26** for `--external-ids`.

**Response:** `testScenarios[]` with `ordinalId`, `title`, `platformFilePath`, `content` (full markdown), `userStoryOrdinalIds[]`, and when present `externalSource` / `externalSystemId`. Missing ids appear in `errors[]`. Multiple scenarios may match one external id (agent should disambiguate).

**Examples:**

```bash
testchimp get-test-scenarios --scenario-ordinal-ids 107
testchimp get-test-scenarios --external-ids C12345,PROJ-101
```

Use **`get-test-scenarios`** first when a prompt references **`TS-<n>`**; call **`get-user-stories`** for each linked story ordinal returned. During **`/testchimp import`**, use `--external-ids` to resolve TMS tags to TestChimp scenarios.

### `list-test-scenarios-for-scope`

Requires `@testchimp/cli` ≥ **0.1.79**.

**API:** `POST /api/mcp/list_test_scenarios_for_scope`

Light listing of in-scope scenarios (`ordinalId` + `title` only). Provide **exactly one** locator. Do **not** use **`get-test-scenarios`** to discover a set — that tool is a detail fetch by known ordinal / TMS id.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--named-test-run-id <id>` | No\* | `namedTestRunId` | Unique named test-run id. For execution, forward the same value as `TESTCHIMP_TEST_RUN_ID`; do not use the generated batch invocation id. |
| `--release <label>` | No\* | `release` | Release catalog version / label. Empty focus areas = all plans (`plans/stories` + `plans/scenarios`). |
| `--plans-path <path>` | No\* | `plansPath` | Platform plans folder or `.md` file, e.g. `plans/scenarios/checkout` or `plans/scenarios/checkout/login.md`. |
| `--json-input …` | No | (merge) | May supply **`namedTestRunId`**, **`release`**, or **`plansPath`**. |

\*Provide **exactly one** of `--named-test-run-id`, `--release`, or `--plans-path` (via flag or JSON).

**Response:** `scenarios[]` with `ordinalId`, `title`. Empty scope → empty list (not an error). Archived named test runs and missing locators return 400.

**Examples:**

```bash
testchimp list-test-scenarios-for-scope --named-test-run-id 01TESTRUN0000000000000001
testchimp list-test-scenarios-for-scope --release '1.2.0'
testchimp list-test-scenarios-for-scope --plans-path plans/scenarios/checkout
testchimp list-test-scenarios-for-scope --plans-path plans/scenarios/checkout/login.md
```

Use from **`/testchimp execute tests`** for plans / release / named test run scopes, then grep SmartTest annotations for `#TS-<n>`. Release scope sets `TESTCHIMP_RELEASE`; named test-run scope sets `TESTCHIMP_TEST_RUN_ID` without looking up the release (the backend resolves it from the unique run id). See [`execute-tests.md`](./execute-tests.md).

### `get-spec-lifecycle-details`

Requires `@testchimp/cli` ≥ **0.1.30**.

**API:** `POST /api/mcp/get_spec_lifecycle_details`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--scenario-ids <csv>` | No\* | `scenarioIds` | Bare ordinals (canonical) or `TS-107` / `#TS-107`. |
| `--story-ids <csv>` | No\* | `storyIds` | Bare ordinals (canonical) or `US-12` / `#US-12`. |
| `--json-input …` | No | (merge) | May supply **`scenarioIds`** and/or **`storyIds`** string arrays. |

\*Provide **at least one** of `--scenario-ids` or `--story-ids`.

**Response:** `scenarios[]` / `stories[]` each with `ordinalId` and `lifecycleFields` (map). Invalid or missing ids appear in `errors[]`.

**Example:**

```bash
testchimp get-spec-lifecycle-details --scenario-ids 107,108
testchimp get-spec-lifecycle-details --scenario-ids TS-107 --story-ids 12,US-15
```

Use after identifying scenarios for **`/testchimp create tests`**: skip any scenario where `lifecycleFields.verification_strategy` is **`manual`** (missing → treat as **`auto`**).

### `get-requirement-quality-report`

Requires `@testchimp/cli` ≥ **0.1.19**.

**API:** `POST /api/mcp/get_requirement_quality_report`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--subject-type <STORY\|SCENARIO>` | **Yes**\* | `subjectType` | `STORY` for US-&lt;n&gt;, `SCENARIO` for TS-&lt;n&gt;. |
| `--subject-entity-id <id>` | No† | `subjectEntityId` | Platform entity id (story DB id string or scenario UUID). |
| `--ordinal-id <n>` | No† | `ordinalId` | Numeric part of US-&lt;n&gt; / TS-&lt;n&gt;; server resolves entity when id omitted. |
| `--json-input …` | No | (merge) | May supply full body. |

\*Subject type required. †Provide **`subjectEntityId`** or **`ordinalId`** (at least one).

**Response:** `report` (`metrics`, `findings` with `userState`, `subject`, `source`, timestamps) when stored. When never analyzed, still returns a minimal `report.subject` with resolved `subjectEntityId` so a first-run report can be uploaded. Use findings with **`userState`** **`IGNORED`** / **`APPLIED`** for re-run dedupe — do not re-report equivalents.

**Example:**

```bash
testchimp get-requirement-quality-report --subject-type STORY --ordinal-id 42
```

### `report-requirement-quality-findings`

Requires `@testchimp/cli` ≥ **0.1.19**.

**API:** `POST /api/mcp/report_requirement_quality_findings`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--report-file <path>` | No‡ | (loads `report`) | Full **RequirementQualityReport** JSON (camelCase). |
| `--subject-type <STORY\|SCENARIO>` | No | (merge into `report.subject`) | |
| `--subject-entity-id <id>` | No | (merge into `report.subject`) | Required in report unless resolvable via ordinal + get-report. |
| `--ordinal-id <n>` | No | (merge into `report.subject`) | |
| `--json-input …` | No | (merge) | May supply `{"report":{...}}` instead of `--report-file`. |

‡Report body required via **`--report-file`**, **`--json-input`**, or nested **`report`** in JSON.

**Response:** `report` with server-assigned ids, merged findings (IGNORED/APPLIED carry-forward), fingerprints.

**Example:**

```bash
testchimp report-requirement-quality-findings \
  --report-file ./defospam-report.json \
  --subject-type STORY \
  --ordinal-id 42
```

See [`run-requirement-quality-checks.md`](./run-requirement-quality-checks.md) for the **`/testchimp analyze requirement`** agent playbook.

### `get-manual-session-details`

**API:** `POST /api/mcp/get_manual_session_details`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--manual-session-id <id>` | **Yes**\* | `manualSessionId` | Manual session id (same as `job_id` in manual session viewer URL). |
| `--json-input …` | No | (merge) | May supply **`manualSessionId`** instead of flag. |

\*Session id is required (via flag or JSON).

**Response:** `projectId`, `manualSessionId`, `title`, `status`, `environment`, `release`, `branchName`, `steps[]` (`stepId`, `description`, `code`, `screenshotUrl`, `notes[]`), `linkedScenarios[]` (`scenarioOrdinalId`, `scenarioTitle`), `linkedScenarioOrdinalIds[]` (deduplicated). `screenshotUrl` is a short-lived signed URL for GCS paths; omitted for inline `data:` URLs (use `code` / `notes` instead).

**Example:**

```bash
testchimp get-manual-session-details --manual-session-id 01JABCDEF123456789
```

Use when the user pastes a **Copy test generate prompt** / **Copy prompt** (or legacy **Copy script generate prompt**) from the manual session viewer. Then load linked scenarios from the mapped **`plans/scenarios/`** tree or call **`get-test-scenarios --scenario-ordinal-ids`** once with all values from **`linkedScenarioOrdinalIds`**. See [`author-test-from-manual-session.md`](./author-test-from-manual-session.md).

### `get-meeting-transcript`

Requires `@testchimp/cli` ≥ **0.1.81**.

**API:** `POST /api/mcp/get_meeting_transcript`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--meeting-id <id>` | **Yes**\* | `meetingId` | Calendar event id, or URL hash for ad-hoc meetings (same id as the Studio folder name under `~/.testchimp/data/meetings/`). |
| `--summary-only` | No | `summaryOnly` | CLI ≥ **0.1.82**. Return only the post-meeting summary (`transcriptMd` empty). Use first; fetch the full transcript only when the summary is insufficient or not ready. |
| `--json-input …` | No | (merge) | May supply **`meetingId`** / **`summaryOnly`** instead of flags. |

\*Meeting id is required (via flag or JSON).

**Response:** `meetingId`, `title`, `startMillis`, `summaryMd`, `summaryStatus`, `transcriptMd`.

**Example:**

```bash
testchimp get-meeting-transcript --meeting-id "<meeting-id>" --summary-only
testchimp get-meeting-transcript --meeting-id "<meeting-id>"
```

Full playbook: [`meeting-transcripts.md`](./meeting-transcripts.md).

### `list-meetings`

One tool. Pass **`meetingSetId`** for a saved set; **`includeFilterOptions=true`** for filter values; otherwise search team-wide meetings.

#### Saved set (`meetingSetId`)

Requires `@testchimp/cli` ≥ **0.1.82**.

**API:** `POST /api/mcp/list_meetings`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--meeting-set-id <id>` | **Yes**\* | `meetingSetId` | ULID from `/testchimp using meeting-set context <id>` (Meetings page → **Start Chat**). |
| `--json-input …` | No | (merge) | May supply **`meetingSetId`** instead of flag. |

\*Meeting-set id is required (via flag or JSON).

**Response:** `meetingSet` with `filters` (labels, date range, participants, participant domains, search text), `meetings[]` (`meetingId`, `title`, `startMillis`, newest first), `truncated`, `createdAtMillis`, `expiresAtMillis`. Sets expire after 7 days (HTTP 410; ask the user to create a new one).

**Example:**

```bash
testchimp list-meetings --meeting-set-id "01J9Z3X5V4ABCDEF0123456789"
```

Then fetch each relevant meeting with `get-meeting-transcript --summary-only`, and the full transcript only when needed. Full playbook: [`meeting-transcripts.md`](./meeting-transcripts.md).

#### Search

Requires `@testchimp/cli` ≥ **0.1.83**.

**API:** `POST /api/mcp/list_meetings`

Lists and searches **team-wide** Meeting Bots meetings (visibility: all team members), newest first. It uses the same filters as the Meetings page. Filters combine with AND; values within one filter combine with OR.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--from <date>` | No | `startDateMillis` | Inclusive. `YYYY-MM-DD` (local start of day), ISO datetime, or epoch millis. JSON may pass `from` or raw `startDateMillis`. |
| `--to <date>` | No | `endDateMillis` | Inclusive. `YYYY-MM-DD` (local end of day), ISO datetime, or epoch millis. JSON may pass `to` or raw `endDateMillis`. |
| `--label <label>` | No | `labels[]` | Repeatable or comma-separated; case-insensitive. |
| `--participant <emailOrUserId>` | No | `participantKeys[]` | Repeatable or comma-separated. Participant `key` from `list-meetings` (`includeFilterOptions=true`), or an email. |
| `--domain <domain>` | No | `participantDomains[]` | Repeatable or comma-separated (e.g. `acme.com`). |
| `--search <text>` | No | `searchText` | Full-text over title + transcript (web-search syntax). |
| `--page-size <n>` | No | `pageSize` | Default 50, max 200 (max 25 with `--search`). |
| `--page-token <token>` | No | `pageToken` | `nextPageToken` from the previous page. |
| `--json-input …` | No | (merge) | May supply any field above. |

**Response:** `meetings[]` with `meetingId`, `title`, `startMillis`, `labels`, `participants[]`, `summaryStatus`, `searchSnippet` (search results only; matches wrapped in `⟦ ⟧`), plus `nextPageToken` when more results exist.

**Example:**

```bash
testchimp list-meetings --from 2026-09-01 --to 2026-09-30 --domain acme.com
testchimp list-meetings --label Sales --search "pricing" --page-size 25
```

Then call `get-meeting-transcript --summary-only` per relevant hit. Full playbook: [`meeting-transcripts.md`](./meeting-transcripts.md) § Search meetings.

#### Filter options (`includeFilterOptions=true`)

Requires `@testchimp/cli` ≥ **0.1.83**.

**API:** `POST /api/mcp/list_meetings`

No flags. Returns the filter values seen on team-wide meetings: `labels[]`, `participants[]` (`key`, `userId`, `email`, `displayName`; pass `key` to `list-meetings --participant`), and `domains[]`.

```bash
testchimp list-meetings --include-filter-options
```

### `list-issues`

Requires `@testchimp/cli` ≥ **2.0.0**.

**API:** `POST /api/mcp/list_issues`

Search and filter issues in the current project. Use when the user describes an issue by title, status, assignee, or label; when `/testchimp fix issue` has no ordinal; or before **`upsert-issue`** (create) so you do not file a duplicate. Once you have an `issueId` / ordinal, call **`get-issue-details`**.

Authoritative MCP body fields (Aware OpenAPI 2.0.0): `searchText`, `statuses[]`, `severities[]`, `assignee`, `assignees[]`, `labels[]`, `release`, `ordinalIds[]`, `limit`, `offset`. There is no `issueType`, `category`, or `environment` filter. The client folds singular CLI aliases into the plural arrays before the request (`--status` → `statuses`, `--severity` → `severities`, `--issue-id` → `ordinalIds`).

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--search <text>` | No | `searchText` | Full-text search. |
| `--statuses <csv>` | No | `statuses` | `ACTIVE` \| `IGNORED` \| `FIXED` \| `DUPLICATE` \| `IN_PROGRESS_BUG` \| `ARCHIVED_BUG` \| `BLOCKED`. `--status` is a single-value alias. |
| `--severities <csv>` | No | `severities` | `LOW_SEVERITY` \| `MEDIUM_SEVERITY` \| `HIGH_SEVERITY` \| `CRITICAL_SEVERITY`. `--severity` is a single-value alias. |
| `--assignees <csv>` | No | `assignees` | Comma-separated user ids. `--assignee` also sends singular `assignee`. |
| `--labels <csv>` | No | `labels` | Comma-separated → string array. |
| `--release <label>` | No | `release` | Release label. |
| `--ordinal-ids <csv>` | No | `ordinalIds` | Issue ordinals. `--issue-id` is a single-value alias folded into this array. |
| `--limit <n>` | No | `limit` | Max 200. |
| `--offset <n>` | No | `offset` | Pagination offset. |
| `--json-input …` | No | (merge) | Full body. |

```bash
testchimp list-issues --statuses ACTIVE --labels "TestChimp Implement"
testchimp list-issues --search "checkout" --severities HIGH_SEVERITY --limit 20
testchimp list-issues --json-input '{"statuses":["ACTIVE","IN_PROGRESS_BUG"],"assignees":["<userId>"]}'
```

### `get-issue-details`

Requires `@testchimp/cli` ≥ **0.1.16**.

**API:** `POST /api/mcp/get_issue_details`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--issue-id <id>` | **Yes**\* | `issueId` | Accepts `#B-123`, `B-123`, `#B123`, `B123`, or plain `123`. |
| `--json-input …` | No | (merge) | May supply **`issueId`**. |

\*Issue id is required (via flag or JSON).

**Response:** `issue` with `ordinalId`, `title`, `description`, `status`, `severity`, `issueType`, `bugHash`, `assignee`, `reportedReleaseId`, `linkedEntities[]` (`entityType`, `entityId`, `displayTitle`), `screenshotGcsPath` / `screenshotUrl`, `stepArtifactGcsPath` / `stepArtifactUrl`, `artifactReference`, `attachments[]` (`filename`, `url`, `gcsPath`). GCS paths are signed into short-lived public URLs when possible.

**Example:**

```bash
testchimp get-issue-details --issue-id "#B-123"
testchimp get-issue-details --issue-id 123
```

### `upsert-issue`

Requires `@testchimp/cli` ≥ **2.0.0**.

**API:** `POST /api/mcp/upsert_issue`

One tool for create and update. **Omit `issueId` to create** (`title` required). **Pass `issueId` plus patch fields to update** (status, title, description, `addLabels` / `removeLabels`, …). Call **`list-issues`** first when creating so you reuse an existing open match.

**When to create:** File a **new** TestChimp issue in the current project (MCP preferred; CLI fallback). Use when the user asks to create/file a bug, suggestion, observation, or task — or when an agent finds a product defect that is **not** already auto-filed (e.g. ExploreChimp pipeline bugs). **`/testchimp implement`** creates one **`TASK_ISSUE`** per planned task with **`severity`**, **`category`**, label **`TestChimp Implement`**, and **`linkTargets`** to the parent **story** and in-scope **scenario(s)** (see [`implement-requirement.md`](./implement-requirement.md)).

**When to update:** `/testchimp fix issue` sets `IN_PROGRESS_BUG` after applying a code fix and `FIXED` only after user confirmation or after commits are pushed. Same activity logging path as the UI.

**Update flags:**

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--issue-id <id>` | **Yes** when updating | `issueId` | Same flexible formats as `get-issue-details`. |
| `--status <status>` | No | `status` | `ACTIVE` \| `IGNORED` \| `FIXED` \| `DUPLICATE` \| `IN_PROGRESS_BUG` \| `ARCHIVED_BUG` \| `BLOCKED`. |
| `--ignore-reason <reason>` | No | `ignoreReason` | When `status=IGNORED`: `INTENDED_BEHAVIOUR` \| `INACCURATE_ASSESSMENT` \| `NOT_IMPORTANT`. |
| `--json-input …` | No | (merge) | May supply fields instead of flags. |

```bash
testchimp upsert-issue --issue-id B-123 --status IN_PROGRESS_BUG
testchimp upsert-issue --issue-id 123 --status FIXED
```

**Agent rules:**
- **`title` is required** (flag or JSON). Prefer a concrete, actionable title.
- Defaults when omitted: **`status=ACTIVE`**; **`environment`** defaults server-side to QA when unset.
- Prefer **`linkTargets`** (via `--json-input`) to attach stories, scenarios, tests, executions, or batch invocations so the issue is traceable. For implement tasks, include **`STORY`** and/or **`SCENARIO`** with **numeric plan ordinals** as **`toEntityId`** whenever those ids are known (server resolves ordinals to internal entity ids).
- Use simple flags for common creates; use **`--json-input`** for the full curated contract (`linkTargets`, `attachments`, `artifactReference`, enums below).
- **`labels`** are free-form (server lowercases/canonicalizes) and replace the set on create. On update, prefer **`addLabels`** / **`removeLabels`** so you do not wipe existing labels. **`source`** is optional and stored as label `source:<name>` — use for generic agent ingest ids, **not** for implement tasks.
- **Implement tasks (`/testchimp implement`):** set **`issueType: TASK_ISSUE`**, **`labels: ["TestChimp Implement"]`** (do **not** use `source: testchimp-implement`), **`severity`** from agent priority, **`category`** from agent judgment, and **`linkTargets`** for story + scenario(s) using ordinals.
- Project is resolved from the API key — do not invent project ids.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--title <title>` | **Yes**\* | `title` | Non-empty after trim. |
| `--description <text>` | No | `description` | Markdown supported. |
| `--issue-type <type>` | No | `issueType` | `BUG_ISSUE` \| `SUGGESTION_ISSUE` \| `OBSERVATION_ISSUE` \| `TASK_ISSUE`. |
| `--category <category>` | No | `category` | `FUNCTIONAL` \| `SECURITY` \| `ACCESSIBILITY` \| `PERFORMANCE` \| `VISUAL` \| `NETWORK` \| `USABILITY` \| `COMPATIBILITY` \| `DATA_INTEGRITY` \| `INTERACTION` \| `LOCALIZATION` \| `RESPONSIVENESS` \| `LAYOUT` \| `VISUAL_REGRESSION` \| `MEMORY` \| `PERFORMANCE_REGRESSION` \| `MEMORY_REGRESSION` \| `FORM_VALIDATION_BUG` \| `OTHER`. |
| `--severity <severity>` | No | `severity` | `LOW_SEVERITY` \| `MEDIUM_SEVERITY` \| `HIGH_SEVERITY` \| `CRITICAL_SEVERITY`. |
| `--status <status>` | No | `status` | Same enum as `upsert-issue`. Default **`ACTIVE`**. |
| `--reported-release-id <id>` | No | `reportedReleaseId` | Release label/id. |
| `--due-date-millis <ms>` | No | `dueDateMillis` | UTC epoch millis. |
| `--assignee <userId>` | No | `assignee` | Platform user id. |
| `--labels <csv>` | No | `labels` | Comma-separated → string array. Replaces the label set on create. |
| `--add-labels <csv>` | No | `addLabels` | Labels to add on update (does not replace the existing set). |
| `--remove-labels <csv>` | No | `removeLabels` | Labels to remove on update. |
| `--source <name>` | No | `source` | Becomes label `source:<name>`. |
| `--environment <name>` | No | `environment` | Env tag (defaults to QA when omitted). |
| `--json-input …` | No | (merge) | Full body including **`linkTargets`**: `[{ "toEntityType": "SCENARIO"\|"STORY"\|"TEST"\|"ISSUE"\|"EXTERNAL"\|"TEST_EXECUTION"\|"BATCH_INVOCATION", "toEntityId": "…" }]`. For **`STORY`** / **`SCENARIO`**, pass the **numeric plan ordinal** (server resolves to internal id). Also `attachments`, `artifactReference`. |

\*Required via `--title` or `--json-input`.

**Response:** `status`, `ordinalId`, `issueId` (e.g. `B-42`), `issue` (`McpIssueDetails` — same shape as `get-issue-details`), `created`, plus `workflowExecutionId` / `actionId` when traceability was recorded.

**Examples:**

```bash
# Minimal
testchimp upsert-issue --title "Checkout button disabled on empty cart"

# Typed bug with severity + category
testchimp upsert-issue \
  --title "XSS in profile bio" \
  --description "Bio renders unsanitized HTML." \
  --issue-type BUG_ISSUE \
  --category SECURITY \
  --severity HIGH_SEVERITY \
  --source agent-qa

# Full contract (links + optional fields) via JSON
testchimp upsert-issue --json-input '{
  "title": "Flaky login redirect",
  "description": "Observed after seed user login.",
  "issueType": "BUG_ISSUE",
  "category": "FUNCTIONAL",
  "severity": "MEDIUM_SEVERITY",
  "linkTargets": [
    { "toEntityType": "SCENARIO", "toEntityId": "101" },
    { "toEntityType": "BATCH_INVOCATION", "toEntityId": "01JABCDEF" }
  ],
  "labels": ["login"],
  "source": "testchimp-agent",
  "environment": "QA"
}'

# Implement workflow: task linked to story + scenario, with severity/category/label
testchimp upsert-issue --json-input '{
  "title": "Add policy upsert API",
  "issueType": "TASK_ISSUE",
  "status": "ACTIVE",
  "severity": "HIGH_SEVERITY",
  "category": "FUNCTIONAL",
  "labels": ["TestChimp Implement"],
  "linkTargets": [
    { "toEntityType": "STORY", "toEntityId": "42" },
    { "toEntityType": "SCENARIO", "toEntityId": "107" }
  ]
}'
# After that task's code work completes:
testchimp upsert-issue --issue-id B-42 --status FIXED
```

MCP: `upsert-issue` with the same JSON fields (no CLI flag mapping).

### `create-user-story`

**API:** `POST /api/mcp/create_user_story`

**Agent rule:** Call **before** writing any new `plans/stories/**/*.md`. Response includes **`content`** (stub with the platform-assigned **`id:`** already set) — **Write that content** to disk, edit the body if needed, then **`update-user-story`**. Never invent or placeholder an id. Updates reject missing `id` with a clear error.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--platform-file-path <path>` | **Yes** | `platformFilePath` | Under **`plans/stories/`**, must end with **`.md`**. |
| `--title <title>` | **Yes** | `title` | |
| `--json-input …` | No | (merge) | |

### `create-test-scenario`

**API:** `POST /api/mcp/create_test_scenario`

**Agent rule:** Call **before** writing any new `plans/scenarios/**/*.md`. Response includes **`content`** (stub with the platform-assigned **`id:`** and **`story:`** already set) — **Write that content** to disk, edit the body if needed, then **`update-test-scenario`**. Never invent or placeholder an id (linking `story:` alone is not enough). Updates reject missing `id`/`story` with a clear error.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--platform-file-path <path>` | **Yes** | `platformFilePath` | Under **`plans/scenarios/`**, must end with **`.md`**. |
| `--title <title>` | **Yes** | `title` | |
| `--user-story-ordinal-id <n>` | **Yes** | `userStoryOrdinalId` | Positive integer; numeric part of parent **`US-<n>`**. |
| `--json-input …` | No | (merge) | |

### `update-user-story`

**API:** `POST /api/mcp/update_user_story`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--content <markdown>` | One of content / file / JSON | `content` | Full markdown including YAML frontmatter. |
| `--content-file <path>` | One of content / file / JSON | `content` | Read file as UTF-8. |
| `--json-input …` | No | (merge) | May supply **`content`** instead of flags. |

At least one of **`--content`**, **`--content-file`**, or **`content` inside `--json-input`** is required.

### `update-test-scenario`

**API:** `POST /api/mcp/update_test_scenario`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--content <markdown>` | One of content / file / JSON | `content` | Full markdown including frontmatter. |
| `--content-file <path>` | One of content / file / JSON | `content` | |
| `--json-input …` | No | (merge) | May supply **`content`**. |

Same requirement as **`update-user-story`**: provide content via flag(s) or JSON.

---

## Branch URL and EaaS (BunnyShell)

### `get-eaas-config`

**API:** `POST /api/mcp/get_eaas_config`

**Kept unchanged in 2.0.0.** Connectivity / first-run / auth-gate check. Empty body. Empty `{}` is OK (no EaaS setup). **401** means the connection is wrong. Do **not** use `ephemeral-environment action=CONFIG` for this.

| Flag | Required | Notes |
|------|----------|--------|
| `--json-input …` | No | Body is normally empty; JSON merge rarely needed. |

```bash
testchimp get-eaas-config
```

### `ephemeral-environment`

**API:** `POST /api/mcp/ephemeral_environment`

One tool for provision / status. **`--action`** is required (`PROVISION` | `STATUS`). CLI ≥ **2.0.0**. Connectivity checks stay on **`get-eaas-config`**.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--action PROVISION\|STATUS` | **Yes** | `action` | Not the connectivity check. |
| `--branch-name <s>` | No | `branchName` | PROVISION. |
| `--wait` / `--no-wait` | No | `wait` | PROVISION only. Defaults **true** (poll until ready). `--no-wait` returns immediately. |
| `--bns-environment-id <id>` | STATUS | `bnsEnvironmentId` | Required when `action=STATUS`. |
| `--poll-interval-seconds <n>` | No | `pollIntervalSeconds` | PROVISION wait. |
| `--max-wait-minutes <n>` | No | `maxWaitMinutes` | PROVISION wait. |
| `--json-input …` | No | (merge) | |

```bash
testchimp ephemeral-environment --action PROVISION
testchimp ephemeral-environment --action PROVISION --no-wait --branch-name feat/login
testchimp ephemeral-environment --action STATUS --bns-environment-id "<id>"
```

### `get-branch-specific-endpoint-config`

**API:** `POST /api/mcp/get_branch_specific_endpoint_config`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--branch-name <s>` | No | `branchName` | |
| `--json-input …` | No | (merge) | |

### `destroy-ephemeral-environment`

**API:** `POST /api/mcp/destroy_ephemeral_environment`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--bns-environment-id <id>` | **Yes** | `bnsEnvironmentId` | |
| `--json-input …` | No | (merge) | |

### `list-bunnyshell-environment-events`

**API:** `POST /api/mcp/list_bunnyshell_environment_events`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--bns-environment-id <id>` | **Yes** | `bnsEnvironmentId` | |
| `--event-type <s>` | No | `eventType` | |
| `--event-status <s>` | No | `eventStatus` | |
| `--page <n>` | No | `page` | Positive integer. |
| `--json-input …` | No | (merge) | |

### `list-bunnyshell-workflow-jobs`

**API:** `POST /api/mcp/list_bunnyshell_workflow_jobs`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--bns-environment-id <id>` | **Yes** | `bnsEnvironmentId` | |
| `--page <n>` | No | `page` | Positive integer. |
| `--json-input …` | No | (merge) | |

### `get-bunnyshell-workflow-job-logs`

**API:** `POST /api/mcp/get_bunnyshell_workflow_job_logs`

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--bns-environment-id <id>` | **Yes** | `bnsEnvironmentId` | |
| `--workflow-job-id <id>` | **Yes** | `workflowJobId` | |
| `--json-input …` | No | (merge) | |

---

## TrueCoverage

MCP/CLI TrueCoverage endpoints deserialize the POST body with **Protobuf `JsonFormat`** (same as `/rum/analytics/*` in featureservice). Use **camelCase** JSON keys everywhere (proto sources use `snake_case`; **do not** send `snake_case` in JSON).

- **Proto sources:** `rum_service.proto` (`ListEventsRequest`, `GetEventDetailsRequest`, …), `common.proto` (`TimeWindow`, `TypedValue`).
- **Listed tools (CLI ≥ 2.11.0):** **`query-truecoverage`** (all analytics views) and **`list-truecoverage-dimensions`** (environment and metadata-key discovery). Legacy per-view MCP tools and CLI subcommands ([§ MCP 2.11.0 TrueCoverage consolidation](#mcp-2110-truecoverage-consolidation)) remain callable.
- **Invocation:** seed common fields with flags (`--view`, `--kind`, `--environment`, `--relative-window`, `--platform`, `--event-title`, …) and/or pass full bodies with **`--json-input '<json>'`** (JSON wins on merge). Set **`platform`** inside each **`ExecutionScope`** (same as **`environment`**, **`timeWindow`**, etc.).
- **Time window (required):** nest under **`timeWindow`**. CLI **`--relative-window 604800s`** seeds `timeWindow: { relativeWindow: "604800s" }` on the base scope. In JSON/MCP, use **`"timeWindow":{"relativeWindow":"604800s"}`** (Duration string ending in **`s`**). **Do not** put flat **`relativeWindow`** (or `{ "seconds": … }`) as a sibling of **`environment`** on the scope — `@testchimp/cli` ≥ **0.1.11** rejects that shape.
- **RUM ingest:** client SDKs stamp platform on every batch via HTTP header **`testchimp-rum-platform`** (`1` = web, `2` = iOS, `3` = Android). Analytics scopes filter on the stored enum, not on request-body platform fields on individual events.

### `query-truecoverage`

**MCP:** `query-truecoverage` · **CLI:** `testchimp query-truecoverage`

| Field / flag | Required when | Notes |
|--------------|---------------|--------|
| `view` / `--view` | Always | **`events`** \| **`event-details`** \| **`time-series`** \| **`transition`** \| **`child-tree`** |
| `eventTitle` / `--event-title` | `event-details`, `transition`, `child-tree` | Which event (and parent for child-tree). |
| `nextEventTitle` / `--next-event-title` | `transition` | Destination event title. |
| `metricType` / `--metric-type` | Optional for `time-series` | **`EventTimeSeriesMetricType`** enum name (see below). |

**Scope fields in `--json-input`:** prefer **`baseScope`** / **`comparisonScope`** on **`transition`** and **`child-tree`**; **`baseExecutionScope`** / **`comparisonExecutionScope`** on **`events`**, **`event-details`**, and **`time-series`**; **`coverageScope`** on **`transition`** and **`child-tree`** for coverage columns. Legacy field names are accepted and map to the same proto messages.

Routed by `view` to the same POST bodies as the legacy tools (see [legacy routes](#legacy-truecoverage-subcommands-still-callable)).

### `list-truecoverage-dimensions`

**MCP:** `list-truecoverage-dimensions` · **CLI:** `testchimp list-truecoverage-dimensions`

| Field / flag | Required when | Notes |
|--------------|---------------|--------|
| `kind` / `--kind` | Always | **`environments`** \| **`session-metadata-keys`** \| **`event-metadata-keys`** |
| `eventTitle` / `--event-title` | `kind=event-metadata-keys` | Event whose metadata keys to list. |

### Scope-seeding flags (`query-truecoverage`)

These seed the base scope (and merge under **`baseExecutionScope`** / **`baseScope`** depending on view; JSON merges on top; JSON wins):

| Flag | Seeds |
|------|--------|
| `--environment <s>` | `environment` |
| `--relative-window <duration>` | `timeWindow.relativeWindow` (e.g. `604800s`) |
| `--platform <web\|ios\|android>` | `platform` (aliases or `WEB_` / `IOS_` / `ANDROID_EXECUTION_PLATFORM`) |
| `--release <s>` | `release` |
| `--branch-name <s>` | `branchName` |

Also: `--event-title`, `--next-event-title`, `--metric-type` when the selected **`view`** needs them.

### Listed TrueCoverage tools → API route

| Listed tool / CLI | API route (POST) | Body (by `view` / `kind`) |
|-------------------|------------------|---------------------------|
| `list-truecoverage-dimensions` `kind=environments` | `/api/mcp/list_rum_environments` | **`{}`** |
| `list-truecoverage-dimensions` `kind=session-metadata-keys` | `/api/mcp/truecoverage_session_metadata_keys` | **`{}`** |
| `list-truecoverage-dimensions` `kind=event-metadata-keys` | `/api/mcp/truecoverage_event_metadata_keys` | **`ListEventMetadataKeysRequest`** |
| `query-truecoverage` `view=events` | `/api/mcp/truecoverage_list_events` | **`ListEventsRequest`** |
| `query-truecoverage` `view=event-details` | `/api/mcp/truecoverage_event_details` | **`GetEventDetailsRequest`** |
| `query-truecoverage` `view=child-tree` | `/api/mcp/truecoverage_list_child_event_tree` | **`ListChildEventTreeRequest`** |
| `query-truecoverage` `view=transition` | `/api/mcp/truecoverage_detailed_event_transition` | **`GetDetailedEventTransitionSummaryRequest`** |
| `query-truecoverage` `view=time-series` | `/api/mcp/truecoverage_event_time_series` | **`EventTimeSeriesRequest`** |

For **`kind=event-metadata-keys`** (or **`view`** values that need a title), supply **`eventTitle`** via **`--event-title <title>`** or inside **`--json-input`** as **`{"eventTitle":"…"}`** (merged; JSON wins if both set).

### Legacy TrueCoverage subcommands (still callable)

| Legacy subcommand | Same API route as |
|-------------------|-------------------|
| `list-rum-environments` | `list-truecoverage-dimensions --kind environments` |
| `get-truecoverage-session-metadata-keys` | `list-truecoverage-dimensions --kind session-metadata-keys` |
| `get-truecoverage-event-metadata-keys` | `list-truecoverage-dimensions --kind event-metadata-keys` |
| `get-truecoverage-events` | `query-truecoverage --view events` |
| `get-truecoverage-event-details` | `query-truecoverage --view event-details` |
| `get-truecoverage-child-event-tree` | `query-truecoverage --view child-tree` |
| `get-truecoverage-event-transition` | `query-truecoverage --view transition` |
| `get-truecoverage-event-time-series` | `query-truecoverage --view time-series` |

### JSON encoding rules (protobuf JSON mapping)

| Concept | JSON shape |
|--------|------------|
| Field names | **camelCase** (e.g. `branchName`, `baseExecutionScope`, `timeWindow`). |
| Enums | **String** enum name, e.g. **`"EQUALS"`**, **`"SESSION_COUNT"`**, **`"WEB_EXECUTION_PLATFORM"`** (not numeric wire values). |
| `google.protobuf.Timestamp` | **RFC 3339** string, e.g. **`"2024-03-05T00:00:00.000Z"`**. |
| `google.protobuf.Duration` | **String** ending in **`s`**, e.g. **`"604800s"`** (seven days), **`"1.5s"`**. Do **not** rely on `{ "seconds": … }` objects for MCP JSON; use the string form. |
| `oneof` | Only the chosen branch’s field appears (e.g. either **`relativeWindow`** or **`fixedWindow`** under **`timeWindow`**, not both). |
| Optional fields | Omit when unused. |

### Shared types (use inside execution scopes)

#### `TypedValue` (for metadata filter values)

Exactly **one** of:

| Field | Type | Meaning |
|-------|------|--------|
| `stringValue` | string | |
| `intValue` | string (preferred) or number | Protobuf JSON often uses **string** for int64; use strings for large integers. |
| `floatValue` | number | |
| `boolValue` | boolean | |

#### `MetadataFilterOperator` (enum string)

`UNKNOWN_OPERATOR` \| `EQUALS` \| `NOT_EQUALS` \| `GREATER_THAN` \| `LESS_THAN`

#### `MetadataFilter`

| Field | Type | Notes |
|-------|------|--------|
| `key` | string | Session metadata key. |
| `value` | object (`TypedValue`) | |
| `operator` | string (`MetadataFilterOperator`) | |

#### `TimeWindow` (oneof)

| Branch | Type | Notes |
|--------|------|--------|
| `relativeWindow` | **string** (`Duration`) | e.g. **`"2592000s"`** (30 days). |
| `fixedWindow` | object | See below. |

**`fixedWindow`**

| Field | Type |
|-------|------|
| `startTime` | string (`Timestamp`, RFC 3339) |
| `endTime` | string (`Timestamp`, RFC 3339) |

#### `ExecutionScope`

| Field | Type | Notes |
|-------|------|--------|
| `environment` | string | **Required** for meaningful queries — RUM environment tag (e.g. `production`, `QA`). |
| `timeWindow` | object (`TimeWindow`) | **Required** — nest `relativeWindow` / `fixedWindow` **here**. Flat `relativeWindow` on the scope is invalid. |
| `release` | string | Optional filter. |
| `branchName` | string | Optional filter. |
| `metadataFilters` | array of `MetadataFilter` | Optional. |
| `platform` | string (`ExecutionPlatform`) | Optional — **`WEB_EXECUTION_PLATFORM`**, **`IOS_EXECUTION_PLATFORM`**, **`ANDROID_EXECUTION_PLATFORM`**. Filters rows stamped at ingest (RUM header **`testchimp-rum-platform`**). Omit to include all platforms in the scope’s environment/window. |
| `automationEmitsOnly` | boolean | When **`true`** on **`comparisonExecutionScope`** (or coverage-style scopes below), coverage alignment uses only RUM emits that carry **test** identity (`test_id`). **Ignored** for **`baseExecutionScope`** / **`baseScope`** per proto comments. |

### Per-request JSON payloads (`--json-input`)

#### `ListEventsRequest`: `query-truecoverage` `view=events` (legacy `get-truecoverage-events`)

| Field | Type | Notes |
|-------|------|--------|
| `baseExecutionScope` | `ExecutionScope` | Baseline funnel / session set. |
| `comparisonExecutionScope` | `ExecutionScope` | Optional second scope (e.g. coverage-aligned). |

#### `GetEventDetailsRequest`: `query-truecoverage` `view=event-details` (legacy `get-truecoverage-event-details`)

| Field | Type | Notes |
|-------|------|--------|
| `baseExecutionScope` | `ExecutionScope` | |
| `comparisonExecutionScope` | `ExecutionScope` | Optional. |
| `eventTitle` | string | **Required** — which event’s detail view. |

#### `ListChildEventTreeRequest`: `query-truecoverage` `view=child-tree` (legacy `get-truecoverage-child-event-tree`)

| Field | Type | Notes |
|-------|------|--------|
| `eventTitle` | string | Parent event. |
| `baseScope` | `ExecutionScope` | |
| `coverageScope` | `ExecutionScope` | Used for coverage columns. |

**Note:** `metadataFilters` inside scopes are **ignored** for transition funnel stats (proto).

#### `GetDetailedEventTransitionSummaryRequest`: `query-truecoverage` `view=transition` (legacy `get-truecoverage-event-transition`)

| Field | Type | Notes |
|-------|------|--------|
| `eventTitle` | string | From event. |
| `nextEventTitle` | string | To event. |
| `baseScope` | `ExecutionScope` | |
| `coverageScope` | `ExecutionScope` | |

**Note:** `metadataFilters` inside scopes are **ignored** (same as child-event tree).

#### `EventTimeSeriesRequest`: `query-truecoverage` `view=time-series` (legacy `get-truecoverage-event-time-series`)

| Field | Type | Notes |
|-------|------|--------|
| `baseExecutionScope` | `ExecutionScope` | |
| `eventTitle` | string | |
| `metricType` | string | **`EventTimeSeriesMetricType`** enum name — see table below. |

**`EventTimeSeriesMetricType`**

`EVENT_TIME_SERIES_METRIC_UNSPECIFIED` \| `SESSION_COUNT` \| `RELATIVE_FREQUENCY` \| `PERCENTAGE_TERMINAL_EVENT` \| `SESSION_POSITION` \| `TIME_TO_NEXT_EVENT` \| `REVERSE_INDEX` \| `TIME_FROM_START` \| `TIME_TO_END` \| `TIME_SINCE_PREVIOUS_EVENT`

#### `ListEventMetadataKeysRequest`: `list-truecoverage-dimensions` `kind=event-metadata-keys` (legacy `get-truecoverage-event-metadata-keys`)

| Field | Type | Notes |
|-------|------|--------|
| `eventTitle` | string | **Required** (or **`--event-title`**). |

### Examples

List RUM environment tags:

```bash
testchimp list-truecoverage-dimensions --kind environments
```

Relative window via flags (last 7 days):

```bash
testchimp query-truecoverage --view events --environment QA --relative-window 604800s
```

Same via `--json-input` (legacy scope field names still accepted):

```bash
testchimp query-truecoverage --view events --json-input '{"baseScope":{"environment":"QA","timeWindow":{"relativeWindow":"604800s"}}}'
```

Fixed calendar window:

```bash
testchimp query-truecoverage --view events --json-input '{"baseExecutionScope":{"environment":"production","timeWindow":{"fixedWindow":{"startTime":"2026-04-01T00:00:00.000Z","endTime":"2026-04-23T23:59:59.000Z"}}},"comparisonExecutionScope":{"environment":"production","timeWindow":{"relativeWindow":"604800s"},"automationEmitsOnly":true}}'
```

Event details:

```bash
testchimp query-truecoverage --view event-details --event-title "Checkout completed" --json-input '{"baseScope":{"environment":"QA","timeWindow":{"relativeWindow":"2592000s"}}}'
```

Prod iOS real users vs QA iOS automation:

```bash
testchimp query-truecoverage --view events --json-input '{"baseExecutionScope":{"environment":"prod","platform":"IOS_EXECUTION_PLATFORM","timeWindow":{"relativeWindow":"2592000s"}},"comparisonExecutionScope":{"environment":"QA","platform":"IOS_EXECUTION_PLATFORM","timeWindow":{"relativeWindow":"2592000s"},"automationEmitsOnly":true}}'
```

Legacy subcommands in the table above accept the same flags and JSON bodies if scripts still call them.

Deeper product context: [instrument-truecoverage.md](./instrument-truecoverage.md).

---

## Workflows and policies (CLI ≥ 0.1.21)

Policies live under **`plans/knowledge/policies/*.policy.md`**. See [`policies-and-traceability.md`](./policies-and-traceability.md) and [`create-policy.md`](./create-policy.md).

### `get-policies`

**API:** `POST /api/mcp/get_policies`

Pass **`policyFileName`** for one file. **Omit `policyFileName` to list** (optional `workflowId` filter).

| Flag | Required | Body field | Notes |
|------|----------|------------|-------|
| `--policy-file-name <name>` | No | `policyFileName` | e.g. `connect-to-test-env.policy.md`, **`global.policy.md`**. Server coerces to `*.policy.md` (same rules as `upsert-policy`). Omit to list. |
| `--json-input` | No | `policyFileName` / `workflowId` | Alternative to `--policy-file-name`; `workflowId` filters the list by frontmatter `workflow-id`. |

**Global policy:** `testchimp get-policies --policy-file-name global.policy.md` — frontmatter is **`policy-kind: global`** (no `workflow-id`). See [`policies-and-traceability.md`](./policies-and-traceability.md).

### `upsert-policy`

**API:** `POST /api/mcp/upsert_policy`

Create or update a policy on the platform immediately after writing the file locally (git push also syncs later).

| Flag | Required | Body field | Notes |
|------|----------|------------|-------|
| `--policy-file-name <name>` | Yes* | `policyFileName` | e.g. `connect-to-test-env.policy.md` (`.policy.md` coerced if missing) |
| `--content <markdown>` | Yes* | `content` | Full markdown including frontmatter |
| `--content-file <path>` | Yes* | `content` | Read markdown from disk (alternative to `--content`) |

\*Or provide both fields via `--json-input`.

```bash
testchimp upsert-policy \
  --policy-file-name connect-to-test-env.policy.md \
  --content-file plans/knowledge/policies/connect-to-test-env.policy.md
```

### `get-plans-support-file`

**API:** `POST /api/mcp/get_plans_support_file`  
**Requires:** CLI ≥ **0.1.32**

Fetch a file under the mapped **plans** root from the platform by relative path. Primary use: load a workflow execution plan named in Continue Locally / implement prompts **before** falling back to the local git copy (UI edits may not be committed).

| Flag | Required | Body field | Notes |
|------|----------|------------|-------|
| `--file-path <path>` | Yes* | `filePath` | Relative to mapped plans root (e.g. `knowledge/workflow_plans/run-qa/<ulid>.plan.md`). Leading `plans/` is stripped. |

\*Or provide `filePath` via `--json-input`.

**Coercion (under `knowledge/workflow_plans/`):** same as upsert (`*_plan.md` / bare `*.md` → **`*.plan.md`**).

**Response (JSON camelCase):**

| Field | Notes |
|-------|-------|
| `found` | `false` if no active file at that path |
| `supportFileId` | Platform support file id when found |
| `filePath` | Canonical relative path after coerce (no leading `plans/`) |
| `filetype` | e.g. `WORKFLOW_EXECUTION_PLAN` |
| `content` | Full file content when found |

```bash
testchimp get-plans-support-file \
  --file-path knowledge/workflow_plans/run-qa/01KXYW2NVMQPN4HQMJFC92KQ8P.plan.md
```

**Agent rule:** When a prompt names a plan file, call this **before** reading the repo copy. If `found: true`, write `content` to the mapped local path and treat that as the plan of record. See [`policies-and-traceability.md`](./policies-and-traceability.md), **SKILL.md** → Workflow execution plans, and [`workflow-execution-plans.md`](./workflow-execution-plans.md).

### `upsert-plans-support-file`

**API:** `POST /api/mcp/upsert_plans_support_file`  
**Requires:** CLI ≥ **0.1.24**

Create or update any file under the mapped **plans** root on the platform by relative path — **no git commit/push required**. Primary use: upload workflow execution plans after the Plan phase (especially cloud agents).

| Flag | Required | Body field | Notes |
|------|----------|------------|-------|
| `--file-path <path>` | Yes* | `filePath` | Relative to mapped plans root (e.g. `knowledge/workflow_plans/run-qa/<ulid>.plan.md`). Leading `plans/` is stripped. |
| `--content <markdown>` | Yes* | `content` | Full file content including frontmatter |
| `--content-file <path>` | Yes* | `content` | Read from disk (alternative to `--content`) |

\*Or provide both fields via `--json-input`.

**Coercion (under `knowledge/workflow_plans/`):** `*_plan.md` or bare `*.md` filenames are normalized to **`*.plan.md`** and stored as support filetype **`WORKFLOW_EXECUTION_PLAN`**. Prefer writing the canonical name yourself.

**Response (JSON camelCase):**

| Field | Notes |
|-------|-------|
| `supportFileId` | Platform support file id |
| `filePath` | Canonical relative path after coerce (no leading `plans/`) |
| `filetype` | e.g. `WORKFLOW_EXECUTION_PLAN` |
| `created` | `true` if new row, `false` if updated |

```bash
testchimp upsert-plans-support-file \
  --file-path knowledge/workflow_plans/run-qa/01KXYW2NVMQPN4HQMJFC92KQ8P.plan.md \
  --content-file plans/knowledge/workflow_plans/run-qa/01KXYW2NVMQPN4HQMJFC92KQ8P.plan.md
```

**Agent rule:** After writing a workflow plan file, calling this tool is a **blocking** step before Execute. Use the returned `filePath` if coerce changed the name. See [`policies-and-traceability.md`](./policies-and-traceability.md), **SKILL.md** → Workflow execution plans, and [`workflow-execution-plans.md`](./workflow-execution-plans.md).

### `list-workflow-catalog`

**API:** `POST /api/mcp/list_workflow_catalog`

Lists catalog workflows with Active / Disabled / Missing Config for the project. Use `--json-input '{}'` when no flags are needed.

Also related: **`report-agent-action`**, **`get-workflow-executions`** — see below and `testchimp <cmd> -h`.

### `get-workflow-executions`

Requires `@testchimp/cli` ≥ **2.0.0**.

**API:** `POST /api/mcp/get_workflow_executions`

List executions, fetch one by id, or get the last run (`workflowId` + `latestOnly=true`).

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--workflow-execution-id <id>` | `workflowExecutionId` | Fetch one execution. |
| `--workflow-id <id>` | `workflowId` | Catalog workflow id. |
| `--branch-name <name>` | `branchName` | Optional branch filter. |
| `--user-id <id>` | `userId` | Optional per-user last run. |
| `--latest-only` | `latestOnly` | Last execution for `workflowId`. |
| `--include-actions` | `includeActions` | Include the action timeline. |
| `--limit <n>` / `--offset <n>` | `limit` / `offset` | Limit max 200. |
| `--pending-approval-only` | `pendingApprovalOnly` | Only `PENDING_INVOKE_APPROVAL` / `PLANNED`. |
| `--assigned-to-me-only` | `assignedToMeOnly` | Executions assigned to the caller (OAuth user, or the bot's owner with `--bot`). |

```bash
testchimp get-workflow-executions --workflow-id run-qa --latest-only
testchimp get-workflow-executions --workflow-execution-id 01J... --include-actions
testchimp get-workflow-executions --assigned-to-me-only --pending-approval-only
```

### `update-project-init-status`

**API:** `POST /api/mcp/update_project_init_status`. MCP argument is **`{ "status": { … } }`**. Use these **exact snake_case** keys. Values must be the **full** enum (`PROJECT_INIT_ITEM_STATUS_DONE`, `PROJECT_INIT_ITEM_STATUS_SKIPPED`, `PROJECT_INIT_ITEM_STATUS_NOT_APPLICABLE`, `PROJECT_INIT_ITEM_STATUS_INCOMPLETE`) — never short `DONE` / `SKIPPED` / `NOT_APPLICABLE` / `INCOMPLETE` on write.

`platform_comms`, `folder_mapping`, `connect_to_test_env`, `ci_wiring` (required for `overall_complete`); optional `import_plans`, `import_tests`, `smoke_validation`.

Only **snake_case** is supported on **write**. Do **not** send camelCase (`platformComms`, `folderMapping`, `connectToTestEnv`, `ciWiring`, `importPlans`, `importTests`, `smokeValidation`, `overallComplete`). Do not send `overall_complete` (server-computed). Partial merge: send only the keys you are updating. After the call, **verify the returned status** for the keys you sent.

**Reading `get-project-init-status`:** prefer the snake_case keys above. If a snake_case key is absent, accept the camelCase twin. Treat `PROJECT_INIT_ITEM_STATUS_DONE` as complete (also accept bare `DONE` or boolean `true` on read).

### `get-onboarding-status`

**API:** `POST /api/mcp/get_onboarding_status`, body `{ "userId"?: string }` (CLI `--user-id`; defaults to `TESTCHIMP_USER_ID`). Read-only. Returns the project's setup launchpad: `steps[]` (`{ id: LAUNCHPAD_STEP_*, state: LAUNCHPAD_TODO | LAUNCHPAD_IN_PROGRESS | LAUNCHPAD_DONE | LAUNCHPAD_SKIPPED | LAUNCHPAD_STUCK }`), `completed`, and `nextStepCommand` (the `/testchimp …` command to suggest next; empty when the next step is in the UI). Works for every project, whether or not the dashboard shows the launchpad. Use at the end of workflows — [`onboarding-next-step.md`](./onboarding-next-step.md). Needs an MCP client with this tool; treat a missing tool or 404 as "skip".

### `report-agent-action` (first row vs close)

First successful RAA for a `workflowExecutionId` **creates** the run. Prefer opening with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity` equal to `workflowId`. Legacy: start with a non-`WORKFLOW` entity (`POLICY` + `CREATED` / `UPDATED` / `ANALYZED` and `entityIdentity` a real **`*.policy.md` filename**, e.g. `connect-to-test-env.policy.md`). Catalog ids such as `project-init` or `init` are **rejected** on `POLICY`. Close with `entityType: WORKFLOW`, `actionType: ACTION_COMPLETED` or `ACTION_FAILED`, `entityIdentity` equal to `workflowId`. **`WORKFLOW` + `ANALYZED` is rejected** by the MCP schema.

### `update-workflow-execution-assignees` (CLI ≥ **0.1.91**)

**API:** `POST /api/mcp/update_workflow_execution_assignees`. **Mutating.** Sets the assignee and / or CC list of a workflow execution. Executions get an assignee automatically when their plan-approval or approve-to-invoke notification goes out (the initiator if they're on the team, otherwise the first notified recipient; everyone else notified is CC'd). After that, approval and completion notifications go to the assignee and CC instead of the configured recipients.

Needs a user: an OAuth session, or a project API key **with** `--bot <botId>` (acts as the bot's owner). Plain API keys get 403. The caller must be a team member and either the current assignee or an org admin; the admin override needs an OAuth session (not `--bot`). Anyone on the team can assign an execution that has no assignee yet, and a CC'd user can remove themselves. A CC needs an assignee; adds can't take the CC list past 20 users; the assignee is dropped from CC automatically. New assignee and newly CC'd users get the `workflow-execution-assigned` bot event plus email / Slack per their notification settings. Removals notify nobody.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--workflow-execution-id <id>` | Yes | `workflowExecutionId` | |
| `--assignee <emailOrUserId>` | No | `assigneeEmail` / `assigneeUserId` | Values containing `@` are emails |
| `--add-cc <list>` | No | `addCcEmails` / `addCcUserIds` | Comma-separated emails or user ids |
| `--remove-cc <list>` | No | `removeCcUserIds` | Comma-separated user ids |
| `--json-input …` | No | (merge) | |

Returns the updated `WorkflowExecution` (`assigneeUserId`, `ccUserIds`, `assignmentHistory`). 409: the assignment changed since it was read; re-read and retry. Only change assignees after the user has named the person and approved.

```bash
testchimp --bot <botId> update-workflow-execution-assignees --workflow-execution-id 01J... --assignee dana@acme.com --add-cc lee@acme.com
```

### `ask-user-question-async` (CLI ≥ **2.0.2**)

**API:** `POST /api/mcp/ask_user_question_async`. **Mutating.** Requires `@testchimp/cli` ≥ **2.0.2**. Ask a person a question with structured choices when this workflow is running on a cloud agent and no live UI is attached. Requires `workflowExecutionId`. Do not call it from a local IDE chat, when `CHIMPHANDS_UI_ATTACHED=true`, or when `TESTCHIMP_EXECUTION_SOURCE=LOCAL_AGENT` — ask in the conversation instead. Put the recommended choice first. One open question per execution. The platform notifies the automation's humans, or shows the question in an open ChimpHands session.

| Flag | Required | Notes |
|------|----------|--------|
| `--workflow-execution-id <id>` | Yes | Same id as the rest of the run |
| `--question <text>` | Yes | |
| `--choices <json>` | Yes | JSON array of `{id,label}` |
| `--recommended-choice-id <id>` | No | Moved first; label gains ` (recommended)` if missing |
| `--chimphands-session-id <id>` | No | When the run is a ChimpHands session |

```bash
testchimp ask-user-question-async --workflow-execution-id 01J... --question "Which suite?" --choices '[{"id":"smoke","label":"Smoke"},{"id":"full","label":"Full"}]' --recommended-choice-id smoke
```

---

## Feature Flag Coverage (CLI ≥ **2.0.8**)

Per-story feature flag arm coverage. Playbooks: [`setup-feature-flag-coverage.md`](./setup-feature-flag-coverage.md) (instrument the app, verify), [`feature-flag-coverage.md`](./feature-flag-coverage.md) (read arms, close gaps). Needs a backend with the three `/api/mcp/*` endpoints below. None of these tools ever returns provider credentials; never ask the user for any.

### `get-feature-flag-setup-status`

**API:** `POST /api/mcp/get_feature_flag_setup_status` (read-only, no arguments)

Returns (camelCase): `providerConnected`, `providerId`, `lastSyncAtMillis` and `lastSyncStatus` (`FF_SYNC_OK` \| `FF_SYNC_FAILED`), `catalogFlagCount`, `anyEvaluationsIngested`, `lastEvaluationAtMillis`, `sourcesSeen` (`FRONTEND` \| `BACKEND` \| `FORCED`, last 30 days), `observedFlagKeys`, `observedUnmappedFlagKeys` (flags seen on tests linked to no story; capped at 50), `settingsUrl` (Project settings → Integrations → Feature flags), `coverageUrl`.

`BACKEND` missing usually means `TESTCHIMP_FLAG_ECHO` is off in the test environment. If the provider is not connected, give the user `settingsUrl` so an org admin connects it there.

```bash
testchimp get-feature-flag-setup-status
```

### `get-feature-flag-coverage`

**API:** `POST /api/mcp/get_feature_flag_coverage` (read-only)

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--story-ordinal-ids <csv>` | `storyOrdinalIds` | Numbers of `US-<n>`, no prefix. |
| `--folder-path <path>` | `scopes[].folderPath` | Slash-separated plans folder (e.g. `plans/stories/checkout`). |
| `--artifact-type <type>` | `scopes[].artifactType` | `USER_STORY_ARTIFACT` \| `SCENARIO_ARTIFACT`; requires `--folder-path`. |
| `--scopes <json>` | `scopes` | JSON array of `FileScope`; prefer `--json-input` for nested bodies. |
| `--branch-name <s>` | `branchName` | An unknown branch returns **HTTP 400**: retry without it. |
| `--environment <s>` | `environment` | |
| `--release <label>` | `release` | Same release flag as the rest of the CLI. |
| `--window-start-millis <ms>` / `--window-end-millis <ms>` | `windowStartMillis` / `windowEndMillis` | UTC epoch millis. Default window: last 30 days. |
| `--all-arms` | `untestedOnly: false` | Include tested arms and stories with no untested arms. Default (omit) is `untestedOnly: true`. |
| `--max-stories <n>` | `maxStories` | Default 20, max 100. |

Response: `stories[]` (`storyId`, `storyOrdinalId`, `storyTitle`, `armsCovered`, `armsTotal`, `untestedArmCount`, `linkedScenarios[]`, `flags[]` with `flagKey`, `displayName`, `kind`, `relevance`, `catalogKnown`, `archived`, and `arms[]` with `variantKey`, `status`, `inCatalog`, `rolloutPercent`, `sources`, `coveringTests[]` (`testId`, `testName`, `latestFailed`)), plus `matchingStoryCount`, `truncated`, `flagsRelevant`, `armsCovered`, `armsTotal`, `providerConnected`, `anyEvaluationsIngested`, `observedUnmappedFlagKeys`, `coverageUrl`. Arm `status`: `ARM_TESTED` \| `ARM_TESTED_FORCED` \| `ARM_UNTESTED` \| `ARM_IGNORED`. How to read and act on it: [`feature-flag-coverage.md`](./feature-flag-coverage.md).

```bash
testchimp get-feature-flag-coverage --story-ordinal-ids 12,14
testchimp get-feature-flag-coverage --folder-path plans/stories/checkout --max-stories 50
testchimp get-feature-flag-coverage --release 1.4.0 --all-arms
```

### `set-story-feature-flag-relevance`

**API:** `POST /api/mcp/set_story_feature_flag_relevance` (mutating, idempotent)

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--story-ordinal-id <n>` | `storyOrdinalId` | Number of `US-<n>`. One of this or `--story-id` is required. |
| `--story-id <id>` | `storyId` | |
| `--flag-key <key>` | `flagKey` | Required. |
| `--state <state>` | `state` | Required: `AUTO` (remove the override) \| `PINNED` \| `EXCLUDED`. |

```bash
testchimp set-story-feature-flag-relevance --story-ordinal-id 12 --flag-key new-checkout --state PINNED
```

---

## Pathway coverage (enterprise, `TRACE_COVERAGE`; CLI ≥ **2.1.0**, next release after 2.0.8)

Which request paths production traffic takes through your services that no test exercises. Playbooks: [`upkeep.md`](./upkeep.md) § Pathway coverage (read gaps, close them with tests) and [`setup-trace-coverage.md`](./setup-trace-coverage.md) (set up the gateway and test tagging). Both tools need the `TRACE_COVERAGE` capability (granted by ops, never by trial); soft-skip silently without it. Neither tool returns gateway keys, API keys or OTLP tokens; never ask the user for any.

### `get-pathway-coverage-setup-status`

**API:** `POST /api/mcp/get_pathway_coverage_setup_status` (read-only, no arguments)

Returns (camelCase): `capabilityEnabled` (when `false` nothing else is meaningful), `gateways[]` (`id`, `displayName`, `gatewayVersion`, `hostname`, `lastSeenAtMillis`, `enrolledAtMillis`, `disabled`), `lastBundleReceivedAtMillis`, `anyProdData`, `testEnvironmentsWithData`, `anyTaggedTestData` (test traffic carries execution ids, so release and story scopes work), `entrypointsSeen`, `unmatchedEntrypoints` (entrypoints that matched no OpenAPI operation in the gateway), `nextStep` (`TRACE_SETUP_ENROLL_GATEWAY` \| `TRACE_SETUP_FIRST_PROD_BUNDLE` \| `TRACE_SETUP_FIRST_TEST_BUNDLE` \| `TRACE_SETUP_TAG_TESTS` \| `TRACE_SETUP_DONE`), `nextStepHint` (one sentence to act on or relay), `coverageUrl`, `prodEnvironment`.

```bash
testchimp get-pathway-coverage-setup-status
```

### `get-pathway-coverage`

**API:** `POST /api/mcp/get_pathway_coverage` (read-only)

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--story-ordinal-ids <csv>` | `storyOrdinalIds` | `12` or `US-12`. |
| `--folder-path <path>` | `scopes[].folderPath` | Slash-separated plans folder (e.g. `plans/stories/checkout`). |
| `--artifact-type <type>` | `scopes[].artifactType` | `USER_STORY_ARTIFACT` \| `SCENARIO_ARTIFACT`; requires `--folder-path`. |
| `--scopes <json>` | `scopes` | JSON array of `FileScope`; prefer `--json-input` for nested bodies. |
| `--operation-keys <csv>` | `operationKeys` | Entrypoint operation keys from a previous result. |
| `--prod-environment <s>` | `prodEnvironment` | Default: the project's production environment. |
| `--test-environments <csv>` | `testEnvironments` | Default: every non-production environment with data in the window. |
| `--prod-window-days <n>` / `--test-window-days <n>` | `prodWindowDays` / `testWindowDays` | Default 30, max 90. |
| `--test-window-start <date>` / `--test-window-end <date>` | `testWindowStartMillis` / `testWindowEndMillis` | Set both or neither. `YYYY-MM-DD` is a UTC day. Overrides `--test-window-days`. |
| `--release <label>` | `release` | Only executions of the release count on the test side. |
| `--max-entrypoints <n>` | `maxEntrypoints` | Default 20 for agents, max 500. |
| `--max-gaps <n>` | `maxGapsPerEntrypoint` | Default 10, max 200. |
| `--include-story-view` | `includeStoryView` | Adds the per-story view. |

Response: `totals` (`entrypoints`, `pathways`, `untestedPathways`, `untestedSlices`, `percentTrafficFullyTested`, `requestsPerHour`, `errorRate`), `entrypoints[]` (`operationKey`, `serviceKey`, `requestsPerHour`, `errorRate`, `p95LatencyMillis`, `pathways`, `untestedPathways`, `untestedSlices`, `percentTrafficFullyTested`, `prodTruncated`, `testTruncated`, `gapCount`, and ranked `gaps[]`), `stories[]` (only with `--include-story-view`), `scope`, `scopeExecutionCount`, `anyProdData`, `entrypointsTotal`, `entrypointsTruncated`, `coverageUrl`. A gap has `kind` (`TRACE_GAP_PATHWAY` \| `TRACE_GAP_METADATA_SLICE`), `nodePath`, `metadataKey`, `bucketLabel`, `estimatedCount`, `prodShare`, `errorRate`, `latencyFactor`, `score`, `untestedDescendants` and an `exemplar` (`operationKey`, `serviceKey`, `httpMethod`, `pathTemplate`, `path[]` of `service` / `canonicalName` / `link`, `topLabels`). Labels are reduced values; no raw request data exists. Ignored gaps are not returned. How to act on it: [`upkeep.md`](./upkeep.md) § Pathway coverage.

```bash
testchimp get-pathway-coverage --folder-path plans/stories/checkout
testchimp get-pathway-coverage --story-ordinal-ids 12,14 --max-gaps 20
testchimp get-pathway-coverage --operation-keys "<key from a previous result>"
testchimp get-pathway-coverage --release 1.4.0
```

---

## API operations coverage (CLI ≥ **0.1.28**; observability-aware guidance ≥ **0.1.80**)

OpenAPI-backed API operation coverage (same payloads as the Operations UI). Prefer **`rootFilePath`** (repo-relative OpenAPI root) as the service resource id. **TestChimp operation id** = platform ULID (`id`), distinct from OAS `operationId`.

When observability ingress is configured, operation list/detail records also expose:

- `obsMappingState`: `API_OBS_NOT_CONFIGURED`, `API_OBS_MAPPED`, or `API_OBS_UNMAPPED_OBSERVED`.
- `runtimeObservation`: latest finalized production daily summary (latest-hour fallback), with `windowStartMillis`, `windowEndMillis`, `requestCount`, `rpm`, `errorCount`, `errorRate`, `p50LatencyMs`, `p95LatencyMs`, `p99LatencyMs`, `status2xxCount` through `status5xxCount`, and `syncStatus`.

Use fresh successful volume/error metrics to rank uncovered API operations. Use p95/p99 latency to prioritize performance-test creation/upkeep. Missing, stale, partial, no-data, or query-failed observations are unknown—not zero. These production signals select work; they do not define k6 load or thresholds.

Playbooks: [`api-testing.md`](./api-testing.md), [`create-tests.md`](./create-tests.md), [`upkeep.md`](./upkeep.md).

### `get-api-operations`

**API:** `POST /api/mcp/get_api_operations`

One tool. Identity args choose the mode:

- **No identity args** — list services (`services[]` with `rootFilePath`, `serviceKey`, `infoTitle`, `operationCount`).
- **`rootFilePath` / `serviceKey`** — list operations for that service (each has `id`, method/path, `coveringTestsPreview`, `coverageSummary`, observability fields when available).
- **`id`**, or **`oasOperationId`**, or **`method` + `path`** — operation detail (request/query/response field trees and response codes). The CLI rejects a detail call with no lookup identity.

| Flag | Description |
|------|-------------|
| `--id <ulid>` | **Preferred** for detail — TestChimp operation id. |
| `--root-file-path <path>` | Preferred service resource id (repo-relative OpenAPI root). Required with `--http-method` + `--path-template`; preferred with `--oas-operation-id`. |
| `--service-key <key>` | Internal service key alias. |
| `--oas-operation-id <id>` | OpenAPI operationId (prefer scoped by root/service; project-wide fallback if service omitted). |
| `--http-method <METHOD>` | With `--path-template` **and** root/service. |
| `--path-template <path>` | OpenAPI path template. |
| `--include-manual` | Include MANUAL test_mode coverage in previews. |
| `--include-removed` | Include soft-deleted operations. |

```bash
testchimp get-api-operations
testchimp get-api-operations --root-file-path services/featureservice/openapi/featureservice.json
testchimp get-api-operations --id 01HXYZ...
testchimp get-api-operations \
  --root-file-path services/featureservice/openapi/featureservice.json \
  --http-method POST --path-template /api/mcp/get_api_operations
```

Omit `--root-file-path` / `--service-key` only when intentionally listing **all** services; prefer a root when more than one service is configured. `operation.runtimeObservation` carries the latest daily summary when available.

### `list-api-operation-interactions`

**API:** `POST /api/mcp/list_api_operation_interactions` (CLI ≥ **0.1.31**)

Bounded newest-first redacted exemplars. Requires `--test-id` and/or `--operation-id`. Default `--interaction-type REAL`. Limit max 100.

```bash
testchimp list-api-operation-interactions --operation-id 01XYZ --interaction-type REAL --limit 100
```

---

## Performance testing (CLI ≥ 0.1.31)

Soft-gate with `get-org-capabilities` → `PERFORMANCE_TESTING`. Compare prints JSON to stdout; the CLI sets exit code `1` when `comparison.regressed` is `true` (or a flat `regressed: true`). A missing/incompatible baseline is an API error, not a silent pass.

### `list-perf-runs`

Requires `@testchimp/cli` ≥ **2.0.0** for `runId` / `includeRaw`. Omit `runId` to list; pass `--run-id` for one run.

| Flag | Maps to JSON field | Notes |
|------|-------------------|--------|
| `--run-id <id>` | `runId` | Fetch one run. |
| `--include-raw` | `includeRaw` | Include the raw performance payload. |
| `--testchimp-id <id>` | `testchimpId` | Journey / composite id. |
| `--kind JOURNEY\|COMPOSITE` | `kind` | |
| `--branch-name <name>` | `branchName` | |
| `--profile <name>` | `profile` | |
| `--dataset <name>` | `dataset` | |
| `--llm-mode <mode>` | `llmMode` | |
| `--environment <name>` | `environment` | |
| `--limit <n>` / `--offset <n>` | `limit` / `offset` | Limit max 100. |

```bash
testchimp list-perf-runs --testchimp-id checkout-journey --kind JOURNEY --limit 20
testchimp list-perf-runs --run-id 01ABC --include-raw
testchimp list-perf-baselines --testchimp-id checkout-journey
testchimp promote-perf-baseline --run-id 01ABC --env-class CI
testchimp compare-perf-to-baseline --run-id 01ABC --env-class CI --max-p95-regression-percent 10
testchimp list-related-perf-tests --scenario-titles "Checkout,Refund"
```

`get-requirement-coverage --include-perf` (or `--record-types smart_test,perf_test`) opts into `PERF_TEST` journey coverage without changing SMART_TEST/MANUAL defaults.

---

## Semantic similar tests (`/testchimp cleanup`)

Discover semantically similar SmartTest pairs using **TestLocators** (no platform `test_id`). Used by [`cleanup.md`](./cleanup.md).

### `list-semantic-similar-tests`

| Flag | Description |
|------|-------------|
| `--folder-path <path>` | Scope to folder under tests root (slash-separated). |
| `--json-input <json>` | Full request body; merges over flags. |

Example:

```bash
testchimp list-semantic-similar-tests --json-input '{ "scope": { "folderPath": ["auth"] } }'
```

Response records use camelCase TestLocators and `similarTests` with `classification` (`POTENTIAL_DUPLICATE` or `SIMILAR`). Pairs are deduped (A→B only when A.testId < B.testId).

### `set-entity-distinct`

Requires `@testchimp/cli` ≥ **2.0.0**. **`distinct` defaults true**. `--no-distinct` / `distinct=false` unmarks. Locators go in **`--json-input`**.

| Flag / JSON field | Notes |
|-------------------|--------|
| `--entity-type STORY\|SCENARIO\|TEST\|ISSUE\|EVENT` | Optional when both TEST locators are present (inferred `TEST`). |
| `--distinct` / `--no-distinct` | Mark (default) or unmark. |
| `focusTest` + `otherTest` or `distinctTest` | TEST locators. |
| `focusOrdinalId` / `otherOrdinalId` | Story / scenario / issue ordinals. |
| `focusEventTitle` / `otherEventTitle` | EVENT titles. |

```bash
testchimp set-entity-distinct --entity-type TEST --json-input '{
  "focusTest": {
    "folderPath": ["auth"],
    "fileName": "login.spec.ts",
    "testSuite": [],
    "testName": "user can log in"
  },
  "distinctTest": {
    "folderPath": ["auth"],
    "fileName": "signin.spec.ts",
    "testName": "login flow"
  }
}'
testchimp set-entity-distinct --no-distinct --json-input '{
  "entityType": "TEST",
  "focusTest": { "folderPath": ["auth"], "fileName": "a.spec.ts", "testName": "a" },
  "otherTest": { "folderPath": ["auth"], "fileName": "b.spec.ts", "testName": "b" }
}'
```

### `mark-tests-for-review`

Report existing SmartTests that an agent changed so humans can re-verify. Call it whenever you change one, in any workflow ([rules](./policies-and-traceability.md#flag-changed-tests-for-re-verification)). Always send per-test `confidence` 0–100 (higher = less need for human review). Do not read project config. Requires `@testchimp/cli` ≥ **0.1.33**.

```bash
testchimp mark-tests-for-review --json-input '{
  "tests": [
    {
      "test": {
        "folderPath": ["e2e", "auth"],
        "fileName": "login.spec.ts",
        "testName": "user can log in"
      },
      "confidence": 72
    }
  ],
  "workflowExecutionId": "<ulid>",
  "branchName": "feat/login"
}'
```

---

## Semantic nearby across entity types (QA Brain)

Requires `@testchimp/cli` ≥ **0.1.27**.

Find embedding-neighbors across Story / Scenario / Test / Issue / Event. Agents never use platform `test_id` — SmartTests use **TestLocator**; stories/scenarios/issues use **ordinal**; events use **title**.

### `list-semantic-nearby`

```bash
# Nearby tests for scenario ordinal 12
testchimp list-semantic-nearby --json-input '{
  "sourceEntityType": "SCENARIO",
  "sourceOrdinalId": 12,
  "targetEntityTypes": ["TEST"],
  "limit": 20
}'

# Nearby scenarios for a SmartTest
testchimp list-semantic-nearby --json-input '{
  "sourceEntityType": "TEST",
  "sourceTest": {
    "folderPath": ["auth"],
    "fileName": "login.spec.ts",
    "testName": "logs in"
  },
  "targetEntityTypes": ["SCENARIO"]
}'
```

Response buckets include `similarity`, `potentialDuplicate` (same-type), and identity fields (`test` / `ordinalId` / `eventTitle`).

Cross-type cleanup uses the same **`set-entity-distinct`** tool (ordinals / event titles via `--json-input`). See § [`set-entity-distinct`](#set-entity-distinct).

---

## ChimpHands (CLI ≥ **0.1.66** for `refresh-git-auth`)

GitHub Actions agent bridge. Subcommands under **`testchimp chimphands`**:

| Subcommand | Purpose |
| --- | --- |
| `run` / `serve` | Session bridge (used by the ChimpHands workflow; agents rarely invoke directly) |
| `report-branch --branch <name> [--pr-url <url>]` | Persist working branch / PR for the UI |
| **`refresh-git-auth`** | Remint ~1h GitHub App installation token and apply for `git`/`gh` — **never prints the token** |

```bash
# After auth failures on a long-lived ChimpHands job:
testchimp chimphands refresh-git-auth
# stdout: {"ok":true,"repositoryFullName":"org/repo","expiresAtMillis":...}
# then retry git push / gh …
```

Requires `TESTCHIMP_API_KEY` (+ `TESTCHIMP_BACKEND_URL` when configured). Branch/commit contract: [`chimphands.md`](./chimphands.md). Troubleshooting: [`chimphands-faq.md`](./chimphands-faq.md).

---

## QA bots (CLI ≥ **0.1.85**)

Used by QA-bot mode ([`bot-playbook.md`](./bot-playbook.md), [`bot-onboarding.md`](./bot-onboarding.md), [`bot-self-update.md`](./bot-self-update.md)). MCP tool names match the top-level commands; `register-bot-profile` / `ack-bot-events` are exposed on the CLI as `testchimp bot register-profile` / `testchimp bot ack`.

### Project binding (CLI ≥ **0.1.88**)

The bot host shares one TestChimp connector (one OAuth token, the user's) across all of a user's bots, so the connector names the **user** only. Each bot names its **project** with its own binding (`projectId`, `projectName`, `botId`, `projectApiKey`), fetched once with `get-bot-credentials` right after the user authorizes the connector for that bot's project, and stored bot-scoped.

- **Preferred path:** QA bots use the CLI (below) for TestChimp calls; it goes straight to featureservice / ingress. The remote MCP is for `get-bot-credentials`, `approve-agentwatch-pairing`, `invite-team-members` and as a fallback.
- **Remote MCP:** every tool takes optional `projectApiKey` and `botId` arguments. They are sent as `TestChimp-Api-Key` / `bot-id` alongside the connector's bearer: the key decides the project (the user must be a member) and the bearer decides the user. A QA bot token without a key gets 403 "no project binding", except on `get-bot-credentials` and `get-bot-compat`. A remote MCP URL's `?projectId=` does not replace the key for bot tokens (naming another project still gets 403); keep sending `projectApiKey`.
- **CLI:** save the binding once per computer, then add `--bot <botId>` to every command. It loads `~/.testchimp/bots/<botId>.json` and sets `TESTCHIMP_API_KEY`, `TESTCHIMP_BOT_ID` and the stored backend / ingress URLs for that command. These override inherited env, and an inherited `TESTCHIMP_OAUTH_TOKEN` is dropped. With only `TESTCHIMP_BOT_ID` set (no key, no token), the CLI loads that bot's binding if it has one. When an API-key caller sends `bot-id`, it acts as that bot's user, so `--user-id` isn't needed.

| Command | Notes |
| --- | --- |
| `get-bot-credentials` / `testchimp bot get-credentials` | `/api/mcp/get_bot_credentials`. Needs a connection approved with **Use this connection as my QA bot** (`bot_binding` scope), else 403. Returns `{projectId, projectName, botId, projectApiKey, userId, settingsUrl}` for the project picked on the consent page. Never print the key |
| `testchimp bot save-binding --bot-id <id> --project-id <id> [--project-name <n>]` | **Mutating (local file)**. Reads the key from stdin (wins over any inherited `TESTCHIMP_API_KEY`), else from `TESTCHIMP_API_KEY` set on that one command; never from an argument. Writes `~/.testchimp/bots/<botId>.json` (directory 0700, file 0600, `$TESTCHIMP_HOME` overrides) with `TESTCHIMP_BACKEND_URL` / `TESTCHIMP_INGRESS_URL` when set. Prints `{botId, projectId, bindingPath}` |
| `testchimp --bot <botId> <command …>` | Runs any command with that bot's binding. Fails with `No TestChimp binding for bot …` when the file is missing |
| `testchimp --bot <botId> bot exec -- <command …>` | Runs another program (Playwright, k6, a runner) with the binding in its env, without printing the key. Exit code is the program's |
| `testchimp bot remove-binding --bot-id <id>` | **Mutating (local file)**. Deletes the binding file |

```bash
printf '%s' "$KEY" | testchimp bot save-binding --bot-id 01JBOT... --project-id "$PROJECT_ID" --project-name "Payments"
testchimp --bot 01JBOT... get-my-tasks
testchimp --bot 01JBOT... bot exec -- npx playwright test --project=chromium
```

### Bot commands

| Command / tool | Route | Notes |
| --- | --- | --- |
| `get-my-tasks [--user-id <id>]` | `/api/mcp/get_my_tasks` | `assignedScenarios`, `assignedIssues`, `testsAwaitingVerification`. OAuth → token's user; API key with a `bot-id` (`--bot`) → that bot's user; plain API key → `--user-id` required |
| `list-tests-awaiting-verification [--user-id] [--limit]` | `/api/mcp/list_tests_awaiting_verification` | Tests whose executions need human verification for the verified badge |
| `list-tests-with-verification-issues [--user-id] [--limit]` | `/api/mcp/list_tests_with_verification_issues` | Tests a reviewer flagged as not properly covering a scenario (red badge), with the reviewer's note. Fix the test, then `mark-tests-for-review` |
| `get-qa-posture` | `/api/mcp/get_qa_posture` | Releases, issue counts by status/severity, active test runs, tests awaiting verification count |
| `get-bot-compat` / `testchimp bot compat [--skill-version <v>]` | `/api/mcp/get_bot_compat` | `minSkillVersion`, `minCliVersion`, `eventSchemaVersion`; `bot compat` adds `cliUpgradeRequired` / `skillUpgradeRequired` |
| `get-bot-profile` / `testchimp bot get-profile [--bot-id]` | `/api/mcp/get_bot_profile` | Identity, role, capabilities, subscriptions, paused, webhook health |
| `register-bot-profile` / `testchimp bot register-profile` | `/bots/register_profile` | **Mutating** — replaces profile + subscriptions atomically |
| `ack-bot-events` / `testchimp bot ack <eventIds...> [--ack-url]` | ingress `/bot/events/ack` | 1–100 ids; prints `eventId<TAB>status`; non-zero exit on `BOT_ACK_UNKNOWN_EVENT` / `BOT_ACK_NOT_A_TARGET` / `BOT_ACK_MISSING_BOT_ID` |

```bash
testchimp bot register-profile --role DEVELOPER --responsibilities "Payments API" \
  --capability ISSUE_FIX --capability E2E_AUTHORING \
  --subscriptions-json @subscriptions.json        # or inline JSON array
testchimp bot ack 01JEVT1 01JEVT2 --ack-url https://ingress.testchimp.io/bot/events/ack
# 01JEVT1	BOT_ACK_ACKED
# 01JEVT2	BOT_ACK_ALREADY_ACKED
```

`--ack-url` must be https (http only for localhost) and on a TestChimp host or the `TESTCHIMP_INGRESS_URL` host. A 404 from ingress means the deployment does not support bot acks yet.

### AgentWatch credentials (`testchimp bot connect`)

Headless AgentWatch (`npx -y @testchimp/agentwatch@latest …`) acts as the user, so it needs their user id, PAT and the project API key. **QA bots always use `--pair`**: the user's single connector consent already covers it, so there is no second browser page. Plain `bot connect` (manual use without a bot) gets them through OAuth (PKCE, loopback redirect, opt-in `agentwatch` scope shown on the consent page) and one call to `/bots/get_agentwatch_credentials`, then stores them in `~/.testchimp/agentwatch/credentials.json` (0600, keyed by project, `$TESTCHIMP_HOME` overrides) with the backend / ingress URLs. The OAuth refresh token is revoked immediately. No TestChimp Studio install or sign-in is needed.

| Command | Notes |
| --- | --- |
| `testchimp bot connect [--project-id <id>] [--no-browser] [--port <n>] [--timeout-ms <n>]` | **Mutating (local file)**. Prints the approval URL to stderr and opens the browser. Prints `{projectId, userId, email?, botId?, credentialsPath}` (never the keys). `--project-id` fails unless that project was approved. Uses `TESTCHIMP_BACKEND_URL` (ingress from `TESTCHIMP_INGRESS_URL`, else the matching SaaS ingress). Errors: `The user denied access`, `does not match --project-id`, `did not grant the agentwatch scope` (deployment too old), timeout (exit 1) |
| `testchimp bot connect --pair [--project-id <id>]` | **Mutating (local file)**. No browser. Keeps a random verifier in `~/.testchimp/agentwatch/pairing.json` (0600, replaces any earlier one) and prints `{pairingCode, expiresAtMillis}` for the QA bot to approve. Run on the user's computer |
| `testchimp bot approve-pairing <pairingCode>` | **Bot side** (same as MCP `approve-agentwatch-pairing`; QA bots use the MCP tool with their binding arguments, because this needs the connector's OAuth token). Needs the `agentwatch_pair` scope (granted to every connection approved with **Use this connection as my QA bot**), else 403. The pairing is tied to the binding's project and bot. Prints `{projectId, expiresAtMillis}`. The user's PAT never reaches the bot |
| `testchimp bot connect --finish-pair [--timeout-ms <n>]` | **Mutating (local file)**. Redeems the pending pairing with its verifier (polls up to 60 s by default), stores the credentials like browser `connect`, deletes `pairing.json`. Errors: `has not been approved yet`, `expired` / `No pending AgentWatch pairing` (start again), `approved project … not …` (nothing stored), 404 (deployment too old) |
| `testchimp bot disconnect --project-id <id>` | **Mutating (local file)**. Removes that project's entry; prints `{projectId, removed, credentialsPath}` |

Pairings are single use and expire after 10 minutes. The pairing code is SHA-256(verifier), so it is useless without the verifier on the user's computer.

```bash
testchimp bot connect --pair --project-id "$PROJECT_ID"   # user's computer → prints pairingCode
testchimp bot approve-pairing "$PAIRING_CODE"              # bot side (or MCP approve-agentwatch-pairing)
testchimp bot connect --finish-pair                        # user's computer
npx -y @testchimp/agentwatch@latest query --project-id "$PROJECT_ID"
```

### Workspace folder mapping (local, no API route)

Per-user mapping of a local repo folder to a TestChimp project, stored in `~/.testchimp/projects.json` (`$TESTCHIMP_HOME` overrides). This is the same file TestChimp Studio and the headless AgentWatch daemon (`npx -y @testchimp/agentwatch@latest …` or `testchimp-studio agentwatch …`) read. Used by bot onboarding step 6 ([`bot-onboarding.md`](./bot-onboarding.md)).

| Command | Notes |
| --- | --- |
| `testchimp workspace map --project-id <id> --folder <path> [--project-name <name>] [--reassign] [--skip-repo-check]` | **Mutating (local file)**. The folder must be a git work tree. When a credential is set and the project has a connected repo (`get-git-folder-mapping`), the folder must be the repository root and one of its remotes must match. A folder belongs to one project, so pass `--reassign` to move it. Prints the mapping JSON. Errors: `NOT_FOUND`, `NOT_A_GIT_REPO`, `NOT_REPO_ROOT`, `REPO_MISMATCH`, `INVALID_PAYLOAD: folder already mapped to project <id>` (exit 1) |
| `testchimp workspace get --project-id <id>` | Prints `{id, projectId, projectName?, folders:[{id, path, name}], createdAtMillis, lastOpenedAtMillis, browserStartUrl?}`. Exit 1 when unmapped. Read-only |

```bash
testchimp workspace map --project-id "$PROJECT_ID" --folder ~/code/shop --project-name "Shop"
testchimp workspace get --project-id "$PROJECT_ID" | jq -r '.folders[0].path'
```

### Mapped folder sync in CI (`git-sync`, CLI ≥ 2.2.0)

Used by the CI job that [`mapped-folder-monitoring.md`](./mapped-folder-monitoring.md) writes for GitLab, Bitbucket and other CI (GitHub uses the `testchimp/restricted-git-sync@v1` Action, which runs the same logic). Needs **`@testchimp/cli` ≥ 2.2.0**; older CLIs print `unknown command`. Always invoke it as `npx -y @testchimp/cli@latest git-sync` so CI picks up fixes automatically and a repo's own older devDependency cannot shadow it.

| Command | Notes |
| --- | --- |
| `testchimp git-sync [--config <path>] [--print-trigger-paths] [--force-baseline] [--provider <github\|gitlab\|bitbucket>] [--repository <path>] [--branch <b>] [--default-branch <b>] [--before-sha <sha>] [--after-sha <sha>] [--host-url <url>]` | **Mutating (uploads mapped files)**. Reads `TESTCHIMP_API_KEY` (a CI integration key; no project id or other MCP env is needed) and detects provider, repository, branch and commits from the CI's own variables (GitHub, GitLab, Bitbucket); `TESTCHIMP_GIT_PROVIDER` / `_REPOSITORY` / `_BRANCH` / `_BEFORE_SHA` / `_AFTER_SHA` / `_DEFAULT_BRANCH` / `_HOST_URL` override or supply them. Uploads only paths under `testsFolder` and `plansFolder`, plus each OpenAPI root from `openapiRootPaths` (file, folder or glob) together with the files it reaches through local `$ref`s, wherever they live in the repo. `--print-trigger-paths` instead prints the CI path filters (tests, plans, referenced folders, config) and exits; local, needs no key. Prints `{"status":"synced"\|"skipped","reason"?}`. Exit 0 when the key is missing (`NO_API_KEY`) or a full git connection is active (`FULL_GIT_CONNECTED`), so a pipeline never fails for either; exit 1 on a rejected key or a failed sync. Needs full git history for diffs |
| `testchimp git-history [--provider <github\|gitlab\|bitbucket>] [--repository <path>] [--branch <b>] [--default-branch <b>] [--before-sha <sha>] [--after-sha <sha>] [--host-url <url>] [--seed] [--no-fetch]` | **Mutating (reports commit metadata)**. CI-only: reads `TESTCHIMP_API_KEY` (CI integration key) and the same CI-detected variables as `git-sync`. Fetches commit objects only (`git fetch --filter=tree:0`; `TESTCHIMP_GIT_TOKEN` supplies read access when the checkout has none), then sends sha, parent shas, generation, first line of the message and commit time for the commits this push added (plus a one-off seed). Run it as its **own job on every push, with no path filter**. Retries 5 times with backoff on network errors, 429 and 5xx; every message carries a deterministic id so retries are safe. Prints `{"status":"synced"\|"skipped","reason"?}`; exit 0 without a key or with a full git connection. `--seed` resends the seed; `--no-fetch` skips the fetch when the checkout already has full commit history. Never run it locally |

---

## Team invites (CLI ≥ **0.1.91**)

### `invite-team-members`

**API:** `POST /api/mcp/invite_team_members`. **Mutating** (sends invite emails). Invites teammates to the organisation; members can open every project in it. Used by **`/testchimp invite team`** ([`invite-team.md`](./invite-team.md)).

The inviter must be an **org admin**: the OAuth user (hosted MCP, or a QA bot's connector), or — with a project API key (stdio MCP / CLI) — the user in **`TESTCHIMP_USER_ID`** (sent as the `user-id` header; CLI ≥ 2.0.5). Without `TESTCHIMP_USER_ID` an API-key call gets 400; a user id outside the project's organisation gets 403. QA bots keep using the **MCP tool** with their binding arguments.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--emails <list>` | Yes | `emails` | Comma-separated; 1–20 per call. Only addresses the user confirmed |
| `--json-input …` | No | (merge) | |

Returns `{results: [{email, outcome, userId?, failureReason?}], teamSettingsUrl}`. `outcome`: `MCP_TEAM_INVITE_OUTCOME_INVITED` (email sent; joins as Viewer), `…_ALREADY_MEMBER`, `…_ALREADY_INVITED` (nothing re-sent), `…_FAILED` (`failureReason`: seat limit with upgrade link, email in another organisation, …). Errors for the whole call: 403 when the session has no user, the user isn't an org admin, or the org is on the single-user Indie plan; 400 for an invalid email or more than 20. Roles (for example Admin) and seats are managed at `teamSettingsUrl`.

```json
{ "emails": ["dana@acme.com", "lee@acme.com"] }
```

---

## Feedback to TestChimp (CLI ≥ **0.1.87**)

### `send-feedback`

**API:** `POST /api/mcp/send_feedback`. "Contact us" for agents: the message goes to the TestChimp team's support inbox with the project, organisation, user / bot id (when known) attached. Works with a project API key or OAuth token. When to use it: [`SKILL.md` § Feedback to TestChimp](../SKILL.md#feedback-to-testchimp). You may call this on your own after telling the user **what** you are sending and **why**. If they decline the tool, continue the workflow.

| Flag | Required | Maps to JSON field | Notes |
|------|----------|-------------------|--------|
| `--message <text>` | Yes | `message` | What happened, in plain words (≤ 10,000 chars) |
| `--category <c>` | No | `category` | `BUG` \| `USER_STRUGGLE` \| `FEATURE_REQUEST` \| `DOCS_GAP` \| `OTHER` (default) |
| `--context <text>` | No | `context` | What you were doing: workflow, command, error text, CLI / skill versions (≤ 20,000 chars) |
| `--agent-name <name>` | No | `agentName` | Your host, e.g. `Cursor`, `Claude Code`, `Grok QA bot` |
| `--json-input …` | No | (merge) | |

Prints `{"delivered": true}`. Limited to 30 messages per project per hour (HTTP 429 beyond that). Never include secrets, API keys or tokens.

```bash
testchimp send-feedback --category USER_STRUGGLE --agent-name "Cursor" \
  --message "User couldn't tell which env var holds the API key during /testchimp init" \
  --context "init-testchimp.md step 2; CLI 0.1.87; error: 401 Unauthorized"
```

---

## MCP parity (tool names)

MCP tool **names** match CLI **subcommands** (kebab-case) on **MCP API 2.0.0** (91 tools on CLI **2.0.5**, including **`get-eaas-config`**, last-resort **`ask-about-testchimp`** / **`ask-testchimp-question`**, **`ask-user-question-async`**, **`create-security-scan`**, and **`get-onboarding-status`**). See the [MCP 2.0.0 migration map](#mcp-200-migration-map) for old → new names.

## Related

- [init-testchimp.md](./init-testchimp.md) — workstation gate and MCP registration.
- [write-smarttests.md](./write-smarttests.md) — tool shapes and coverage calls.
- [chimphands.md](./chimphands.md) — ChimpHands on CI: session branch + end-of-turn commit.
- [chimphands-faq.md](./chimphands-faq.md) — ChimpHands CI auth and self-heal.

## Code coverage (changed or full inventory per release)

Playbook: [`setup-code-coverage.md`](./setup-code-coverage.md). Needs a backend with `/api/ingest_release_code_change_set` and `/api/mcp/get_code_coverage` (deprecated alias `/api/mcp/get_release_code_coverage`).

### `coverage release-scan`

Finds the functions in scope for a release and uploads them. `--scope` only decides what is uploaded, never which functions get coverage (coverage is measured for every function the tests run, changed or not). Default `--scope changed` uploads the delta since the prior release; `--scope all` uploads the full function inventory at head. Releases chain: the first scan for a project must be `--scope all` (the baseline); a later `--scope changed` scan must start at the commit the previous scanned release ended at, otherwise the server reports `GAP` and applies nothing until a `--scope all` scan resyncs. Only the latest scanned release can be rescanned. Reads git objects locally; uploads only hashes, signatures, paths and line numbers. Needs `@testchimp/code-coverage` installed.

```
testchimp coverage release-scan --release 1.4.0
testchimp coverage release-scan --release 1.4.0 --scope all
testchimp coverage release-scan --release 1.4.0 --head-sha <sha> --prior-sha <sha>   # restricted CI key
testchimp coverage release-scan --release 1.0.0 --first-release --dry-run
```

Flags: `--release`, `--scope changed|all` (default `changed`), `--head-sha`, `--prior-sha`, `--first-release` (every function counts as changed), `--config <path>` (default `.testchimp/coverage.json`), `--no-cache`, `--dry-run`, `--json`. With a project key the commits come from the release. A restricted CI key (scope `ci_code_coverage_ingest`) cannot read releases, so pass both shas. It refuses to guess a first release when the release cannot be read.

### `get-code-coverage-tree` (CLI ≥ **2.6.0**)

Coverage counts by folder and file. **Start here** to find where the gaps are, then list functions only for the folders that matter.

```
testchimp get-code-coverage-tree --release 1.4.0                       # components
testchimp get-code-coverage-tree --release 1.4.0 --path web/src --depth 2
testchimp get-code-coverage-tree --release 1.4.0 --layers e2e,unit,integration --changed-only
testchimp get-code-coverage-tree --release 1.4.0 --path web/src/checkout/pay.ts --states NOT_EXECUTED
```

Flags: `--release` (default: latest), `--path` (copy a node's `path` from an earlier answer: component name, then directories), `--depth 1..3`, `--layers e2e,unit,integration` (any combination, default `e2e`; a function is covered when any selected layer ran it), `--changed-only`, `--include-not-instrumented`, `--states` (a file's functions only). Each node and `summary` has `buckets`: `total`, `covered`, `coveredByE2e`, `coveredOnlyByOthers`, `partial`, `uncovered`, `percent` (absent when nothing was measured), `notInstrumented`, `notMeasured`. `truncated: true` means open a narrower path. When `changeSetStatus` is not `CODE_CHANGE_SET_AVAILABLE` there are no counts; read `changeSetMessage` and `releaseScanCommand`.

### `get-code-coverage`

Preferred read tool. Omit `--release` to use the latest non-archived catalog release. `--scope changed|all` (default changed) is a view filter: changed lists functions changed since the prior release, all lists every function alive at the release, including unchanged ones the tests covered. `summary.changedCount` / `stateCounts` are over changed functions; `summary.totalCount` / `allStateCounts` are over all code. Optional `--function-id` adds drill-down (missed lines, batches, tests; unit and integration lines per layer in `layerLines`).

From CLI **2.6.0** each function is one short row in `compactFunctions[]` (`functionId`, `componentName`, `path`, `displaySignature`, `startLine`, `changeKind`, `state` for E2E, `unitState`, `integrationState`, `coveredPercent`); pass `--full` for `functions[]` with every field. `--states` looks at the E2E state unless `--layers` names other layers: `--layers e2e,unit,integration --states NOT_EXECUTED` lists what **no** test ran. Unit and integration are yes or no (any line counts). Coverage includes all environments.

```
testchimp get-code-coverage --release 1.4.0 --scope changed --states NOT_EXECUTED,CHANGED_AFTER_LAST_TEST --limit 100
testchimp get-code-coverage --scope all --limit 20
testchimp get-code-coverage --release 1.4.0 --function-id <id>
testchimp get-code-coverage --release 1.4.0 --layers e2e,unit,integration --states NOT_EXECUTED,NOT_REACHED
```

Response: resolved `release`, `coverageScope`, `resolvedLatestRelease`, `changeSetStatus` (`CODE_CHANGE_SET_MISSING` \| `UPLOADING` \| `AVAILABLE`), `headSha`, `priorSha`, `summary`, `compactFunctions[]` (or `functions[]` with `--full`), `totalMatching`, `nextPageToken`, `measurementAvailable`, `releaseScanCommand`, plus drill-down fields when `functionId` was set. If `changeSetStatus` is MISSING, run `releaseScanCommand` in the repo and call again.

### `get-release-code-coverage` (deprecated alias)

```
testchimp get-release-code-coverage --release 1.4.0 --states NOT_EXECUTED,CHANGED_AFTER_LAST_TEST --limit 100
```

Same as `get-code-coverage` with release required and `coverageScope=CHANGED`. Prefer `get-code-coverage`.

### `coverage collect`

Finishes deferred server collectors (`coverage-py` and `dotnet-coverage` with `"mode": "deferred"`) after the server or container has stopped cleanly and flushed its coverage files. Remaps container paths using `pathMap` (and `.coveragerc` `[paths]` / `docker exec` for Python), uploads `SERVER` function evidence and closes the collector on the batch.

```
testchimp coverage collect --batch <batchInvocationId>
```

### `coverage run-batch` (CLI ≥ **2.5.2**)

Runs a command and records its coverage. For unit and integration it opens a **coverage** batch (`POST /api/coverage/batch_open` with `layer` and optional `release`), runs the command, then collects evidence and closes the batch. Does **not** create `test_invocation_batches` / SmartTest execution jobs.

`--layer e2e` (CLI ≥ **2.10.3** for the behaviour below) leaves live collectors to the Playwright reporter: each Playwright run records its own batch. `--release` labels coverage only, never test results: it labels the batch the CLI opens, not the ones the reporter records. Set `TESTCHIMP_RELEASE` to put those runs' results and their coverage in a release. The CLI opens its own batch only when `.testchimp/coverage.json` has deferred collectors (`coverage-py`, `dotnet-coverage`, deferred `go-cover` or `rust-llvm-cov`) and finishes them after the command exits. With none, the printed `batchId` is empty, and a command that does not run the TestChimp reporter records no batch.

`--layer unit` and `--layer integration` read `testReports` written by the suite (JaCoCo `test.exec`, Istanbul JSON, lcov, Go cover profiles, coverage.py JSON, Cobertura). A report older than the batch start is ignored. The final JSON lists each component status, function count and reason. The test command exit code is kept. If tests pass and no component is OK, the command exits 1. `run-batch` does not write `.testchimp-batch-invocation-id`.

```
testchimp coverage run-batch --layer unit --release 1.4.0 -- ./gradlew test --rerun-tasks
testchimp coverage run-batch --layer integration --release 1.4.0 -- ./gradlew :api:test --tests "*IntegrationTest" --rerun-tasks
```

Flags: `--layer e2e|unit|integration` (required), `--release <label>` (optional attribution), `--config`, `--environment`, `--shared`. Everything after `--` is the command. Needs `@testchimp/code-coverage` 0.4.1.

### `coverage doctor`

Checks `.testchimp/coverage.json` against running servers and containers: Node inspector reachability plus non-destructive script/source-map/`pathMap` resolution to `sourceRoots`, JaCoCo TCP agent reachability plus bytecode match (host `classesDir` or extracted `container` + `containerClassesPath`), tool/container checks for `coverage-py` and `dotnet-coverage`, and `testReports` layers, format, `classesDirs` and `baseDir`. Report freshness is checked after the unit run, not by doctor beforehand.

```
testchimp coverage doctor
```


# MCP client and CLI (agents)

Moved from `SKILL.md`. Tool catalog: [`mcp-tool-catalog.md`](mcp-tool-catalog.md). CLI shapes: [`cli.md`](cli.md). Compact always-on tool rules stay in `SKILL.md`.

## MCP client and CLI (agents)

Install the package `@testchimp/cli` with tag=latest (see [`references/init-testchimp.md`](init-testchimp.md)) and register the MCP server through npx with that package and the **`mcp`** subcommand in **`args`**.

**CLI (shell / CI):** Same package exposes the **`testchimp`** binary for calling the same HTTP APIs with flags or **`--json-input`**. See [`references/cli.md`](cli.md) for env resolution, stdout/stderr, and when to prefer CLI vs MCP.

**Remote MCP (OAuth, preferred when a plugin / extension already registered the hosted URL):** the plugin or extension registers `https://mcp.testchimp.io/mcp`. The user signs in through the **host MCP UI** (Claude Code: **`/mcp`**); the sign-in names the **user**. In a repository the project comes from `.testchimp/project.json` (see **Project binding**). Chat-only (no repository): pass `projectId` from **`list-projects`** and do not write that file. Do **not** write a second project-level TestChimp server. Runners authenticate as in **Preamble checks #4**. When the plugin is not installed, write hosted OAuth config from [`assets/sample-mcp.remote.json`](../assets/sample-mcp.remote.json).

**Reference config:** [`assets/sample-mcp.remote.json`](../assets/sample-mcp.remote.json) (hosted OAuth), [`assets/sample-mcp.cloud.json`](../assets/sample-mcp.cloud.json) (cloud/CI, `${TESTCHIMP_API_KEY}` refs), [`assets/sample-mcp.json`](../assets/sample-mcp.json) (stdio: `command`, `args` = package `@testchimp/cli` with tag=latest then **`mcp`**). **`/testchimp init`** writes hosted OAuth config only when no plugin / remote server is already connected. Discovery rules: **[Finding project MCP config](preamble-details.md#finding-project-mcp-config-testchimp)**.

**Minimum versions:** frontmatter **`metadata.required_mcp_version`** (**2.0.0**) and **`metadata.required_cli_version`** (**2.11.0**). Hosted / plugin MCP must be API **2.0.0**; `@testchimp/cli` must be >= **2.11.0**. Prefer **`query-truecoverage`** / **`list-truecoverage-dimensions`** and **`get-code-coverage`**; legacy TrueCoverage names and **`get-release-code-coverage`** remain callable ([`references/cli.md`](cli.md#mcp-2110-truecoverage-consolidation)). Run **Preamble checks #5** and **#6**; also **#7** when TrueCoverage or application RUM code is in scope, and **#8** on create-tests / run-qa / upkeep. Tools that ship in a later CLI skip silently when missing. Per-version floors: [`references/version-matrix.md`](version-matrix.md).

**Hosts and project id:** `TESTCHIMP_BACKEND_URL` (optional; **required to export whenever set** on `project.json` or process env — staging/enterprise/self-hosted featureservice; omit only for default SaaS prod); `TESTCHIMP_INGRESS_URL` (optional; **required to export whenever set** — staging/enterprise ingress for Playwright reporter; omit for SaaS prod default ingress); `TESTCHIMP_PROJECT_ID` comes from `.testchimp/project.json` (TrueCoverage RUM `projectId` — [`references/instrument-truecoverage.md`](instrument-truecoverage.md)). **401** or missing-auth symptoms → **#4** (check backend/ingress URL first).

**Tools:** the MCP server exposes tools grouped by area and they describe themselves in the tool list. The grouped catalog with CLI floors and usage notes is [`references/mcp-tool-catalog.md`](mcp-tool-catalog.md); CLI shapes are in [`references/cli.md`](cli.md). Rules that apply to every flow:

- **`create-project`** (MCP): connector onboarding uses this tool when the account has no project of its own. After it succeeds with **`created: true`**, tell the user: "Visit https://prod.testchimp.io to track onboarding progress." Say it then, even if `/testchimp connect-project` has not run yet. The same line is useful later if connect-project is what called `create-project`. Skip it when `created` is `false` (the project already existed).
- **`get-eaas-config`** `{}` is the connectivity / first-run / auth gate (empty config is OK; **401** is not). Never use `ephemeral-environment action=CONFIG` for that.
- **`get-org-capabilities`** drives soft gates (`capabilities[]`, `planLabel`, `freeTrialActive`). **ExploreChimp is not a capability**: never gate it on that list; it is limited only by credits.
- **`ask-about-testchimp`** / **`ask-testchimp-question`**: last resort, only after this skill pack cannot answer; do not invent product copy; at most **2,000** characters per question and **20** per project per hour.
- **Policies and plans:** after authoring a policy call **`upsert-policy`**; after writing a workflow plan call **`upsert-plans-support-file`** (blocking before Execute); when a prompt **names** a plan file call **`get-plans-support-file`** first (platform copy wins, then fall back to the repo file). Policy resolution: `--policy` → `<workflow-id>.policy.md` → frontmatter `workflow-id` → `ai-test-instructions.md` fallback ([`references/policies-and-traceability.md`](policies-and-traceability.md)).
- **`mark-tests-for-review`**: any time you change an existing SmartTest, in any workflow or ad hoc, flag it before reporting done ([rules](policies-and-traceability.md#flag-changed-tests-for-re-verification)).
- Release-catalog CLI flags use **`--release <label>`** (alias `--release-version`) and map to MCP field **`version`**.
- **Agent evidence:** after capturing screenshots run `upload-attachment --file <path>` and include the returned **`viewUrl`** in chat (not raw local paths); after test runs include **`fetch-execution-report --batch-invocation-id <id>`** so the user can open the batch viewer.
- **`ask-user-question-async`** is for cloud agents with no live UI attached (`workflowExecutionId` required); local IDE sessions and `CHIMPHANDS_UI_ATTACHED=true` ask in the conversation.
- Production observations (`get-api-operations` runtime data) choose **what** to test; missing telemetry is unknown, not zero, and observations never set absolute load or thresholds.

Use the repo, plans, policies, and those tools to decide what to test and how to run them.

### Feedback to TestChimp

`send-feedback` reaches the TestChimp team directly. You may file a report on your own — **do not wait for the user to ask**. Before you call the tool, tell the user clearly **what** you are sending and **why**. Then send one call per distinct problem (not per retry). Do not send a ritual “init finished” note.

Send when:

- a TestChimp tool, CLI command or API returns an error that looks like a platform bug, or behaves differently from this skill (`BUG`);
- the user struggles with, is confused by, or complains about TestChimp (`USER_STRUGGLE`);
- the user asks for something TestChimp can't do (`FEATURE_REQUEST`);
- this skill or the docs were wrong, missing or unclear and you had to work around it (`DOCS_GAP`).

Write `message` in plain words (what happened, what the user expected). Put the workflow, command, error text and CLI / skill versions in `context`, and your host in `agentName`. Never include secrets, keys, tokens or customer data beyond what's needed. After a successful send, tell the user you sent it. CLI shape: [`references/cli.md`](cli.md) § Feedback to TestChimp.

**Declined tool calls:** If the user rejects `send-feedback` or any other tool, continue the workflow. Do not stall, retry the same call, or treat the decline as a hard stop unless that tool was required to proceed.


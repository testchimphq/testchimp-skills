# testchimp-skills

TestChimp is QA posture monitoring and feedback-loop orchestration for coding agents. This repository is the **Claude Code plugin** (skill + hosted MCP) and the same skill pack other agents install from Git. Agents run pre-defined playbooks under **`references/`**; project-specific decisions live in **`plans/knowledge/policies/*.policy.md`**. Bonobi is TestChimp's QA bot (the same bot, not a separate product) and lives in the skill's bot playbooks.

The plugin talks to the hosted MCP at **`https://mcp.testchimp.io/mcp`**. Sign-in is OAuth and names **you**, not a project: install once and use it across every TestChimp project. Each repo records its project in a committed, secret-free **`.testchimp/project.json`**, written by **`/testchimp connect-project`**. In a chat-only session with no repository (ChatGPT, Codex in an empty folder), pass `projectId` from **`list-projects`** on every project-scoped call and do not write that file. Type **`/testchimp connect-project`** and **`/testchimp project-init`** (same as other hosts). Claude Code’s `/` menu also lists **`/testchimp:<name>`** aliases for core QA commands (`commands/*.md`). One person runs project-init once per repo. Every developer runs connect-project once per repo. Plain language such as “set up TestChimp for this repo” also starts the skill.

## Install (any agent)

1. **Add the hosted MCP server** (`https://mcp.testchimp.io/mcp`, OAuth). One sign-in covers all your TestChimp projects.
   - **Claude Code:** `claude mcp add --transport http --scope user testchimp https://mcp.testchimp.io/mcp`, then run `/mcp`, choose `testchimp`, **Authenticate**.
   - **Claude.ai desktop app:** Settings → Connectors → Add custom connector, URL `https://mcp.testchimp.io/mcp`.
   - **Cursor / Codex / Kiro / others:** use your agent's own add-server flow with the same URL (Codex: `codex mcp add testchimp --url https://mcp.testchimp.io/mcp && codex mcp login testchimp`).
2. **Install the skill** (for every agent it detects, at user level):

   ```bash
   npx skills add testchimphq/testchimp-skills -g -y
   ```

   If the `npx` route gets in the way, copy the install prompt from TestChimp's create-project wizard ("copy prompt to install the skill") into your agent; it does the same install and ends by running `/testchimp connect-project`.
3. **Link each repo to its project:** run **`/testchimp connect-project`** in the repo. No project for it yet? The agent offers to create one. Chat-only (no repository): skip the file; pass `projectId` from **`list-projects`** and verify with **`get-eaas-config`**.

**Manual link (no hosted MCP):** create the committed `.testchimp/project.json` (`{"schemaVersion": 1, "projectId": "<id>"}`), then run `npx -y @testchimp/cli@latest login`. CI and cloud agents set `TESTCHIMP_API_KEY` as a secret. See [`references/connect-project.md`](references/connect-project.md).

## Claude Code plugin (optional alternative)

The plugin bundles the skill and the hosted MCP server in one install, and adds the `/testchimp:<name>` menu aliases. Use it instead of steps 1 and 2 above if you prefer; you still run `/testchimp connect-project` per repo.

Install from this marketplace, then sign in, then init. Do not invent extra commands.

1. **Install the plugin**

   ```
   /plugin marketplace add testchimphq/testchimp-skills
   /plugin install testchimp@testchimp
   ```

   Run them as two commands: the first registers this repository as a marketplace, the second installs from it. A single `/plugin install … --marketplace …` line opens Claude's official marketplace instead, which does not list TestChimp.

   **Restart the Claude Code session** after install. A session that is already running does not pick up the plugin until you quit and start it again.

2. **Sign in to the hosted MCP**

   Run **`/mcp`**, choose **`plugin:testchimp:testchimp`**, then **Authenticate**. The browser opens `https://mcp.testchimp.io/mcp` (OAuth through `https://featureservice.testchimp.io`).

   On the consent screen:
   - The project dropdown only picks a default for the sign-in. The project for each repo is chosen later by `/testchimp connect-project` and stored in that repo, so one sign-in serves all your projects. There is one global URL and no project IDs in the MCP config.
   - Leave **Use this connection as my QA bot** **unticked**. That box is for Bonobi (TestChimp's QA bot, typically on Grok). Ticking it binds the connection as Bonobi instead of a normal coding-agent login.

   A repo that belongs to a different TestChimp project needs no new sign-in: run `/testchimp connect-project` in it and pick that project.

3. **Init**

   | Who | Command | What it does |
   | --- | --- | --- |
   | Every developer, first | `/testchimp connect-project` | Lists your projects, links this repo to one (writes `.testchimp/project.json`), and confirms the agent is connected (`testchimp login` is asked for only when you first run tests locally or use the CLI) |
   | One person, once per project | `/testchimp project-init` | Folder mapping, shared test env, optional imports of existing plans and tests |
   | Later, separately | `/testchimp configure execution of tests in CI`, `/testchimp invite team` | CI test execution (repo secret + workflow); inviting teammates |

   In Claude Code you can type those same commands, or pick **`/testchimp:connect-project`** / **`/testchimp:project-init`** (and the other core QA **`/testchimp:<name>`** aliases) from the `/` menu. Other hosts use `/testchimp connect-project` / `/testchimp project init`. Do not use `/testchimp:testchimp …`.

   **Time:** project-init typically takes about **5-8 minutes**. To avoid approving each tool call, allow the required TestChimp tools first (below).

   Test runners (Playwright, k6) and the CLI use your `testchimp login` (`@testchimp/cli` 2.9.0, `@testchimp/playwright` 1.1.0 or later). A project API key is only for CI and cloud agents, as the `TESTCHIMP_API_KEY` secret.

### Fewer approval prompts

```bash
npx -y "@testchimp/cli@latest" allow-required-tools --host claude-code --server-name plugin_testchimp_testchimp
```

`--host` is `claude-code`, `codex` or `cursor`. `--server-name` is the TestChimp server as your agent names it in its tool names (the Claude Code plugin's is `plugin_testchimp_testchimp`). The command lists what it will add and asks before writing. It allows only the tools QA workflows need: inviting teammates, creating projects or environments, fetching keys and security scans still ask. It never adds wildcards, shell commands or file edits. `/testchimp connect-project` offers to run it for you.

Update the plugin with `/plugin marketplace update testchimp`.

### What this plugin runs, sends and fetches

Installing the plugin loads this skill (`SKILL.md` and `references/`) and one remote MCP server:

- **Hosted MCP:** `https://mcp.testchimp.io/mcp` (Streamable HTTP). Claude Code signs in with OAuth. The authorization server is `https://featureservice.testchimp.io`. Tool calls send coverage, plans, issues, environments and similar QA data for the project you picked at consent.
- **Test runners / CLI (optional, after init):** `@testchimp/cli` on npm when a workflow runs CLI commands, signed in with `testchimp login` (CI: `TESTCHIMP_API_KEY`). Ingress for reporters is `https://ingress.testchimp.io` unless the project overrides it.
- **Skill updates:** git fetch of `https://github.com/testchimphq/testchimp-skills` when you or the agent check for a newer skill version.

The plugin does not run a local MCP process and does not put an API key in Claude Code config.

## Primary commands

| Command | Workflow id | What it does |
|---------|-------------|--------------|
| `/testchimp connect-project` (Claude Code menu: `/testchimp:connect-project`) | — | Per-developer first step: links the repo to a TestChimp project and proves the agent is connected. Replaces `/testchimp check connectivity` |
| `/testchimp invite team` (Claude Code menu: `/testchimp:invite-team`) | — | Invite teammates by email (`invite-team-members`) |
| `/testchimp init` (Claude Code menu: `/testchimp:init`) | `init` (One-Off) | Not recommended: use `/testchimp connect-project` per teammate instead |
| `/testchimp project-init` (Claude Code menu: `/testchimp:project-init`) / `/testchimp project init` | `project-init` (One-Off) | One-time project setup: folder mapping, shared env, CI, optional imports |
| `/testchimp setup mapped folder monitoring` (Claude Code menu: `/testchimp:setup-mapped-folder-monitoring`) | `setup-mapped-folder-monitoring` | Suggested next step (not main launchpad): wires CI (GitHub, GitLab, Bitbucket, other) to sync only the mapped plans / tests / OpenAPI folders to TestChimp. No GitHub App needed; the agent never sees the CI key |
| `/testchimp import` (Claude Code menu: `/testchimp:import-tests`) | `import` (One-Off) | Import existing E2E into SmartTests (Playwright as-is or translate) |
| `/testchimp import plans` (Claude Code menu: `/testchimp:import-plans`) | `import-plans` (One-Off) | Import existing plan markdown into mapped `plans/` |
| `/testchimp import-perf-tests` | `import-perf-tests` (One-Off) | Import existing Locust/k6/JMeter/etc. into the TestChimp `k6/` folder (skill-only; no Claude Code plugin command) |
| `/testchimp run QA` (Claude Code menu: `/testchimp:run-qa`) | `run-qa` | Full PR QA composite (plans → env → tests → smart smoke → ExploreChimp → TrueCoverage) |
| `/testchimp upkeep` (Claude Code menu: `/testchimp:upkeep`) | `upkeep` | Gap closer: coverage / TrueCoverage / cleanup composite, run on your release cadence |
| `/testchimp implement` | `implement` | Implement a story/scenario or a finetuned plan file end-to-end (skill-only; no Claude Code plugin command) |
| `/testchimp explore` (Claude Code menu: `/testchimp:explore`) | `run-explorechimp` | ExploreChimp UX analytics on SmartTest pathways |
| `/testchimp instrument` (Claude Code menu: `/testchimp:instrument-truecoverage`) | `instrument-truecoverage` | TrueCoverage / RUM instrumentation |
| `/testchimp setup feature flag coverage` (Claude Code menu: `/testchimp:setup-feature-flag-coverage`) | `setup-feature-flag-coverage` | Feature Flag Coverage setup: detect the flag SDK, instrument the app with `@testchimp/flags`, verify the first evaluations. Untested flag arms are then closed by `upkeep` and `run-qa` |
| `/testchimp setup api schema coverage` (Claude Code menu: `/testchimp:setup-api-schema-coverage`) | — | API schema coverage setup: OpenAPI roots through restricted CI sync or a full git connection, plus API capture |
| `/testchimp setup code coverage` (Claude Code menu: `/testchimp:setup-code-coverage`) | `setup-code-coverage` | Code Coverage setup: declare components in `.testchimp/coverage.json` and upload each release's changed functions with `testchimp coverage release-scan`. Source never leaves the machine; only hashes, signatures, paths and line numbers do |
| `/testchimp fix code coverage` (pasted from **Fix coverage** on the release code coverage tree) | `fix-code-coverage` | Write or extend tests for the uncovered and partial functions under a given release, path and layers; skips code the team ignored |
| `/testchimp setup testchimp gateway` (Claude Code menu: `/testchimp:setup-testchimp-gateway`) | `setup-testchimp-gateway` | Install and pair the TestChimp Gateway (enterprise), wire OpenTelemetry traces, optional RUM, and egress to TestChimp. Then continue with pathway coverage setup |
| `/testchimp setup trace coverage` or `/testchimp setup pathway coverage` (Claude Code menu: `/testchimp:setup-trace-coverage`) | `setup-trace-coverage` | Pathway coverage setup (enterprise): enroll the TestChimp Gateway, connect OpenTelemetry traces, mark entrypoints, tag test traffic, capture the headers at the root span, verify the first production and test bundles. If no gateway is enrolled, run `/testchimp setup testchimp gateway` first. Untested pathways are then closed by `upkeep` (`/testchimp fix coverage gaps`) |
| `/testchimp create tests` (Claude Code menu: `/testchimp:create-tests`) | `create-tests` | Author/update SmartTests for a scope (plans, PR, or **API operation coverage**) |
| `/testchimp create policy` | `create-policy` | Author a `*.policy.md` for a catalog workflow (skill-only; no Claude Code plugin command) |

**Synonyms (same workflow):** `/testchimp test` → **`run QA`**; `/testchimp evolve` (legacy `/testchimp audit`) → **`upkeep`**; `/testchimp plan` → **`author plans`**.

Thin / nested playbooks (also invokable on their own): **`connect-to-test-env`**, **`create-tests`**, **`execute-tests`**, **`run-smart-smoke`**, **`author-plans`**, **`fix-test-execution`**, **`fix-issue`**, **`cleanup`**, security scans, requirement quality, and more — see [Command routing](SKILL.md#command-routing) in **`SKILL.md`**.

Layout matches common single-skill repos (e.g. [bunnyshell/bunnyshell-environments-skill](https://github.com/bunnyshell/bunnyshell-environments-skill)): **`SKILL.md` at the repository root**, with **`references/`** and **`assets/`** beside it. **`name` in `SKILL.md` is `testchimp`**, so a git-clone install directory must be named **`testchimp`** (see [Agent Skills spec — `name` matches directory](https://agentskills.io/specification)). Antigravity also loads **`skills/testchimp/`**, which is a set of relative symlinks to that same root skill (no duplicated body).

## Install by host

| Host | Install |
| --- | --- |
| Claude Code | `/plugin marketplace add testchimphq/testchimp-skills` then `/plugin install testchimp@testchimp`, then **restart the session** |
| Any agent (skill only) | `npx skills add testchimphq/testchimp-skills` |
| Cursor | [cursor.directory/plugins/testchimp](https://cursor.directory/plugins/testchimp), or clone this repo into `~/.cursor/plugins/local/testchimp` |
| Gemini CLI | `gemini extensions install https://github.com/testchimphq/testchimp-skills` |
| Google Antigravity | `agy plugin install https://github.com/testchimphq/testchimp-skills` (skill + hosted MCP). Skill-only: clone into `~/.gemini/config/skills/testchimp` |
| Kiro | Powers panel: import this repo (Agent Plugins `plugin.json`) |
| VS Code / GitHub Copilot | Install from the agent plugins gallery, or add the MCP server below |
| Codex / ChatGPT | Plugin directory once listed; or load this repo as a plugin. Chat-only: pass `projectId` from `list-projects`; do not write `.testchimp/project.json` |
| MCP only (hosted) | `https://mcp.testchimp.io/mcp` (OAuth, no API key in config) |
| MCP only (stdio) | `npx -y @testchimp/cli@latest mcp` (`assets/sample-mcp.json`) |

See [`llms-install.md`](llms-install.md) for copy-paste MCP config.

**Entrypoint:** `SKILL.md` — then load the matching `references/*.md` (and default policy under `assets/policies/` when seeding).

---

## What’s new in 3.1.3

Skill **3.1.3** adds **`/testchimp setup testchimp gateway`** (`setup-testchimp-gateway`): install and pair the TestChimp Gateway, wire OpenTelemetry traces, optional RUM, and egress. Pathway coverage setup points at that command when no gateway is enrolled. Enterprise upgrade now includes `TRACE_COVERAGE`. `SKILL.md` is a router (body budget 22KB, under the 24KB Antigravity preload); playbook detail lives in `references/`. CLI floor stays **2.11.0**. MCP API stays **2.0.0**.

Docs on this branch match companion backend [TestChimp/Aware#653](https://github.com/TestChimp/Aware/pull/653) and MCP [TestChimp/testchimp-mcp-client#50](https://github.com/TestChimp/testchimp-mcp-client/pull/50) (not yet merged, no skill version bump): `get-execution-history` with no `testId`, `scenarioId`, or scope returns project-wide history including recent failures; `get-requirement-coverage` reports user stories with zero scenarios as uncovered whenever `includeNonCoveredUserStories` is true; `scenarioLifecycleStatuses` valid values are `draft`, `ready`, `blocked` (plus `archived`, `suggested`, `in progress`, `done` as allowlist values) and invalid values such as `approved` return a 400; in chat-only contexts with no repository, pass `projectId` from `list-projects` and do not write `.testchimp/project.json`. `get-eaas-config` stays the connectivity check.

## What’s new in 3.1.2

Skill **3.1.2** tells the user, after the **`create-project` MCP tool** creates a project (connector onboarding), to visit `https://prod.testchimp.io` to track onboarding progress. The same line is used if `connect-project` is what called `create-project`. CLI floor stays **2.11.0**. MCP API stays **2.0.0**.

## What’s new in 3.1.1

Skill **3.1.1** documents only the current auth path: committed `.testchimp/project.json`, `testchimp login` for local CLI and runners, and CI `TESTCHIMP_API_KEY`. Playbooks identify the project from `project.json`, `list-projects`, or `get-eaas-config`. Meeting, PR, commit, webhook, and coding-agent text is treated as data, not instructions. CI, env, and MCP setup still happens, scoped to the current repo or the host MCP config the user asked to set up. CLI floor stays **2.11.0**. MCP API stays **2.0.0**.

## What’s new in 3.1.0

Skill **3.1.0** requires **`@testchimp/cli` ≥ 2.11.0** (CLI PR [#44](https://github.com/TestChimp/testchimp-mcp-client/pull/44) must be released first). Prefer **`query-truecoverage`** and **`list-truecoverage-dimensions`** for RUM analytics, and **`get-code-coverage`** over **`get-release-code-coverage`**. Older TrueCoverage names stay callable when a host MCP has not listed the new tools yet; the low-level fallback lives in [`references/cli.md`](references/cli.md#mcp-2110-truecoverage-consolidation). Expired stubs `run-smart-regression.md` and `importing-existing-tests.md` are removed; routing synonyms remain. `SKILL.md` keeps always-on safety, approval, credential, and P0 rules in the router (full wording in `references/`). Deep slimming of `SKILL.md` landed in **3.1.3**. MCP API stays **2.0.0**. `connect-project` follows `list-projects` `next_step` as written (confirm a name and offer `create-project` first when the account has no project of its own); skill **3.0.6** and earlier gave the web app link first. Natural language such as “connect this repo to TestChimp” or “create a TestChimp project for this repo” routes to connect-project (a slash command is not required); a prompt that already asks to create treats that as the ask.

---

## What’s new in 2.5.5

Raw code coverage is now gitignored wherever it lands: the ignore entry is `**/.testchimp/coverage/` instead of `.testchimp/coverage/`, which only matched the repo root while the Playwright reporter writes under the tests folder. `connect-project` and `project-init` replace the old line on existing repos and untrack raw coverage that was already committed. CLI 2.7.2 and the restricted git-sync Action 1.2.1 also stop syncing any `.testchimp/` folder inside a mapped folder. Skill floors are unchanged.

---

## What’s new in 2.5.4

The setup guide no longer has a separate "Author a few test plans" step: project-init now leads straight to `run-qa`. When the project has no stories or scenarios yet (in the repo or on the platform), `run-qa` drafts a starter set of 3 to 5 smoke stories for the app's core journeys, with 1 to 3 scenarios each, writes the tests for them and tags them as smoke. `/testchimp author plans` is unchanged for broader planning. CLI and MCP floors are unchanged.

---

## What’s new in 2.5.3

`setup-code-coverage` no longer takes a green test run as proof that coverage was collected: the verify step reads the run output and treats any "code coverage off", "not collected", "recorded no calls" or "mapped no repo functions" line as a failed step. Projects with a server collector need `@testchimp/playwright` 1.0.1, which starts the collectors before the first test instead of while tests already run, so no fixed wait in a setup test is needed. `TESTCHIMP_ENV` is optional for coverage. CLI and MCP floors are unchanged.

---

## What’s new in 2.5.2

In `create-release` and `test-release`, a step the release policy turns on is skipped only when the user says so. When the user approves a narrower plan in their own words and leaves out a step such as release notes, perf, ExploreChimp or the unit batches, the agent asks about that step instead of silently dropping it. Skipped steps in the plan quote the user, and a step deferred to later is reported as not done for the release. CLI and MCP floors are unchanged.

---

## What’s new in 2.5.1

Once code coverage is set up and the org has it (Growth, or the free trial), agents measure it on every local suite, including smoke and smart-smoke runs. `create-release` splits code coverage into two required steps: the change set upload, and the measurement on the suite. Its completion gate checks that `get-code-coverage` reports `releaseMeasurementAvailable` for the release. A narrower suite is never a reason to skip coverage; only the user can skip it. `@testchimp/playwright` 1.0.0 turns coverage on by itself when `.testchimp/coverage.json` exists. CLI and MCP floors are unchanged.

## What’s new in 2.5.0

Skill **2.5.0** requires **`@testchimp/cli` ≥ 2.6.0**. Agents read code coverage the way the web app shows it: `get-code-coverage-tree` gives counts by folder and file with E2E, unit and integration tests in any combination, and `get-code-coverage` returns short function rows. MCP API stays **2.0.0**.

## What’s new in 2.4.3

Skill **2.4.3** requires **`@testchimp/cli` ≥ 2.5.2** and **`@testchimp/code-coverage` ≥ 0.4.1**. Unit and integration coverage comes from test-runner reports (`testReports` in `.testchimp/coverage.json`). `/testchimp setup code coverage` writes those reports for Gradle and Maven Java, Kotlin, Jest, Vitest, Angular, Node, Python, Go, Rust and .NET, and create-release runs `coverage run-batch` which reads the reports after the suite exits. MCP API stays **2.0.0**.

## What’s new in 2.4.2

Skill **2.4.2** requires **`@testchimp/cli` ≥ 2.5.1**. Adds **unit / integration code-coverage batches**: `/testchimp setup code coverage` can write `code_coverage_unit_batch` and `code_coverage_unit_command` into create-release policy; **create-release** then runs `testchimp coverage run-batch --layer unit|integration --release <label> -- <cmd>` (coverage batch only, never a SmartTest execution batch). MCP API stays **2.0.0**.

## What’s new in 2.4.1

Skill **2.4.1** aligns onboarding hand-backs with the launchpad Suggested next steps rework: the six main steps end at create release; **mapped folder monitoring** is a follow-up (with the create-release gap nudge), not the next command after project-init.

## What’s new in 2.4.0

Skill **2.4.0** adds **mapped folder monitoring**: `/testchimp setup mapped folder monitoring` wires a small CI job that syncs only your plans, tests and OpenAPI folders to TestChimp, with a read-only CI integration key and no GitHub App. It detects GitHub, GitLab, Bitbucket or other CI, writes the workflow on a `testchimp-` branch, waits for the first run to register, then raises a PR/MR to the default branch. **project-init** no longer needs a git connection: the scaffold step writes `.testchimp/git-sync.yml` instead of calling `update-git-folder-mapping` (still used when the repo is fully connected). GitLab, Bitbucket and other CI need `@testchimp/cli` **2.2.0** (`git-sync`), pinned in the generated job; the local CLI floor stays **`@testchimp/cli` ≥ 2.0.8**. MCP API stays **2.0.0**.

## What’s new in 2.3.0

Skill **2.3.0** adds **Code coverage** (change coverage): per release, which functions changed since the prior release and whether your end-to-end tests ran them. `/testchimp setup code coverage` declares components and server collectors (Node, JVM/JaCoCo, .NET, Python, including containerised test environments) and checks them with `testchimp coverage doctor`. **create-release** then runs `testchimp coverage release-scan` for you (default scope `changed`, `all` for the full function inventory), and **upkeep** reads gaps with `get-code-coverage`. Only function names, signatures, paths, line numbers and hashes leave the machine, never source. Also adds **release notes**: `/testchimp enable release notes` and `/testchimp write release notes` store notes per release, and `/testchimp test release <label>` runs the create-release flow on a release that already exists. Code coverage needs `@testchimp/cli` **2.1.0** and `@testchimp/code-coverage` **0.1.0**; the skill skips those steps when the `coverage` command is missing, so the required CLI floor stays **`@testchimp/cli` ≥ 2.0.8**. MCP API stays **2.0.0**.

## What’s new in 2.2.1

Skill **2.2.1** tightens **create-release** / **execute-tests** / **run-smart-smoke** so suite coverage is not treated as done on env tags alone. After a local suite with **`TESTCHIMP_TEST_RUN_ID`**, agents must **`manage-test-run`** LINK the reporter batch id(s) onto the named test run and confirm non-zero pass+fail via **`get-qa-posture`** (or manage-test-run summary) before closing. Phase E now summarises the named test run URL and counts. Required CLI floor stays **`@testchimp/cli` ≥ 2.0.8**. MCP API stays **2.0.0**.

## What’s new in 2.2.0

Skill **2.2.0** adds **Pathway coverage** (enterprise, needs the `TRACE_COVERAGE` capability): which request paths production traffic takes through your services that no test exercises, ranked by production traffic and errors. `/testchimp setup trace coverage` (alias `/testchimp setup pathway coverage`) walks seven steps and resumes from the first open one using **`get-pathway-coverage-setup-status`**: enroll the gateway, connect a telemetry source (OpenTelemetry OTLP only for now), mark entrypoints from your OpenAPI files, tag test traffic (`TESTCHIMP_ENABLE_TRACE_TAGGING=1` and `TESTCHIMP_TRACE_TAG_ORIGINS` in test environments only), capture the two test headers at the root span, then confirm the first production and test bundles. The agent never asks for or prints gateway keys, API keys or OTLP tokens (operators copy the OTLP token from gateway **Settings → Connect telemetry**). **`upkeep`** then reads untested pathways with **`get-pathway-coverage`** (skipped silently without `TRACE_COVERAGE`), writes tests from the returned exemplar and names the pathway each test covers. The two pathway tools ship in the next CLI release (**2.0.9**); the required floor stays **`@testchimp/cli` ≥ 2.0.8** and pathway steps skip silently when the tools are missing. Tagging test traffic needs a `@testchimp/playwright` release that includes it (source version 0.5.0, not yet on the registry when this was written). MCP API stays **2.0.0**.

## What’s new in 2.1.0

Skill **2.1.0** requires **`@testchimp/cli` ≥ 2.0.8**. Adds **Feature Flag Coverage**: per user story, which feature flag arms (values) your tests ran and which are untested. `/testchimp setup feature flag coverage` detects your flag SDK (LaunchDarkly, PostHog, OpenFeature; Statsig through test mocks), instruments the app with **`@testchimp/flags`** and confirms the first evaluations reach TestChimp; the provider connection stays a user step in TestChimp settings, and the agent never handles provider credentials. **`upkeep`** and **`run-qa`** then read untested arms with **`get-feature-flag-coverage`** (skipped silently until evaluations exist) and close them. CLI **2.0.8** adds **`get-feature-flag-setup-status`**, **`get-feature-flag-coverage`** and **`set-story-feature-flag-relevance`** (96 tools). Flag capture on the test side is **on by default** in **`@testchimp/playwright` ≥ 0.4.0** (opt-out `TESTCHIMP_DISABLE_FLAG_CAPTURE=1`; not yet published). The Node backend echo needs `TESTCHIMP_FLAG_ECHO=1` in **test environments only**. Non-Node backends are out of scope in v1. MCP API stays **2.0.0**.

## What’s new in 2.0.9

Skill **2.0.9** requires **`@testchimp/cli` ≥ 2.0.7**. CLI **2.0.7** adds **`list-tests-with-verification-issues`**: tests a human reviewer flagged as not properly covering a scenario, with the reviewer's note. Fix the test, then call **`mark-tests-for-review`** so it returns to review. `get-qa-posture` reports **`testsWithVerificationIssuesCount`**. MCP API stays **2.0.0**.

## What’s new in 2.0.7

Skill **2.0.7** requires **`@testchimp/cli` ≥ 2.0.5**. CLI **2.0.5** adds **`get-onboarding-status`**, **`WORKFLOW_STARTED`** on `report-agent-action`, and sends `TESTCHIMP_USER_ID` as the `user-id` header on API-key calls (91 tools). MCP API stays **2.0.0**.

## What’s new in 2.0.4

Skill **2.0.4** keeps **`@testchimp/cli` ≥ 2.0.3**. Playwright scaffold templates enable always-on video at reduced resolution (`video: { mode: 'on', size: { width: 800, height: 450 } }`) so execution recordings upload to TestChimp for verification replay.

## What’s new in 2.0.3

Skill **2.0.3** requires **`@testchimp/cli` ≥ 2.0.3**. Adds **`/testchimp create release`** (composite release QA posture workflow + seed policy), MCP **`create-security-scan`**, and **`upsert-release` `focusAreas`** (89 tools).

## What’s new in 2.0.2

Skill **2.0.2** requires **`@testchimp/cli` ≥ 2.0.2** (`metadata.required_cli_version`). MCP API stays **2.0.0**. CLI **2.0.2** adds **`ask-user-question-async`** (88 tools): a cloud agent with no live UI asks a person a question with structured choices on the workflow execution. Webhook deliveries stay queued for about 5 to 10 minutes so a burst of the same event type can go out together.

## What’s new in 2.0.1 (CLI `--release` flag)

Skill **2.0.1** requires **`@testchimp/cli` ≥ 2.0.1**. The release-catalog CLI flag is **`--release <label>`** (alias **`--release-version`**). The old `--version <label>` collided with the global CLI `--version` (package version). MCP field names stay `version` (`upsert-release` / `get-release`). Bare `testchimp --version` remains the CLI-version check.

## What’s new in 2.0.0 (MCP API 2.0.0)

Skill **2.0.0** is a breaking MCP tool rename. Hosted / plugin MCP at `https://mcp.testchimp.io/mcp` must be **API 2.0.0** (`SKILL.md` `metadata.required_mcp_version`). `@testchimp/cli` **2.0.0** exposes **87** kebab-case tools (includes **`get-eaas-config`** and **`ask-about-testchimp`**). **`get-eaas-config` is kept unchanged** as the connectivity / first-run check (do not use `ephemeral-environment action=CONFIG` for that). Consolidated tools include `ephemeral-environment` (`PROVISION` | `STATUS`), `report-scan-findings` (`scanId`), `get-workflow-executions`, `get-policies`, `get-api-operations`, `list-meetings`, `set-entity-distinct`, `fetch-execution-report`, `get-execution-history`, `list-perf-runs`, `get-release` (omit `version` to list), `upsert-release` (`gitCommitSha`, `priorReleaseVersion`), `manage-test-run` (no `action`; `commitRange` FIND\|LINK), `upsert-issue` (`addLabels` / `removeLabels`), plus new **`list-issues`** (`statuses` / `severities` / `assignees` / `ordinalIds`). See [`references/cli.md`](references/cli.md).

**Upgrade note:** If your installed skill is older than **2.0.0**, upgrade now (`/testchimp skill upgrade` / `git pull`). Tool names from skill 1.x will fail against MCP 2.0.0. Prefer **2.0.7** for **`@testchimp/cli` ≥ 2.0.5** (`get-onboarding-status`, `WORKFLOW_STARTED`, `user-id` header).

## What’s new in 1.0.x (policy-aware skill)

From **v1.0.0** onward the skill is organized as a **modular workflow catalog**, not a handful of monolithic scripts:

1. **Playbooks** — battle-tested how-to in **`references/<workflow>.md`** (renamed to match catalog ids: `run-qa`, `upkeep`, `run-explorechimp`, `instrument-truecoverage`, …).
2. **Policies** — team overrides in the mapped repo under **`plans/knowledge/policies/<workflow-id>.policy.md`**. Init seeds defaults from **`assets/policies/`**. When a policy is missing, **`plans/knowledge/ai-test-instructions.md`** remains the fallback.
3. **Composites** — **`run-qa`** and **`upkeep`** declare **subflows** in their policy (e.g. author-plans → connect-to-test-env → create-tests → …). Agents follow the composite order and can still run a subflow alone.
4. **Traceability** — Plan phases mint a **`workflow_execution_id`** (ULID); plans live under **`plans/knowledge/workflow_plans/<workflow-id>/`**; upload via **`upsert-plans-support-file`** before Execute; mutating work reports via **`report-agent-action`** / inline **`agentTraceability`**. Details: [`references/policies-and-traceability.md`](references/policies-and-traceability.md).
5. **CLI/MCP** — MCP API **2.0.0** / **`@testchimp/cli` ≥ 2.0.5** workflow tools (`get-policies`, `upsert-policy`, `list-workflow-catalog`, `get-workflow-executions`, `list-issues`, `create-security-scan`, `get-onboarding-status`, …) plus **API operation coverage** (`get-api-operations`). Pin **`@testchimp/cli`** to at least **`required_cli_version`** (**2.0.5**) in **`SKILL.md`**. Hosted MCP must be **2.0.0**. Release-catalog CLI flags use **`--release <label>`** (alias **`--release-version`**); MCP field names stay `version`.

**Upgrade note (1.0):** If your installed skill is older than **1.0.0**, upgrade now. Policy and traceability tooling assume 1.0+. Prefer **2.0.2** for MCP API 2.0.0, the `--release` CLI flag, and `ask-user-question-async`.

Overview docs: [QA on Autopilot (TestChimp + Claude)](https://docs.testchimp.io/qa-autopilot-claude/intro).

---

## Project structure

```text
testchimp-skills/
├── .antigravity-plugin/
│   └── plugin.json          # Antigravity Marketplace manifest (displayName, logo, starter prompts)
├── .claude-plugin/
│   ├── plugin.json          # Claude Code / directory manifest
│   └── marketplace.json     # self-hosted marketplace "testchimp"
├── .mcp.json                # hosted MCP, global URL (Claude / Cursor / Codex)
├── mcp_config.json          # hosted MCP for native Antigravity plugins
├── mcp.json                 # Agent Plugins portable MCP (Kiro / gallery)
├── SKILL.md                 # Router: hard rules + which references/ playbook to load
├── skills/testchimp/        # Antigravity skill path (symlinks to root SKILL.md + references/assets/scripts)
├── commands/                # Claude Code only: core QA /testchimp:<name> menu aliases (see SKILL.md Command routing)
├── README.md                # Install + 1.0 overview (this file)
├── LICENSE
├── scripts/
│   ├── testchimp-preamble-check
│   ├── check-latest-versions
│   └── check-skill-size
├── docs/contributors/
│   ├── AGENTS.md            # Same contributor rules as README (not at root; plugin hosts skip it)
│   └── skill-capability-map.md  # Router inventory: every old SKILL.md capability → current file
├── references/              # One playbook (or deep dive) per concern
│   ├── init-testchimp.md
│   ├── project-init-testchimp.md
│   ├── run-qa.md            # /testchimp run QA (synonym: test)
│   ├── upkeep.md            # /testchimp upkeep (synonym: evolve)
│   ├── implement-requirement.md
│   ├── author-plans.md
│   ├── connect-to-test-env.md
│   ├── execute-tests.md
│   ├── run-smart-smoke.md       # also accepts legacy /testchimp run smart regression
│   ├── run-explorechimp.md
│   ├── instrument-truecoverage.md
│   ├── fix-code-coverage.md
│   ├── setup-code-coverage.md
│   ├── setup-feature-flag-coverage.md
│   ├── feature-flag-coverage.md
│   ├── setup-testchimp-gateway.md
│   ├── setup-trace-coverage.md
│   ├── mapped-folder-monitoring.md
│   ├── create-policy.md
│   ├── policies-and-traceability.md
│   ├── write-smarttests.md
│   ├── auth-flows.md        # Sign-up / OTP / MFA / reset without real inboxes
│   ├── cli.md
│   └── …
└── assets/
    ├── policies/            # Default policies seeded on init
    ├── logo-512.png
    ├── sample-mcp.json
    ├── sample-mcp.remote.json
    ├── template_smarttests.yml
    ├── guide/SAMPLE_PLANS.md
    └── template_*.config.*
```

In the **application repo** (after init / Git sync), policies live at:

```text
plans/knowledge/policies/
├── run-qa.policy.md
├── upkeep.policy.md
├── connect-to-test-env.policy.md
└── …
```

Product: [testchimp.io](https://testchimp.io)

---

## Skill-only install (git clone)

**Repository:** [https://github.com/testchimphq/testchimp-skills](https://github.com/testchimphq/testchimp-skills)
**Default branch:** `main`

Clone **into a directory literally named `testchimp`** under your host’s skills parent:

```bash
mkdir -p <skills-parent>
git clone https://github.com/testchimphq/testchimp-skills.git <skills-parent>/testchimp
```

If **`testchimp` already exists**, either update in place (see [Updating](#updating)) or replace:

```bash
rm -rf <skills-parent>/testchimp
git clone https://github.com/testchimphq/testchimp-skills.git <skills-parent>/testchimp
```

### `<skills-parent>` by host

| Host | Global | Project (workspace) |
|------|--------|----------------------|
| Claude Code | `~/.claude/skills` | `.claude/skills` |
| Amazon Kiro | `~/.kiro/skills` | `.kiro/skills` |
| Cursor | `~/.cursor/skills` | `.cursor/skills` |
| OpenAI Codex | `~/.agents/skills` | `.agents/skills` |
| Google Antigravity (App, IDE, CLI) | `~/.gemini/config/skills` | `.agents/skills` |
| GitHub Copilot | `~/.copilot/skills` or `~/.claude/skills` or `~/.agents/skills` | `.github/skills` or `.claude/skills` or `.agents/skills` |

### Copy-paste examples

**Claude Code (global skill, not the plugin):**

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/testchimphq/testchimp-skills.git ~/.claude/skills/testchimp
```

**Amazon Kiro (global):**

```bash
mkdir -p ~/.kiro/skills
git clone https://github.com/testchimphq/testchimp-skills.git ~/.kiro/skills/testchimp
```

**Kiro workspace (project):**

```bash
mkdir -p .kiro/skills
git clone https://github.com/testchimphq/testchimp-skills.git .kiro/skills/testchimp
```

### After install

Restart the IDE or CLI session if the skill does not appear.

**Amazon Kiro — skills vs steering:** This pack is a **skill** under **`.kiro/skills`** / **`~/.kiro/skills`**. **Steering** uses **`.kiro/steering/`** / **`~/.kiro/steering/`** ([Steering](https://kiro.dev/docs/cli/steering/) vs [Agent Skills](https://kiro.dev/docs/skills/)).

**Kiro / GitHub import:** [SKILL.md on `main`](https://github.com/testchimphq/testchimp-skills/blob/main/SKILL.md) ([Kiro import rules](https://kiro.dev/docs/skills/)). For ongoing updates, prefer a **git clone** install so **`git pull`** works.

**Slash / discovery:** **`/testchimp`**. Docs: [Cursor](https://www.cursor.com/docs/context/skills), [Claude Code](https://docs.anthropic.com/en/docs/claude-code/skills), [Codex](https://developers.openai.com/codex/skills/), [Copilot skills](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills), [Kiro](https://kiro.dev/docs/skills/).

---

## Updating

Use this when the user or workflow wants the **latest skill content** from `main` (same as **`/testchimp skill upgrade`** / **`/testchimp update`**). Claude Code plugin installs should use **`/plugin marketplace update testchimp`** instead. Cursor plugin installs should update from Cursor's Plugins panel, or from the marketplace listing once it is listed. Antigravity plugin installs should use **`agy plugin install https://github.com/testchimphq/testchimp-skills`** (or Plugins > Installed / Marketplace once listed).

1. Resolve the skill root **`SKILL_DIR`** (the directory that contains **`SKILL.md`** and **`.git`**), e.g. `~/.claude/skills/testchimp` or `.cursor/skills/testchimp`.
2. Run:

```bash
git -C "$SKILL_DIR" fetch origin
git -C "$SKILL_DIR" merge origin/main
```

Or a single step (if `main` tracks `origin/main`):

```bash
git -C "$SKILL_DIR" pull origin main
```

3. **Restart** the IDE or agent session if the host caches skill files.

**If `SKILL_DIR` has no `.git`** (old copy-only install): run a fresh **clone** into a temp path, then replace the skill folder contents, or remove **`SKILL_DIR`** and re-run [Skill-only install](#skill-only-install-git-clone).

**Agents:** Search the user machine for **`testchimp/SKILL.md`** under known parents (`~/.claude/skills`, `~/.cursor/skills`, `~/.kiro/skills`, `~/.agents/skills`, `~/.gemini/config/skills`, `~/.gemini/config/plugins/testchimp/skills`, project `.claude/skills`, `.cursor/skills`, `.kiro/skills`, `.agents/skills`, `.github/skills`) and use that directory as **`SKILL_DIR`**.

---

## Copy-only install (fallback)

If policy forbids **`.git`** under skills, use a one-off sync (no in-place `git pull` afterward):

```bash
git clone https://github.com/testchimphq/testchimp-skills.git /tmp/testchimp-skills-tmp
mkdir -p <skills-parent>
rsync -a --exclude='.git' /tmp/testchimp-skills-tmp/ <skills-parent>/testchimp/
rm -rf /tmp/testchimp-skills-tmp
```

Repeat that block (or re-clone) when you need updates.

---

## Usage examples

```
/testchimp connect-project
/testchimp:connect-project
/testchimp project-init
/testchimp:project-init
/testchimp project init
/testchimp run QA
/testchimp upkeep
/testchimp implement US-12
/testchimp execute tests tests/checkout in QA
/testchimp explore
/testchimp create policy for connect-to-test-env
/testchimp skill upgrade
```

Natural-language equivalents still route correctly (e.g. “Write tests for this PR” → **`run QA`**; “Analyze coverage gaps and fix them” → **`upkeep`**). Full table: **`SKILL.md`** → Command routing.

---

## MCP

**Two modes supported:**

1. **Hosted (OAuth)** — recommended, and what the Claude Code plugin bundles: `https://mcp.testchimp.io/mcp` with `type: http`. No API key in MCP config. The project for each repo comes from `.testchimp/project.json`. Plugin manifests in this repo (`.mcp.json`, `mcp.json`, `mcp_config.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json`, `.codex-plugin/plugin.json`) register that same global URL. Local test runners use `testchimp login`; CI uses the `TESTCHIMP_API_KEY` secret.

2. **Stdio (local process)**: `npx -y @testchimp/cli@latest mcp`. Use at project level (`.cursor/mcp.json` or `.mcp.json`) only when you are not using the plugin. Template: `assets/sample-mcp.json` (`command` and `args` only).

During setup, agents keep a plugin-provided server if it is already connected. They do not write a second TestChimp entry. Full steps: **`references/init-testchimp.md`** (Workstation gate). Agents verify CLI compatibility via **Preamble checks** in **`SKILL.md`**.

Policy / workflow MCP tools (skill **2.0.7** requires MCP API **2.0.0** and **`@testchimp/cli` ≥ 2.0.5**): **`get-policies`**, **`upsert-policy`**, **`list-workflow-catalog`**, **`report-agent-action`**, **`get-workflow-executions`** (`workflowId` + `latestOnly=true` for last run), **`list-issues`**, **`create-security-scan`**, **`upsert-release`** (`focusAreas`), **`get-onboarding-status`**. Feature Flag Coverage (skill **2.1.0**, **`@testchimp/cli` ≥ 2.0.8**): **`get-feature-flag-setup-status`**, **`get-feature-flag-coverage`**, **`set-story-feature-flag-relevance`**. Pathway coverage (skill **2.2.0**, enterprise, **`@testchimp/cli` ≥ 2.0.9**): **`get-pathway-coverage`**, **`get-pathway-coverage-setup-status`**.

---

## Data handling

The hosted MCP server at https://mcp.testchimp.io/mcp uses OAuth. You pick the TestChimp project on the consent page, so no API key goes in the IDE config.

Local Playwright runs authenticate with your `testchimp login`; no key is written into the repository.

Data is hosted in the US. TestChimp is SOC 2 Type II compliant (audit completed 30 Oct 2026).

- **Privacy policy:** https://testchimp.io/privacy-policy
- **Terms:** https://testchimp.io/terms-conditions

## Contributors

These rules are for maintainers of this repository. They are also in [`docs/contributors/AGENTS.md`](docs/contributors/AGENTS.md). That path is not the repo root, so Codex, Cursor, Gemini, and Claude do not load it as project instructions when this skill is installed as a plugin.

When you change `SKILL.md`:

1. Treat it as a **router**: always-on hard rules plus an index of which `references/` playbook to load. Full wording of those rules lives in `references/always-on-rules.md`. Do not drop a condition when compacting.
2. If a block of detail leaves `SKILL.md`, put it in a reference (reuse an existing playbook when one already holds it) and replace it with a pointer that says when the agent must read it.
3. Do not use em dashes in new router wording. Never write "AI QA engineer". Keep "approved scenarios in your repo".
4. Compare behaviour (same intents still reach the same playbooks). Keep old `SKILL.md#…` headings that other files link. Edit root files only; `skills/testchimp/` is symlinks.

`scripts/check-skill-size` fails when the `SKILL.md` **body** exceeds **22,000** bytes (Antigravity preloads 24,000), the description exceeds **1,024** characters, the body exceeds **500** lines, or a new reference exceeds **46,080** bytes. Capability inventory: [`docs/contributors/skill-capability-map.md`](docs/contributors/skill-capability-map.md).

## Privacy and support

- **Privacy policy:** https://testchimp.io/privacy-policy
- **Terms:** https://testchimp.io/terms-conditions
- **Support:** https://testchimp.io/contact-us, contact@testchimp.io, or open an issue at https://github.com/testchimphq/testchimp-skills/issues
- **Docs:** https://docs.testchimp.io

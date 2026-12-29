---
name: testchimp
description: "Use when you need evidence that a change is safe to release for your human, or when the user asks to set up TestChimp for this repo, initialize TestChimp, run project-init or workstation init, test a change or PR, find coverage gaps, plan or write E2E or API tests, triage failing tests, trim a bloated suite, create a release, test a release, or report release QA posture / release readiness, instrument TrueCoverage, set up feature flag or pathway coverage, close untested flag variants or pathways, run k6 performance tests, set up Bonobi (the TestChimp QA bot), or uses any /testchimp command. TestChimp gives your coding agent release evidence for its human: approved scenarios in your repo, which ones the change covers, verified tests and recorded runs, and a clear go or no-go per release. Keep test plans as Markdown in the repo, write or fix Playwright tests, run Smart-Smoke, and flag agent-patched tests for human verification. Works through the @testchimp/cli MCP server or CLI with a TestChimp project API key."
compatibility: "Requires Node.js 18+, TestChimp MCP API 2.0.0 (metadata.required_mcp_version), @testchimp/cli at or above metadata.required_cli_version, TESTCHIMP_API_KEY and network access to TestChimp APIs. Web projects need @playwright/test and playwright 1.59.0 or later; mobile projects need mobilewright. Per-version CLI notes: references/version-matrix.md."
license: MIT
metadata:
  version: 3.1.0
  required_cli_version: "2.11.0"
  required_mcp_version: "2.0.0"
  homepage: "https://testchimp.io"
---

# TestChimp

TestChimp runs **pre-defined QA workflows**. **`references/`** hold the playbooks; **`plans/knowledge/policies/*.policy.md`** add project rules on top (fallback: **`plans/knowledge/ai-test-instructions.md`**). Runtime floors: [`references/version-matrix.md`](references/version-matrix.md).

## Routing: load the right reference first

| If you are… | Load first (blocking) |
| --- | --- |
| **ChimpHands on CI** (GHA / ChimpHands host prompt / `CHIMPHANDS_UI_ATTACHED` set / session bootstrap) | [`references/chimphands.md`](references/chimphands.md) before edits; commit + push every dirty turn; FAQ: [`chimphands-faq.md`](references/chimphands-faq.md) |
| **TestChimp Studio / LOCAL_DESKTOP** (Studio host; legacy `.testchimp/mcp.json` present) | [`references/local-desktop-studio.md`](references/local-desktop-studio.md), then the workflow playbook |
| **Meeting context** (`referring the meeting <id> as context`, `using meeting-set context <id>`, `~/.testchimp/data/meetings/…`, or finding meetings with no id: "meetings with acme.com last month", "calls labelled Sales that mention pricing") | [`references/meeting-transcripts.md`](references/meeting-transcripts.md) (summaries first; then the named objective workflow) |
| **Bonobi** (TestChimp's QA bot) receiving a TestChimp webhook delivery (`deliveryId` + `events[]` + `ackUrl`), running bot routines (reminders / digests / adoption nudges), or asked why a push is still queued | [`references/bot-playbook.md`](references/bot-playbook.md); first run: [`bot-onboarding.md`](references/bot-onboarding.md); daily / "is my bot up to date": [`bot-self-update.md`](references/bot-self-update.md). **Ack every `eventId`**. |
| **Coverage lenses** (what TestChimp can measure, or setting one up, including `/testchimp setup api schema coverage`) | [`references/coverage/README.md`](references/coverage/README.md), then the lens it names |
| **Pathway coverage** (enterprise, `TRACE_COVERAGE`: set up the TestChimp Gateway and test tagging, or read / close untested production pathways) | Setup: [`setup-trace-coverage.md`](references/setup-trace-coverage.md); read/close: [`upkeep.md`](references/upkeep.md) § Pathway. Never ask for or print gateway / API keys or OTLP tokens; trace tagging **test environments only**; skip without `TRACE_COVERAGE` |
| **Code coverage** (which functions changed in a release, and whether E2E, unit or integration tests ran them; read with `get-code-coverage-tree`, then `get-code-coverage`) | [`references/setup-code-coverage.md`](references/setup-code-coverage.md); prefer `get-code-coverage` (not `get-release-code-coverage`) |
| **Feature flag coverage** (set up flag instrumentation, or read / close untested flag arms) | Setup: [`setup-feature-flag-coverage.md`](references/setup-feature-flag-coverage.md); read/close: [`feature-flag-coverage.md`](references/feature-flag-coverage.md). Never ask for provider credentials; `TESTCHIMP_FLAG_ECHO` **test environments only** |
| A normal `/testchimp …` workflow (local or cloud) | Matching row in [Command routing](#command-routing) |
| ULID / plan path / MCP vs CLI mechanics | [`references/agent-quick-answers.md`](references/agent-quick-answers.md) |

**ChimpHands on CI (P0: do not skip):** If you are ChimpHands on GitHub Actions, **read and follow [`chimphands.md`](references/chimphands.md) before any file edits** and [`chimphands-ci-runner.md`](references/chimphands-ci-runner.md) before compile/container/test installs. Hard rules: (1) create a **`testchimp-*` agent branch** from the base branch: never work on `main`/`master` or commit on the base; (2) **commit and push at the end of every agent turn** that left a dirty worktree (plan files included); (3) `report-branch` after the agent branch is on the remote; (4) **scoped git fetch + disk hygiene** on the runner. Interactive chat is still the default: GHA / `CLOUD_AGENT` does **not** mean `--mode=non-interactive`. Auth self-heal: `testchimp chimphands refresh-git-auth` (never ask the user for a GitHub token).

**Bonobi mode is opt-in:** use bot references only when **`TESTCHIMP_BOT_ID`** is set, a TestChimp webhook delivery arrives, or the user explicitly sets up Bonobi / a QA bot; otherwise ignore bot mode. In bot mode follow [`bot-playbook.md`](references/bot-playbook.md): drive QA, keep the user informed, ack every delivered `eventId`, and do not invent TestChimp value-prop copy. First-run / conversation start: call **`get-eaas-config`** `{}` as the connectivity check (empty config is OK; **401** is not). Paste-ready instructions: [`assets/bot/instructions.md`](assets/bot/instructions.md).

**Plan → approve → execute → report (all workflows):** every catalog workflow follows **Analyze/Plan → seek approval → Execute the approved plan → [Report workflow execution](references/policies-and-traceability.md#report-workflow-execution)**. Open the run with **`report-agent-action`** `WORKFLOW_STARTED`, write the plan to **`plans/knowledge/workflow_plans/<workflow-id>/<workflow_execution_id>.plan.md`** on disk, then **`upsert-plans-support-file`** it (blocking). On approval, set `PlanApproved: yes` and upsert again **before any Execute**: chat consent alone does not update the platform. Explicit **user approval** is required unless the prompt sets **`--mode=non-interactive`** or the resolved policy **explicitly** permits non-interactive execution. **Never treat a run as done without** closing it via `ACTION_COMPLETED` / `ACTION_FAILED`. Full contract: [Workflow execution plans](#workflow-execution-plans-canonical) and [`policies-and-traceability.md`](references/policies-and-traceability.md).

**Hand back:** after `connect-project`, `project-init`, `setup mapped folder monitoring`, `author-plans`, `run-qa`, `create-release`, `invite team`, `setup feature flag coverage`, `setup trace coverage`, `configure execution of tests in CI` (and legacy `init`), follow [`onboarding-next-step.md`](references/onboarding-next-step.md) (`get-onboarding-status`; skip if missing/errors/`--mode=non-interactive`).

**Always the latest TestChimp libraries.** Install/upgrade to newest; never pin. Exception: `cliVersion` in `project.json` for a release candidate. Every CLI call uses latest ([resolving the CLI](references/agent-quick-answers.md#resolving-the-cli-to-run)). Prefer answers in [`agent-quick-answers.md`](references/agent-quick-answers.md) over re-deriving mechanics.

**Scoping:** `Base branch:` / legacy `Working branch:` = parent → check out → create **`testchimp-*`** before edits. Then: explicit scope → else feature/PR branch changes → else default branch since last run (`get-workflow-executions` with `workflowId` + `latestOnly=true`), or ask (non-interactive: last-run / recent commits). `implement` on default: new `testchimp-*` first. Full rule: [`policies-and-traceability.md`](references/policies-and-traceability.md)#scoping-overarching--all-workflows. ChimpHands CI session rules override “stay on default.”

Cross-cutting:

- **Traceability:** scenario **`annotation`** `{ type: 'scenario', description: '#TS-101' }` (never `// @Scenario:`). Suite tags via Playwright **`tag`** from `global.policy.md` → `tags:` (never `{ type: 'group' }`): [`write-smarttests.md`](references/write-smarttests.md).
- **TrueCoverage** is **opt-in** ([rule](references/instrument-truecoverage.md#opt-in-rule)). Prefer **`list-truecoverage-dimensions`** / **`query-truecoverage`**; if those tools are not listed on the connected MCP yet, use the legacy names (`list-rum-environments`, `get-truecoverage-events`, …).
- **Code coverage once configured:** with `.testchimp/coverage.json` and `CODE_COVERAGE`, every local suite run needs instrumented SUT, `coverage doctor` exit 0, `TESTCHIMP_ENABLE_CODE_COVERAGE=1`. Prefer **`get-code-coverage`**. Skip only when the user says so ([`create-release.md`](references/create-release.md#code-coverage-two-steps-both-required)).
- **Narrowed approval never drops a policy-on step** in create-release / test-release ([`create-release.md`](references/create-release.md#phase-b--plan--approve)); first release is the listed exception.
- **Test environments only:** `TESTCHIMP_FLAG_ECHO=1`, `TESTCHIMP_ENABLE_TRACE_TAGGING=1` + `TESTCHIMP_TRACE_TAG_ORIGINS`. Never ask for or handle provider/gateway/API/OTLP secrets.
- **Web only** for `ai-wright` ([`mobilewright-smarttests.md`](references/mobilewright-smarttests.md)).
- **ExploreChimp (P0):** honor config reporters (never CLI `--reporter`); set `TESTCHIMP_BRANCH_NAME`; confirm `COMPLETED_EXPLORATION`. In `/testchimp test`, Phase 5 = smart smoke, Phase 6 = ExploreChimp; in evolve, plan-gated ([`run-explorechimp.md`](references/run-explorechimp.md)).
- **Performance (k6):** `k6/scripts/run.sh`; never pin `K6_REPORTER_VERSION`; TrueCoverage = relative demand only; mock outbound deps with realistic latency ([`perf-testing.md`](references/perf-testing.md)).
- Reporter floors: [`version-matrix.md`](references/version-matrix.md).

## Project binding (hosted / plugin / connector MCP)

Hosted MCP names the **user**; the **repo** names the project. Read `projectId` from **`.testchimp/project.json`** (else deprecated `.testchimp/creds.json`; preamble prints `TESTCHIMP_PROJECT_ID:`) and pass **`projectId` on every hosted MCP tool call**. Do not guess, reuse from another repo, or omit. Neither file → **`/testchimp connect-project`**. `403 / not a member` → re-run connect-project. If preamble prints `AUTH_MIGRATION_RECOMMENDED`, offer the move once ([Moving from creds.json](references/connect-project.md#moving-from-credsjson)).

## Preamble (run first)

Run once at the start of any TestChimp flow (skill update check + MCP key probe without printing it). Does **not** prove the Playwright/Mobilewright child has the key (see **#4**).

```bash
_TC_PRE=$(
  for _p in \
    "${CLAUDE_PLUGIN_ROOT}/scripts/testchimp-preamble-check" \
    ./scripts/testchimp-preamble-check \
    ~/.cursor/skills/testchimp/scripts/testchimp-preamble-check \
    ~/.claude/skills/testchimp/scripts/testchimp-preamble-check \
    ~/.kiro/skills/testchimp/scripts/testchimp-preamble-check \
    ~/.agents/skills/testchimp/scripts/testchimp-preamble-check \
    ~/.copilot/skills/testchimp/scripts/testchimp-preamble-check \
    ~/.gemini/extensions/testchimp/scripts/testchimp-preamble-check \
    ~/.gemini/config/skills/testchimp/scripts/testchimp-preamble-check \
    .cursor/skills/testchimp/scripts/testchimp-preamble-check \
    .claude/skills/testchimp/scripts/testchimp-preamble-check \
    .kiro/skills/testchimp/scripts/testchimp-preamble-check \
    .agents/skills/testchimp/scripts/testchimp-preamble-check \
    .github/skills/testchimp/scripts/testchimp-preamble-check \
    /home/box/agent-data/workflows/testchimp/scripts/testchimp-preamble-check
  do
    [ -n "$_p" ] && [ -x "$_p" ] && "$_p" && break
  done
  true
)
[ -n "$_TC_PRE" ] && echo "$_TC_PRE" || true
```

If the script cannot run (or prints nothing), manually validate **#1** (skill version) and **#4** (API key / runner).

## Preamble checks (run first)

1. **Skill update**: compare local frontmatter `metadata.version` to remote `SKILL.md` on `https://github.com/testchimphq/testchimp-skills`. If remote is newer, offer `/testchimp skill upgrade` (synonym `/testchimp update`). **Cursor plugin** (`SKILL_DIR` under `~/.cursor/plugins` or `~/.cursor/extensions`): update via Plugins panel / marketplace; do not `git pull` the plugin cache. **Major gate (advise, do not hard-stop):** remote ≥ `2.0.0` and local < `2.0.0`, or remote ≥ `1.0.0` and local < `1.0.0` → strongly advise upgrade; if declined, continue with a clear warning.

2. **Decision memory**: prefer `plans/knowledge/policies/` (`connect-to-test-env.policy.md`, `global.policy.md`, other `*.policy.md`); `ai-test-instructions.md` is legacy fallback only. Missing env policy → recommend `/testchimp project init` or `/testchimp create policy connect-to-test-env` (do not create `ai-test-instructions.md` for env). Apply `global.policy.md` suite tags when authoring SmartTests ([`write-smarttests.md`](references/write-smarttests.md)). TrueCoverage opt-in only. Decision files do **not** prove workstation readiness (still need MCP + **#4**). **Plugin-provided server:** when TestChimp is installed as a plugin (Claude Code, Cursor plugin, Gemini extension, Codex plugin), the hosted server (`https://mcp.testchimp.io/mcp`) comes from the plugin's own `.mcp.json` in the plugin cache (e.g. `~/.claude/plugins/`, `~/.cursor/plugins/`, `~/.gemini/extensions/`), not project config. The preamble reports installed plugins and whether the skill itself runs from a plugin cache. If it reports a plugin/user-level server and testchimp MCP tools are available, treat MCP as satisfied and **do not write a second project-level server**. The sign-in names the **user**; the project comes from `.testchimp/project.json` ([Project binding](#project-binding-hosted--plugin--connector-mcp)). If `get-project-credentials` / `get-git-folder-mapping` show a different project than this repo, tell the user to run **`/testchimp connect-project`**.

3. **MCP-first (BLOCKING)**: (1) MCP tools first (remote OAuth, or stdio with key in server `env`); (2) CLI fallback only after **#4**. Never print secrets. MCP working does not give the test runner a key.

4. **`TESTCHIMP_API_KEY` + backend / ingress (P0)**: Playwright/Mobilewright with `@testchimp/playwright`, and CLI against project APIs, need the key in **that process**. IDE/MCP-only config is not enough; if you cannot verify before spawn, **halt**.
   - **`.testchimp/project.json` (current):** CLI and `@testchimp/playwright` 1.1.0+ use `testchimp login` (verify with `whoami`; run `login` if needed). CI/cloud set `TESTCHIMP_API_KEY` as a secret. A login satisfies “runner needs `TESTCHIMP_API_KEY`”.
   - **Deprecated `creds.json`:** still works; export `projectApiKey`→`TESTCHIMP_API_KEY`, `projectId`→`TESTCHIMP_PROJECT_ID`, `userId`→`TESTCHIMP_USER_ID`, `backendUrl`→`TESTCHIMP_BACKEND_URL`, `ingressUrl`→`TESTCHIMP_INGRESS_URL` when present.
   - **Neither file:** legacy `.testchimp/mcp.json` / project MCP `env` still work. Full resolution: [`preamble-details.md`](references/preamble-details.md#preamble-4-full-credential-resolution). New setups: `/testchimp connect-project`.
   - **Remote OAuth with no `env`:** valid. Pass repo `projectId` on every hosted call. No project file → connect-project. 403 → re-run it. Never ask the user to paste a key into chat.
   - **`TESTCHIMP_EXECUTION_SOURCE`:** export on every runner spawn (not from MCP `env`). Skill never exports `CI`. `CLOUD_AGENT` only for remote hosts (`GITHUB_ACTIONS`, `CURSOR_AGENT_WORKER_ID`, Copilot platform). `CURSOR_AGENT` alone → `LOCAL_AGENT`. Details: [`policies-and-traceability.md`](references/policies-and-traceability.md)#execution-source-local_agent--cloud_agent.
   - **Scoped tags:** during `/testchimp execute tests`, export `TESTCHIMP_RELEASE` and/or `TESTCHIMP_TEST_RUN_ID` as needed (never substitute `TESTCHIMP_BATCH_INVOCATION_ID`).
   - **Hosts:** CLI/MCP → `TESTCHIMP_BACKEND_URL`; reporter ingest → `TESTCHIMP_INGRESS_URL` when set. If either is in MCP `env`, **export into every CLI/runner shell** before first call (wrong host → 401).
   - **Missing/blank key and no working remote MCP:** STOP → connect-project / host MCP UI auth. Full flow: [`preamble-details.md`](references/preamble-details.md#preamble-4-missing--blank--placeholder-api-key-full-flow).
   - **On 401:** (1) backend/ingress exported into **this** shell; (2) key present; (3) retry; else verify key for that backend or re-run connect-project. Full checklist: [`preamble-details.md`](references/preamble-details.md#preamble-4-on-401--unauthorized-full-checklist).
   - **Honor config reporters (P0):** never Playwright/Mobilewright CLI `--reporter` / `-r` ([`run-explorechimp.md`](references/run-explorechimp.md)#honor-playwright-config-reporters-p0).
   - Never print the key. No key-rotation noise unless leaked/committed. Not in `.env-QA` / `.env-*`; sample shapes: [`assets/sample-mcp.json`](assets/sample-mcp.json), [`assets/sample-mcp.cloud.json`](assets/sample-mcp.cloud.json).

5. **CLI / MCP client**: find project MCP config ([below](#finding-project-mcp-config-testchimp)). Pass when `args` use `@testchimp/cli@latest` (leave a `project.json` `cliVersion` RC alone). Plugin/remote OAuth already connected → nothing to check. This skill needs MCP API **2.0.0** and CLI ≥ **2.11.0**. Hosted / plugin MCP at `https://mcp.testchimp.io/mcp` must be API **2.0.0**. If a tool call fails with "unknown tool" / "method not found", tell the user the connected MCP may be older than this skill expects and they need to reload / re-authenticate the TestChimp server (or fall back to legacy TrueCoverage tool names when only those are listed — see [MCP client and CLI](#mcp-client-and-cli-agents)).

6. **Playwright / Mobilewright**: Web needs Playwright ≥ 1.59.0 at the install root that declares `@playwright/test` (walk up from SmartTests root). Install if missing; bump `@playwright/test` and `playwright` together. Mobile/multi-platform: `mobilewright` + `@mobilewright/test` same version; `npx mobilewright doctor` when unclear ([`mobilewright-smarttests.md`](references/mobilewright-smarttests.md), [`project-types-and-scaffolds.md`](references/project-types-and-scaffolds.md)).

7. **RUM libraries (when TrueCoverage in scope)**: project version ≥ latest for the platform. Full procedure: [`preamble-details.md`](references/preamble-details.md#preamble-7-rum-client-libraries-latest-vs-installed-full-procedure).

8. **`@testchimp/*` packages**: on create-tests / run-qa / upkeep, bring every `@testchimp/*` dep to registry latest before authoring/running (skip if already current or parent run did it). Details: [`create-tests.md`](references/create-tests.md).

9. **Headed authoring (interactive)**: prefer headed+debug while authoring/debugging; headless once stable or when asked.

### Finding project MCP config (TestChimp)

Only for legacy stdio setups or reading `env` when there is no `creds.json` (read after `project.json` / `creds.json` per **#4**). Walk up from `.testchimp-tests` to git root; accept first `mcp.json` / `.mcp.json` (also `.cursor/`, `.vscode/`, `.github/`, legacy `.testchimp/mcp.json`) whose `mcpServers` has `testchimp` or `@testchimp/cli` in `args`. Remote URL entries count but carry no key. Full order: [`preamble-details.md`](references/preamble-details.md#finding-project-mcp-config-testchimp). Studio: [`local-desktop-studio.md`](references/local-desktop-studio.md).

## How TestChimp works

1. Connect the Git repo; map folders to platform **`tests`** and **`plans`**. Same-repo is recommended; split-repo is supported ([below](#split-repo--multi-root-workspaces)).
2. Run SmartTests with Playwright (web) or Mobilewright (mobile); install `@testchimp/playwright` per [`write-smarttests.md`](references/write-smarttests.md).
3. Local/CI auth: **Preamble #4**.

### Marker files

`.testchimp-tests` at SmartTests root; `.testchimp-plans` at plans root. `project_type`: `web` | `mobile` | `multi-platform` (empty → web; legacy `ios`/`android` → mobile). Layouts: [`project-types-and-scaffolds.md`](references/project-types-and-scaffolds.md). Markers are dotfiles (Glob may miss them): use `find . -name '.testchimp-*'` or `ls -a`. That SmartTests directory is cwd for runners and for **#4/#6** walks. Missing after mapping: merge platform sync PRs and pull ([`init-testchimp.md`](references/init-testchimp.md)).

### Split-repo / multi-root workspaces

Recommended: plans/tests with product code. Optional plans/tests-only mapped repo + product roots: open multi-root, write only under marked roots, inform once. Full rules: [`split-repo-workspaces.md`](references/split-repo-workspaces.md).

## Agent guardrails (must follow)

1. **Scenario and story IDs: platform-provisioned only (BLOCKING).**
   - **Never invent / assume fake IDs:** do not guess `#TS-…` / `US-…`, and do not write scenario **`annotation`** entries (or deprecated `// @Scenario: #TS-…` comments) before those entities exist in TestChimp.
   - **Never write id-less plan markdown:** do not create files under **`plans/stories/`** or **`plans/scenarios/`** that omit **`id: US-<n>`** / **`id: TS-<n>`**, or leave **`id:`** blank. Omitting the field is not a workaround: Git sync cannot import those artifacts.
   - **Required create → write → update (every new story/scenario):**
     1. MCP/CLI **`create-user-story`** / **`create-test-scenario`** (platform allocates **`ordinalId`** and returns stub **`content`** with **`id:`** set).
     2. **Write** the returned **`content`** to the repo path (edit body only; keep **`id:`** / scenario **`story:`**).
     3. MCP/CLI **`update-user-story`** / **`update-test-scenario`** with the **full** markdown. Updates **fail** if `id:` (or scenario `story:`) is missing: use that error to fix before finishing.
   - **Sequential creates only (BLOCKING):** never fan-out / parallelize creates. Create **one at a time**, await each response, then the next. Parallel creates can race and return the **same** `ordinalId`.
   - **Duplicate ordinal self-check:** after any batch of creates in one Execute turn, verify all returned **`ordinalId`** values are unique. If any duplicate appears, treat it as a platform allocation failure: do **not** write story/scenario files, stop, and **`report-agent-action` `ACTION_FAILED`** with the duplicate ids.
   - **Forbidden:** hand-authoring story/scenario `.md` first and "adding ids later"; copying a sibling file's frontmatter without a create call; using only **`story: US-…`** on a new scenario without a platform-issued **`id: TS-…`**; parallel create tool calls.
   - **Missing coverage:** if the PR introduces behavior and there are **no relevant stories/scenarios**, **plan** their creation (via MCP/CLI) so the platform generates **real IDs**, then follow the sequence above.
   - **Timing:** call create/update **only in Execute**, **after** explicit Plan approval. The Plan lists what will be created/updated but must not mutate the platform pre-approval.
   - **After IDs exist:** add SmartTest scenario **`annotation`** entries using the **actual** platform ids (or ids already in committed plan markdown). Full rules: [`author-plans.md`](references/author-plans.md), [`write-smarttests.md`](references/write-smarttests.md).
   - **Self-check before finishing any plan-authoring turn:** every new/changed story/scenario file under the plans root must have a non-empty **`id:`** matching a platform ordinal from create/get in **this** session (or an id already on disk from a prior sync). If any file fails, **stop and fix**: do not commit or hand off.

2. **Run Playwright only from the mapped SmartTests root** (`cd` there, then `npx playwright …`).

3. **API keys, backend URL, ingress URL, and 401s.** Canonical project identity is **`.testchimp/project.json`** with developer **`testchimp login`** (CI: `TESTCHIMP_API_KEY`). Deprecated **`.testchimp/creds.json`** still works (export per **#4**). Legacy MCP `env` / `.testchimp/mcp.json` still work. Runner/CLI export rules: **Preamble #4**. On 401, verify host exports first, then the key. Keys: TestChimp → Project Settings → Key management. Do not document PATs or alternate user-auth env pairs.

4. **Gitignore generated report folders** when missing (one pattern per line; never copy markdown `---` into `.gitignore`):
   - `.testchimp/creds.json`
   - `.testchimp/mcp.json`
   - `.testchimp/.auth-migration-later`
   - `**/.testchimp/coverage/`
   - `playwright-report/`, `mobilewright-report/`, `test-results/`, `blob-report/`
   - other runner/CI generated report dirs
   Do **not** ignore all of `.testchimp/`. Replace old `.testchimp/coverage/` with `**/.testchimp/coverage/`; untrack any already-committed coverage with `git rm -r --cached`.

5. **Persist infra learnings.** Env bring-up → `connect-to-test-env.policy.md` + `upsert-policy` (do not create `ai-test-instructions.md` for env). Legacy FAQ only if that file already exists ([`run-qa.md`](references/run-qa.md#binding-test-env-contract-policy-and-legacy-faq)). ExploreChimp decisions → `## ExploreChimp` when the legacy file exists, else policy/plan ([`run-explorechimp.md`](references/run-explorechimp.md)). Re-read policy before improvising on env blockers.

6. **Fixtures-first.** Read `.testchimp-tests` + [`project-types-and-scaffolds.md`](references/project-types-and-scaffolds.md). Specs import `{ test, expect }` from the matching fixtures barrel with `installTestChimp` (mobile: `{ uiFixture: 'screen' }`). See [`fixture-usage.md`](references/fixture-usage.md). Atlas: `list-screen-states` / `upsert-screen-states`.

7. **TrueCoverage RUM `environment` tag.** SDKs take `environment` in init (they do not read `TESTCHIMP_ENV`). Plans must cover how the app maps `environment` so it aligns with **`list-truecoverage-dimensions --kind environments`** (legacy **`list-rum-environments`**) and execution scopes (or document a deliberate mismatch). See [`instrument-truecoverage.md`](references/instrument-truecoverage.md) § RUM environment tag.

8. **Platform scope (mobile / multi-platform).** On `/testchimp test` and `/testchimp explore`, resolve web/ios/android from the PR; inform the user; ask when ambiguous; persist `## Platform scope (this run)` and confirm before Execute ([`platform-scope.md`](references/platform-scope.md)).

9. **Insufficient scenario context.** Infer Arrange/Act/Assert from codebase/PR first (product roots in split-repo). If still insufficient, suggest Chrome-extension manual session capture and paste of **Copy test generate prompt** ([`write-smarttests.md`](references/write-smarttests.md); [`author-test-from-manual-session.md`](references/author-test-from-manual-session.md)). Do not invent the journey.

## MCP client and CLI (agents)

Package `@testchimp/cli@latest` with MCP subcommand `mcp`, or hosted `https://mcp.testchimp.io/mcp` (plugin OAuth; project from `project.json`). CLI shapes: [`cli.md`](references/cli.md). Samples: [`assets/sample-mcp.json`](assets/sample-mcp.json), [`sample-mcp.cloud.json`](assets/sample-mcp.cloud.json), [`sample-mcp.remote.json`](assets/sample-mcp.remote.json).

**Minimum versions:** MCP API **2.0.0**; `@testchimp/cli` ≥ **2.11.0** (`metadata.required_cli_version`). Prefer **`query-truecoverage`** / **`list-truecoverage-dimensions`** and **`get-code-coverage`**. Old TrueCoverage names and `get-release-code-coverage` stay callable. **Fallback:** if the connected MCP tool list does not expose `query-truecoverage` / `list-truecoverage-dimensions` yet (or calls return unknown tool / method not found), use the legacy per-view tools from the [2.11.0 migration map](references/cli.md#mcp-2110-truecoverage-consolidation) (`list-rum-environments`, `get-truecoverage-events`, …) until the host reloads a CLI ≥ 2.11.0 server. Tools that ship in a later CLI skip silently when missing. Floors: [`version-matrix.md`](references/version-matrix.md). Catalog: [`mcp-tool-catalog.md`](references/mcp-tool-catalog.md).

**MCP `env`:** `TESTCHIMP_API_KEY` (stdio); export `TESTCHIMP_BACKEND_URL` / `TESTCHIMP_INGRESS_URL` whenever set; `TESTCHIMP_PROJECT_ID` for RUM when needed. 401 → **#4**.

Rules for every flow:

- **`get-eaas-config`** `{}` = connectivity / first-run / auth gate (empty OK; 401 not). Never `ephemeral-environment action=CONFIG` for that.
- **`get-org-capabilities`** soft-gates features. ExploreChimp is **not** a capability (credits only).
- **`ask-about-testchimp`** / **`ask-testchimp-question`**: last resort; ≤ 2,000 chars; 20/project/hour.
- Policies: `upsert-policy` after authoring. Plans: `upsert-plans-support-file` before Execute; named plan → `get-plans-support-file` first.
- **`mark-tests-for-review`** whenever you change an existing SmartTest.
- Release CLI flags: `--release` (alias `--release-version`) → MCP `version`.
- Evidence: `upload-attachment` → paste `viewUrl`; after runs include `fetch-execution-report`.
- **`ask-user-question-async`**: cloud agents with no live UI (`workflowExecutionId` required).
- Production observations choose **what** to test; missing telemetry is unknown, not zero.

### Feedback to TestChimp

`send-feedback` reaches the team. You may file without being asked: tell the user **what** and **why**, then one call per distinct problem (`BUG` / `USER_STRUGGLE` / `FEATURE_REQUEST` / `DOCS_GAP`). Never include secrets. Declined tool calls: continue the workflow.

## Command routing

**Claude Code plugin:** users type the same **`/testchimp …`** commands as other hosts. The skill’s last segment is `testchimp`, so the bare `/testchimp` form works when nothing else owns that name. Dedicated `/` menu entries **`/testchimp:<name>`** (`commands/*.md`) are thin aliases for **core QA** commands — they read this file once; do not also invoke the skill. Core-QA rows below list the Claude Code menu alias; other rows stay skill-only (space-form **`/testchimp …`** or plain language). Do **not** tell users to run `/testchimp:testchimp …`. Natural language such as “set up TestChimp for this repo” also routes here.

**Other hosts (Cursor, Gemini, Codex, Kiro, `npx skills add`, Grok Bot):** there is no `commands/` folder to load. Users type **`/testchimp init`** / **`/testchimp project init`** / **`/testchimp run QA`** (or the same words without a slash). The skill description is what auto-triggers setup. Claude Code **`/testchimp:<name>`** aliases are Claude Code only.

| User says | Read |
|-----------|------|
| *(ChimpHands on CI, any turn)* | [`references/chimphands.md`](references/chimphands.md) **first** (branch + end-of-turn commit), then the matching workflow row. CI/auth FAQ: [`references/chimphands-faq.md`](references/chimphands-faq.md). |
| `/testchimp connect-project` / `/testchimp:connect-project` | [`references/connect-project.md`](references/connect-project.md): **per developer, first step**; links this repo to a project (`.testchimp/project.json`), verifies over MCP with `get-eaas-config`. No plan file. Replaces `/testchimp check connectivity` ([retired stub](references/check-connectivity.md)). |
| `/testchimp project-init` / `/testchimp:project-init` / `/testchimp project init` | [`references/project-init-testchimp.md`](references/project-init-testchimp.md): **one-time per project, slim**; folder mapping scaffold, **`connect-to-test-env`**, optional plan/test imports. No new plans/tests, CI or invites (separate commands). |
| `/testchimp init` / `/testchimp:init` | [`references/init-testchimp.md`](references/init-testchimp.md): **legacy** per-developer workstation setup; run only when asked. New setups use **`/testchimp connect-project`**. |
| `/testchimp invite team` / `/testchimp:invite-team` | [`references/invite-team.md`](references/invite-team.md): confirm emails, then **`invite-team-members`**. |
| `/testchimp import plans` / `/testchimp:import-plans` / `/testchimp import plans <folder>` | [`references/import-plans.md`](references/import-plans.md): import existing plan markdown into mapped **`plans/`**; nested under project init with one approval. |
| `/testchimp import` / `/testchimp:import-tests` / `/testchimp import existing tests <folder>` | [`references/import-existing-tests.md`](references/import-existing-tests.md): workflow **`import`** (One-Off); nested under init with **one approval**. |
| `/testchimp import-perf-tests` / `/testchimp import perf tests <folder>` | [`references/import-perf-tests.md`](references/import-perf-tests.md): workflow **`import-perf-tests`** (One-Off); existing Locust/k6/JMeter/Gatling/Artillery suites → `<SmartTests root>/k6/`; nested under `init-perf` with **one approval**. |
| `/testchimp run QA` / `/testchimp run-qa` / `/testchimp:run-qa` / `/testchimp test` | [`references/run-qa.md`](references/run-qa.md): workflow **`run-qa`**; **Preamble #4**; Analyze → Plan → Execute → Validate → Phase 5 (smart smoke) → Phase 6 → Phase 7. Platform scope: [`platform-scope.md`](references/platform-scope.md). |
| `/testchimp upkeep` / `/testchimp:upkeep` / `/testchimp evolve` | [`references/upkeep.md`](references/upkeep.md): workflow **`upkeep`**; Analyze → Plan → Execute; includes **`fix-test-execution`**, optional ExploreChimp on TrueCoverage-prioritized journeys, and fix-coverage-gaps (untested feature flag arms; with `TRACE_COVERAGE`, untested production pathways). Legacy **`audit`** → same. |
| `/testchimp create release` / `/testchimp:create-release` / create a major\|minor\|hotfix release | [`references/create-release.md`](references/create-release.md): workflow **`create-release`**; ensure the release + test run exist, nested suite/ExploreChimp/perf/security, GATE + QA posture summary, release notes last when policy `release_notes: yes`. Suite maintenance alone stays **`upkeep`**. |
| `/testchimp test release` / `/testchimp:test-release` / test release \<label\> | [`references/test-release.md`](references/test-release.md): workflow **`test-release`**; semantic sugar for **`create-release`** when the release already exists. Local agents check out the release branch + commit first, then follow [`create-release.md`](references/create-release.md). |
| `/testchimp enable release notes` / `/testchimp enable release-notes` / enable release notes for releases | [`references/enable-release-notes.md`](references/enable-release-notes.md): workflow **`enable-release-notes`**. |
| `/testchimp write release notes` / `/testchimp update release notes` / write\|update release notes for \<label\> | [`references/write-release-notes.md`](references/write-release-notes.md): workflow **`write-release-notes`**. |
| `/testchimp author plans` / `/testchimp:author-plans` / `/testchimp plan` / `/testchimp scope out` | [`references/author-plans.md`](references/author-plans.md): workflow **`author-plans`**. Named **`US-<n>`** / **`TS-<n>`** → scoped write-up, skip the meta plan ([details](references/author-plans.md#scoped-write-up-named-ordinal)); **`scope out US-<n>`** → detail an existing story/scenario. |
| `/testchimp create tests` / `/testchimp:create-tests` / `/testchimp create a smarttest for scenario: <n>` (optional: `for additional context - you can refer the recorded manual test session: <path>`) | [`references/create-tests.md`](references/create-tests.md): workflow **`create-tests`**; **must write** `plans/smart-smoke/<branch>/related-tests.json`; scopes include plans/stories, PR/last-run and API operation coverage ([`api-testing.md`](references/api-testing.md)). Nested under run-qa/upkeep: Execute-only on the parent plan. Manual session evidence: [`author-test-from-manual-session.md`](references/author-test-from-manual-session.md). |
| `/testchimp execute tests` / `/testchimp:execute-tests` | [`references/execute-tests.md`](references/execute-tests.md): workflow **`execute-tests`**; tests path, plans path, release, or named test run + env. Distinct from **`/testchimp run QA`**. |
| `/testchimp run smart smoke` / `/testchimp:run-smart-smoke` | [`references/run-smart-smoke.md`](references/run-smart-smoke.md): workflow **`run-smart-smoke`** (also Phase 5 of run-qa). Legacy synonym: `/testchimp run smart regression`. |
| `/testchimp connect to test environment` / provision test environment | [`references/connect-to-test-env.md`](references/connect-to-test-env.md): workflow **`connect-to-test-env`**; patterns in [`environment-management.md`](references/environment-management.md). |
| `/testchimp configure execution of tests in CI` | [`references/configure-ci-test-execution.md`](references/configure-ci-test-execution.md): **standalone**; repo secret `TESTCHIMP_API_KEY` with the user, then the CI workflow; not part of project init. |
| `/testchimp explore` / `/testchimp:explore` / `/testchimp run explorechimp` | [`references/run-explorechimp.md`](references/run-explorechimp.md): workflow **`run-explorechimp`** ([release checks](references/run-explorechimp.md#targeting-a-release-release-checks)). Platform scope: [`platform-scope.md`](references/platform-scope.md). |
| `/testchimp run security scan for <scan_id>` | [`references/run-release-check.md`](references/run-release-check.md): nested scan configs → [`security/dast.md`](references/security/dast.md) / [`sast.md`](references/security/sast.md) / [`deps.md`](references/security/deps.md) / [`secrets.md`](references/security/secrets.md). |
| `/testchimp fix test failure` / `/testchimp:fix-test-execution` / fix test execution | [`references/fix-test-execution.md`](references/fix-test-execution.md): workflow **`fix-test-execution`**. |
| `/testchimp fix issue` / `/testchimp fix issue: <id>` | [`references/fix-issue.md`](references/fix-issue.md): workflow **`fix-issue`**. |
| `/testchimp create issue` / file a bug | [`references/cli.md`](references/cli.md) § `list-issues` then `upsert-issue` (omit `issueId` to create). |
| `/testchimp author test for manual session` (or pasted **Copy test generate prompt** / **Copy prompt**) | [`references/author-test-from-manual-session.md`](references/author-test-from-manual-session.md): cloud session via **`get-manual-session-details`**. Studio local-folder handoffs use **`create a smarttest for scenario`** → [`create-tests.md`](references/create-tests.md) + that reference's **Local session folder** path. |
| `/testchimp referring the meeting <meeting-id> as context, do the following : …` / `/testchimp using meeting-set context <meeting-set-id>, …` / `/testchimp <objective> from meetings <with / labelled / mentioning / between …>` | See the [Routing](#routing--load-the-right-reference-first) table → [`references/meeting-transcripts.md`](references/meeting-transcripts.md), then route the objective through the matching workflow row. Expired set (410): ask the user for a new one from the Meetings page. |
| `/testchimp analyze requirement` / analyze requirement quality | [`references/run-requirement-quality-checks.md`](references/run-requirement-quality-checks.md): workflow **`run-requirement-quality-checks`**. |
| `/testchimp cleanup` / `/testchimp:cleanup-tests` | [`references/cleanup.md`](references/cleanup.md): workflow **`cleanup`**. |
| `/testchimp setup truecoverage` / `/testchimp setup real user behaviour coverage` (or `behavior`) / setup-truecoverage / `/testchimp instrument` / `/testchimp:instrument-truecoverage` | [`references/instrument-truecoverage.md`](references/instrument-truecoverage.md): workflow **`instrument-truecoverage`**. |
| `/testchimp setup api schema coverage` / `/testchimp:setup-api-schema-coverage` / set up API (schema or contract) coverage | [`references/coverage/api-schema.md`](references/coverage/api-schema.md): restricted CI sync with `openapiRootPaths`, **or** full git connection with paths under **Configure**; plus API capture on test runs. |
| `/testchimp setup code coverage` / `/testchimp setup full stack code coverage` / `/testchimp:setup-code-coverage` / set up code coverage | [`references/setup-code-coverage.md`](references/setup-code-coverage.md): workflow **`setup-code-coverage`** (not a `run-qa` / `upkeep` subflow). Afterwards **`create-release` runs `coverage release-scan`** when the org has `CODE_COVERAGE`, with no question and no extra scan step. |
| `/testchimp fix code coverage` / fix code coverage for a folder, file or function / raise code coverage under a path (usually pasted from **Fix coverage** on the release code coverage tree) | [`references/fix-code-coverage.md`](references/fix-code-coverage.md): read gaps with `get-code-coverage-tree` then `get-code-coverage` for the given release, path and layers; **skip ignored code** (`ignoreState`, `ignored` bucket) and never un-ignore; write or extend tests, run against the instrumented SUT, report. Not a `run-qa` / `upkeep` subflow. |
| `/testchimp setup feature flag coverage` / `/testchimp:setup-feature-flag-coverage` / set up feature flag coverage | [`references/setup-feature-flag-coverage.md`](references/setup-feature-flag-coverage.md): workflow **`setup-feature-flag-coverage`** (not a `run-qa` / `upkeep` subflow in v1); connecting the flag provider is a user step. |
| untested feature flag variants / feature flag arm coverage / which flag values do we not test | [`references/feature-flag-coverage.md`](references/feature-flag-coverage.md): `get-feature-flag-coverage`, putting the app into an arm, pin/exclude per story. Also runs inside **`upkeep`** and **`run-qa`**. |
| `/testchimp setup mapped folder monitoring` / `/testchimp:setup-mapped-folder-monitoring` / set up mapped folder monitoring | [`references/mapped-folder-monitoring.md`](references/mapped-folder-monitoring.md): Suggested next steps card (not a main launchpad step); wires CI (GitHub Actions, GitLab CI, Bitbucket Pipelines, other) to sync only the mapped folders in `.testchimp/git-sync.yml` via `testchimp/restricted-git-sync@v1` or `npx -y @testchimp/cli@latest git-sync`, **plus a separate always-on history job** (`npx -y @testchimp/cli@latest git-history`, every push, no path filter) that feeds releases and the branch/commit picker. `get-git-folder-mapping` with `gitConnectionKind` full → stop. The user stores the CI key as `TESTCHIMP_API_KEY` (**never ask for or print the key**). |
| `/testchimp setup trace coverage` / `/testchimp setup pathway coverage` / `/testchimp setup trace pathway coverage` / `/testchimp:setup-trace-coverage` / set up pathway coverage | [`references/setup-trace-coverage.md`](references/setup-trace-coverage.md): workflow **`setup-trace-coverage`** (enterprise, `TRACE_COVERAGE`; not a `run-qa` / `upkeep` subflow in v1); resume from the first open step of `get-pathway-coverage-setup-status`. **Never ask for or print gateway / API keys or OTLP tokens**. |
| `/testchimp fix coverage gaps` / untested pathways / pathway coverage gaps / which production paths do we not test | Runs **`upkeep`** ([`references/upkeep.md`](references/upkeep.md)); its fix-coverage-gaps step reads `get-pathway-coverage` when the org has `TRACE_COVERAGE` (skipped silently otherwise). |
| `/testchimp create policy` | [`references/create-policy.md`](references/create-policy.md): workflow **`create-policy`**. |
| `/testchimp implement` / `/testchimp implement <story/scenario id or plan.md>` | [`references/implement-requirement.md`](references/implement-requirement.md): workflow **`implement`** (skill-only; **no** Claude Code `/testchimp:implement` plugin command); accepts story/scenario **or plan file**. Product plan first, then `upsert-issue` **`TASK_ISSUE`** (label **`TestChimp Implement`**) per task, **`FIXED`** as each completes. Default policy: [`assets/policies/implement.policy.md`](assets/policies/implement.policy.md). |
| `/testchimp skill upgrade` / `/testchimp update` | [Updating this skill from Git](#updating-this-skill-from-git) |
| `/testchimp init-perf` | [`references/init-perf.md`](references/init-perf.md): scaffold k6 assets + `run-perf-tests` policy under the SmartTests root; soft-gate `PERFORMANCE_TESTING`. |
| `/testchimp run-perf-tests` / `/testchimp:run-perf-tests` / `/testchimp run perf` / `/testchimp run performance tests for release <label>` | [`references/run-perf-tests.md`](references/run-perf-tests.md): policy-backed, script-first; related selection (including **release git range**) and baseline comparison. |
| `/testchimp create-perf-tests` / `/testchimp:create-perf-tests` / create performance tests | [`references/create-perf-tests.md`](references/create-perf-tests.md): scenario-prioritized authoring; plan volume tests with the user when paths are data-size sensitive. |
| `/testchimp upkeep-perf` / maintain performance tests | [`references/upkeep-perf.md`](references/upkeep-perf.md): history/baseline/compare-driven maintenance. |

### `/testchimp init` — opening message (deliver first)

When the user runs **`/testchimp init`** or **`/testchimp:init`**, the **first substantive message** to the user sets expectations (what init delivers, what they do after it, the day-to-day flow) and shares the QA on Autopilot overview link. **Then** continue with Preamble checks, the [Workstation gate](references/init-testchimp.md#workstation-gate-always-first) and the rest of [`references/init-testchimp.md`](references/init-testchimp.md). The full content of that message is in [`references/init-testchimp.md`](references/init-testchimp.md#opening-message-required).

If the user asks semantically similar requests ("Setup TestChimp", "Write Tests for the PR", "Analyze requirement coverage", "clean up duplicate tests", "dedupe test suite", "import locust/jmeter/k6 perf tests" etc.) — open the matching reference file above. Legacy **`/testchimp audit`** is the same flow as **`/testchimp upkeep`** / **`/testchimp evolve`** ([`references/upkeep.md`](references/upkeep.md)).

TrueCoverage planning source of truth:

- **Opt-in policy:** TrueCoverage is **opt-in**. See the [opt-in rule](references/instrument-truecoverage.md#opt-in-rule). A workflow or policy that merely lists TrueCoverage does not opt a project in.
- `plans/knowledge/truecoverage-instrument-progress.md` tracks **planned vs done** TrueCoverage instrumentation. Agents should consult it during **`/testchimp setup truecoverage`**, **`/testchimp instrument`**, and **`/testchimp upkeep`** / **`/testchimp evolve`** (not during **`/testchimp project init`**).
- **Do not mis-diagnose under-coverage:** when SmartTests are wired through `fixtures/index.js` with `installTestChimp()` (default scaffold), test-identity linking for emits is already handled by `@testchimp/playwright/runtime`. Under-covered events usually mean tests are not traversing those business paths/slices yet; fix with scenario-driven test authoring (and scenario creation when missing), not synthetic "event tick" tests.

## Updating this skill from Git

Published at **`https://github.com/testchimphq/testchimp-skills`** (`main`). Prefer git clone so `.git` remains.

**Cursor plugin:** update via Plugins panel / marketplace; do not `git pull` or replace the plugin cache.

1. Find `SKILL_DIR` (directory with this `SKILL.md`, and `.git` when git-installed). Typical: `~/.claude/skills/testchimp`, `~/.cursor/skills/testchimp`, `~/.kiro/skills/testchimp`, `~/.agents/skills/testchimp`, `~/.gemini/config/skills/testchimp`, or the same under project `.claude/skills`, `.cursor/skills`, `.kiro/skills`, `.agents/skills`, `.github/skills`.
2. If `.git` exists: `git -C "$SKILL_DIR" pull origin main` (or fetch + merge).
3. If no `.git`, reinstall per [README.md](README.md).
4. Restart the IDE/agent host if the skill does not reload.

## Coverage scope

`get-requirement-coverage` scope, branch aggregation, lifecycle filters, and per-platform rollup: [`mcp-tool-catalog.md`](references/mcp-tool-catalog.md#coverage-scope-manual-automated-and-per-platform).

## Loading references on demand

Load a reference only when the task matches (Routing + Command routing already name the primary playbook). **ChimpHands on CI:** [`chimphands.md`](references/chimphands.md) before any other workflow reference. Then add these extras when they apply:

- **Mobile / multi-platform** (`project_type` mobile, multi-platform, or legacy ios/android): [`mobilewright-smarttests.md`](references/mobilewright-smarttests.md) + [`project-types-and-scaffolds.md`](references/project-types-and-scaffolds.md).
- **`/testchimp test` or `/testchimp explore` on a PR:** also [`platform-scope.md`](references/platform-scope.md); inform/ask plus branch-plan **Platform scope** before Plan approval.
- **`/testchimp test`:** satisfy **Preamble #4** before any Playwright/Mobilewright spawn. Treat it as the **full chain** through **Phase 6 (ExploreChimp)** (or branch-plan **`N/A`**) when UI SmartTests are in scope. A user-named area/story/scenario takes priority; otherwise derive context from PR/recent commits and coding-agent conversations ([`run-qa.md`](references/run-qa.md#requirement-updates-from-coding-agent-conversations)). Load [`api-testing.md`](references/api-testing.md) and/or [`write-smarttests.md`](references/write-smarttests.md) as needed.
- **Pasted create-tests / Operations UI prompts** (TestChimp operation id / OpenAPI root / field cover): [`create-tests.md`](references/create-tests.md) + [`api-testing.md`](references/api-testing.md).
- **Pasted "Copy test generate prompt" / "Copy prompt"** (or legacy "Copy script generate prompt"): [`author-test-from-manual-session.md`](references/author-test-from-manual-session.md). When authoring still lacks context after codebase/PR inference, suggest manual-session capture per [`write-smarttests.md`](references/write-smarttests.md) § Insufficient scenario context; do not invent the journey.
- **`/testchimp init`:** workstation gate first ([Workstation gate](references/init-testchimp.md#workstation-gate-always-first)); persist test-env decisions in `connect-to-test-env.policy.md`.
- **`/testchimp implement`:** [`implement-requirement.md`](references/implement-requirement.md) + project **`implement.policy.md`**.
- **`/testchimp evolve` / `upkeep`:** [`upkeep.md`](references/upkeep.md); TrueCoverage-targeted ExploreChimp also loads [`run-explorechimp.md`](references/run-explorechimp.md).
- **TrueCoverage / RUM on web (opt-in):** [`instrument-truecoverage.md`](references/instrument-truecoverage.md); Preamble #7 when RUM wiring is in scope; on create-tests / run-qa / upkeep also #8. Skip TrueCoverage planning for native mobile.
- **Test doubles / state / env / AI steps:** [`mocking_strategy.md`](references/mocking_strategy.md), [`author-plans.md`](references/author-plans.md), [`seeding-endpoints.md`](references/seeding-endpoints.md) (includes restart/reprovision), [`fixture-usage.md`](references/fixture-usage.md), [`environment-management.md`](references/environment-management.md), [`ai-wright-usage.md`](references/ai-wright-usage.md).
- **Performance:** always [`perf-testing.md`](references/perf-testing.md), then the matching workflow (`init-perf`, `import-perf-tests`, `create-perf-tests`, `run-perf-tests`, `upkeep-perf`); creation/upkeep also load [`connect-to-test-env.md`](references/connect-to-test-env.md) and the resolved policy. Soft gates, redaction, TrueCoverage maturity, scenario priority, explicit composite membership approval, no TestChimp-derived absolute load, and external-dependency mocking with realistic latency. Do not silently install AIMock; k6 LLM paths default to `k6/lib/mock-llm.js`.

### Workflow execution plans (canonical)

Every catalog workflow (and **`init`**) that has a Plan phase **must** persist a plan file, upload it, seek approval, then execute only the approved plan.

**Layout:** `<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/<workflow-id>/<workflow_execution_id>.plan.md` (platform filetype **`WORKFLOW_EXECUTION_PLAN`**).

**Reading a named plan (platform first, CLI ≥ 0.1.32):** When the prompt names a plan file — `plan file: …`, `knowledge/workflow_plans/**/*.plan.md`, Continue Locally (`/testchimp continue working on the workflow execution id - <id>. plan file: <path>`), or `/testchimp implement <plan.md>` — **fetch from the platform before the repo**:

1. Call MCP/CLI **`get-plans-support-file`** with `filePath` relative to the mapped plans root (strip a leading `plans/` if present).
2. If `found: true` and `content` is non-empty, write it to the mapped local path (create parent dirs as needed). **That is the plan of record**, even if a local file already exists (UI edits may not be committed).
3. If `found: false` or the tool is unavailable, fall back to reading the repo file.
4. Reuse the `workflow_execution_id` from the path/prompt — **do not mint a second ULID**.

**Hard sequence (blocking):**

1. **Open the run (BLOCKING):** reuse `--workflow-execution-id` / `workflow-execution-id:` if present; else mint a ULID with **`npx --yes ulid`**. Immediately call **`report-agent-action`** with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity` / `workflowId` = catalog id. A plan upsert alone does **not** create a platform workflow execution.
2. **Plan (local file required):** write the plan markdown to disk (create parent dirs). Do not skip the local write even when upserting.
3. **Upsert to platform (BLOCKING):** **`upsert-plans-support-file`** with `filePath` relative to the mapped plans root and `content` = full markdown (**same bytes as the local file**). Prefer canonical **`.plan.md`**. Do not start Execute until this succeeds. When `PlanApproved` is still pending, the platform parks the execution as **`PLANNED`**.
4. **Seek approval** (order):
   - **`--mode=non-interactive`** → do not pause; set `PlanApproved: yes`, `ApprovedBy: auto`, **re-upsert (blocking)**, Execute, then **open a PR** when there are commits.
   - Else if the prompt says the plan was **user-approved after a prior planning run** (platform plan-Approve re-invoke) → set `PlanApproved: yes`, `ApprovedBy: platform-user`, **re-upsert (blocking)**, Execute.
   - Else if policy **`allow-execute-without-approval: true`** → set `PlanApproved: policy-non-interactive`, **re-upsert (blocking)**, Execute.
   - Else → **pause** for explicit user approval. On consent, before any Execute: set `PlanApproved: yes` locally, then **`upsert-plans-support-file` again (BLOCKING)**. That re-upsert moves **`PLANNED` → `PLAN_APPROVED`**. Chat consent alone does not update launchpad.
   - **Cloud plan-only:** when the prompt omits `--mode` and says **stop after plan upsert**, write + upsert, then **stop**.
5. **Execute:** only after step 4's approved re-upsert. Reuse the same `workflow_execution_id`. On mutating CRUDs pass inline **`agentTraceability`**.
6. **Report (BLOCKING before "done"):** Run **[Report workflow execution](references/policies-and-traceability.md#report-workflow-execution)**: reconcile ledger → emit any missing mutation reports → **`ACTION_COMPLETED`** (or **`ACTION_FAILED`**) with `entity_type: WORKFLOW` and `entity_identity: <workflow_id>`. Nested subflows skip their own completion; the parent closes once. Plan-only / stop-after-upsert invokes do **not** complete.

**Required frontmatter** (preserve agent keys):

```yaml
---
workflow_id: <catalog-id>
workflow_execution_id: <ulid>
LastRunOnCommit: <git-sha>
PlanApproved: pending              # pending | yes | no | policy-non-interactive
ApprovedBy:                        # omit until approved; "auto" when --mode=non-interactive
---
```

Optional: `ExecuteStatus: pending|in_progress|complete`. Keep a done/not-done checklist in the body. Nested subflows reuse the parent plan path and ULID. Legacy paths (pre-1.0.7): `knowledge/branch_test_plans/branch_<slug>.md` and `knowledge/evolve_plans/plan_<date>_<nn>.md` may still exist. Prefer `workflow_plans/` for new runs; do not invent a third layout.

Full contract: [`policies-and-traceability.md`](references/policies-and-traceability.md).

**Environment provisioning contract:** persist the test-env strategy in **`plans/knowledge/policies/connect-to-test-env.policy.md`** (`## Local Agent` for authoring; `## CI / Cloud` for ChimpHands / GHA) and call **`upsert-policy`**; read `ai-test-instructions.md` → `## Environment Provision Strategy` only when that file already exists, and never create it for env connectivity. During **`/testchimp test`** / **`evolve`**, reading the resolved policy is a **hard prerequisite** before Analyze/Plan and again before Execute. Backend / seed changes: restart or reprovision the app-under-test (local tear-down/bring-up; cloud: commit and push before reprovision). See [`seeding-endpoints.md`](references/seeding-endpoints.md) and [`environment-management.md`](references/environment-management.md).

## References (this skill)

| Path | Purpose |
|------|---------|
| [`references/restricted-git-sync.md`](references/restricted-git-sync.md) | CI integration key, sync behaviour, upgrade to full git |
| [`references/release-branch.md`](references/release-branch.md) | Set the release branch once git sync is wired |
| [`assets/policies/run-qa.policy.md`](assets/policies/run-qa.policy.md) | Default `run-qa` policy |
| [`assets/policies/upkeep.policy.md`](assets/policies/upkeep.policy.md) | Default `upkeep` policy |
| [`assets/policies/create-release.policy.md`](assets/policies/create-release.policy.md) | Seed `create-release` / `test-release` policy |
| [`assets/policies/run-perf-tests.policy.md`](assets/policies/run-perf-tests.policy.md) | Seed `run-perf-tests` policy |
| [`references/auth-flows.md`](references/auth-flows.md) | Auth/OTP/MFA decision ladder |
| [`assets/bot/grok-template.json`](assets/bot/grok-template.json) / [`CHANGELOG.md`](assets/bot/CHANGELOG.md) | Bonobi Grok Bot template + changelog |
| [`assets/template_playwright.config.js`](assets/template_playwright.config.js) | Web Playwright config |
| [`assets/template_mobile_mobilewright.config.ts`](assets/template_mobile_mobilewright.config.ts) | Mobile Mobilewright config |
| [`assets/template_multi_platform_playwright.config.js`](assets/template_multi_platform_playwright.config.js) | Multi-platform web + api |
| [`assets/template_multi_platform_mobilewright.config.ts`](assets/template_multi_platform_mobilewright.config.ts) | Multi-platform native matrix |

Also: [`preamble-details.md`](references/preamble-details.md) and [`mcp-tool-catalog.md`](references/mcp-tool-catalog.md).

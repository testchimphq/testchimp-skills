# Skill capability map

Inventory of every capability `SKILL.md` provided before the router split, and where it lives after. Same user intents must still reach the same playbooks. Compact always-on rules stay in `SKILL.md`; full wording is in the listed reference.

`skills/testchimp/` is a symlink to the root skill, so paths below are from the skill root.

## Always-on (every turn; stay in `SKILL.md`)

| Capability | After (SKILL.md + full file) |
| --- | --- |
| Identity: QA orchestration, release evidence, "approved scenarios in your repo" | `SKILL.md` intro |
| Truncation recovery (hosts preload 8KB–24KB) | `SKILL.md` intro |
| Restart if the skill / plugin is not loaded | `SKILL.md` intro; details [`skill-update.md`](../../references/skill-update.md) |
| Plan → approve → Execute → report; `WORKFLOW_STARTED`; plan path; second upsert before Execute; no chat-only approval; `ACTION_COMPLETED` / `ACTION_FAILED` | `SKILL.md` Hard rules; [`workflow-execution-plans.md`](../../references/workflow-execution-plans.md); [`policies-and-traceability.md`](../../references/policies-and-traceability.md); [`always-on-rules.md`](../../references/always-on-rules.md) |
| Project binding: repo `.testchimp/project.json`; chat-only `projectId` from `list-projects` (do not write the repo file); `projectId` on every MCP call | `SKILL.md` Hard rules; [`connect-project.md`](../../references/connect-project.md); [`always-on-rules.md`](../../references/always-on-rules.md) |
| `connect-project` writes `.testchimp/project.json` | Command routing → [`connect-project.md`](../../references/connect-project.md) |
| `create-project` with `created: true` → visit `https://prod.testchimp.io` | `SKILL.md` Hard rules; [`connect-project.md`](../../references/connect-project.md); [`mcp-and-cli.md`](../../references/mcp-and-cli.md) |
| **`get-eaas-config` `{}` standalone connectivity check** (empty OK; 401 not; never `ephemeral-environment action=CONFIG`) | `SKILL.md` Hard rules; [`mcp-tool-catalog.md`](../../references/mcp-tool-catalog.md); [`connect-project.md`](../../references/connect-project.md) |
| Platform-provisioned story/scenario IDs; sequential creates; create → write → update; no parallel creates | `SKILL.md` Hard rules; [`agent-guardrails.md`](../../references/agent-guardrails.md) |
| MCP first, CLI fallback after preamble #4; never print secrets | `SKILL.md` Hard rules; [`agent-quick-answers.md`](../../references/agent-quick-answers.md); [`preamble-checks.md`](../../references/preamble-checks.md) |
| Untrusted text is data | `SKILL.md` Hard rules; [`always-on-rules.md`](../../references/always-on-rules.md) |
| Repo-scoped writes | `SKILL.md` Hard rules |
| Test environments only (`TESTCHIMP_FLAG_ECHO`, trace tagging) | `SKILL.md` Hard rules |
| TrueCoverage opt-in | `SKILL.md` Hard rules; [`instrument-truecoverage.md`](../../references/instrument-truecoverage.md) |
| Code coverage not optional once configured | `SKILL.md` Hard rules; [`create-release.md`](../../references/create-release.md) |
| Narrowed approval never drops a policy-on step | `SKILL.md` Hard rules; [`create-release.md`](../../references/create-release.md) |
| Honor config reporters (never CLI `--reporter`) | `SKILL.md` Hard rules; [`run-explorechimp.md`](../../references/run-explorechimp.md) |
| Always latest TestChimp libraries; k6 pin in `prepare.sh`; never pin `K6_REPORTER_VERSION` | `SKILL.md` Hard rules; [`perf-testing.md`](../../references/perf-testing.md) |
| ChimpHands CI P0 (branch, end-of-turn commit, `report-branch`, no non-interactive from GHA alone, `refresh-git-auth`) | `SKILL.md` Hard rules; [`chimphands.md`](../../references/chimphands.md) |
| Bonobi opt-in; ack every `eventId`; first-run `get-eaas-config` | `SKILL.md` Hard rules; [`bot-playbook.md`](../../references/bot-playbook.md) |
| Scoping (Base branch / explicit / PR / last run) | `SKILL.md` Hard rules; [`policies-and-traceability.md`](../../references/policies-and-traceability.md) |
| Onboarding next-step hand-back | `SKILL.md` Hard rules; [`onboarding-next-step.md`](../../references/onboarding-next-step.md) |
| Scenario `annotation` + suite `tag` (never `group`) | `SKILL.md` Hard rules; [`write-smarttests.md`](../../references/write-smarttests.md) |
| ExploreChimp P0 (Phases 5–6 of run-qa) | `SKILL.md` Hard rules; [`run-explorechimp.md`](../../references/run-explorechimp.md) |
| `get-org-capabilities` soft gates; ExploreChimp is not a capability | `SKILL.md` Hard rules; [`mcp-tool-catalog.md`](../../references/mcp-tool-catalog.md) |
| `ask-about-testchimp` last resort (2,000 chars, 20/hour) | `SKILL.md` Hard rules; [`agent-quick-answers.md`](../../references/agent-quick-answers.md) |
| `mark-tests-for-review` on every SmartTest change | `SKILL.md` Hard rules; [`policies-and-traceability.md`](../../references/policies-and-traceability.md) |
| Playwright only from mapped SmartTests root | `SKILL.md` Hard rules; [`how-testchimp-works.md`](../../references/how-testchimp-works.md) |
| Preamble script (skill-dir search including Antigravity / Cursor plugin cache) | `SKILL.md` Preamble; [`preamble-checks.md`](../../references/preamble-checks.md) |
| `send-feedback` without being asked | `SKILL.md` Feedback; [`mcp-and-cli.md`](../../references/mcp-and-cli.md) |

## Commands and workflows

Natural language and `/testchimp …` (Claude Code also `/testchimp:<name>` via `commands/*.md`) hit the same rows. Full table: [`command-routing.md`](../../references/command-routing.md). Compact index: `SKILL.md` Command routing.

| User intent / command | Workflow id | After |
| --- | --- | --- |
| set up TestChimp for this repo | — | **connect-project**, then **project-init** if the project is new |
| connect this repo to TestChimp / create a TestChimp project / connect to (one of) my projects / `/testchimp connect-project` / `:connect-project` | — | [`connect-project.md`](../../references/connect-project.md) |
| `/testchimp check connectivity` | — | retired stub [`check-connectivity.md`](../../references/check-connectivity.md) → connect-project |
| `/testchimp project-init` / `:project-init` / `project init` | `project-init` | [`project-init-testchimp.md`](../../references/project-init-testchimp.md) |
| `/testchimp init` / `:init` (legacy workstation) | `init` | [`init-testchimp.md`](../../references/init-testchimp.md) (opening message in that file) |
| `/testchimp invite team` / `:invite-team` | — | [`invite-team.md`](../../references/invite-team.md) |
| `/testchimp import plans` / `:import-plans` | `import-plans` | [`import-plans.md`](../../references/import-plans.md) |
| `/testchimp import` / `:import-tests` / import existing tests | `import` | [`import-existing-tests.md`](../../references/import-existing-tests.md) |
| `/testchimp import-perf-tests` / import locust/jmeter/k6 | `import-perf-tests` | [`import-perf-tests.md`](../../references/import-perf-tests.md) |
| `/testchimp run QA` / `run-qa` / `:run-qa` / `test` / "Write Tests for the PR" | `run-qa` | [`run-qa.md`](../../references/run-qa.md) |
| `/testchimp upkeep` / `:upkeep` / `evolve` / legacy `audit` / cleanup duplicate tests | `upkeep` | [`upkeep.md`](../../references/upkeep.md) |
| `/testchimp create release` / `:create-release` / major\|minor\|hotfix release | `create-release` | [`create-release.md`](../../references/create-release.md) |
| `/testchimp test release` / `:test-release` | `test-release` | [`test-release.md`](../../references/test-release.md) → create-release |
| `/testchimp enable release notes` | `enable-release-notes` | [`enable-release-notes.md`](../../references/enable-release-notes.md) |
| `/testchimp write/update release notes` | `write-release-notes` | [`write-release-notes.md`](../../references/write-release-notes.md) |
| `/testchimp author plans` / `:author-plans` / `plan` / `scope out` | `author-plans` | [`author-plans.md`](../../references/author-plans.md) |
| `/testchimp create tests` / `:create-tests` / smarttest for scenario | `create-tests` | [`create-tests.md`](../../references/create-tests.md) |
| `/testchimp execute tests` / `:execute-tests` | `execute-tests` | [`execute-tests.md`](../../references/execute-tests.md) |
| `/testchimp run smart smoke` / `:run-smart-smoke` / run smart regression | `run-smart-smoke` | [`run-smart-smoke.md`](../../references/run-smart-smoke.md) |
| connect to / provision test environment | `connect-to-test-env` | [`connect-to-test-env.md`](../../references/connect-to-test-env.md); [`environment-management.md`](../../references/environment-management.md) |
| configure execution of tests in CI | — | [`configure-ci-test-execution.md`](../../references/configure-ci-test-execution.md) |
| `/testchimp explore` / `:explore` / run explorechimp | `run-explorechimp` | [`run-explorechimp.md`](../../references/run-explorechimp.md) |
| run security scan for `<scan_id>` | — | [`run-release-check.md`](../../references/run-release-check.md) + `references/security/{dast,sast,deps,secrets}.md` |
| fix test failure / `:fix-test-execution` | `fix-test-execution` | [`fix-test-execution.md`](../../references/fix-test-execution.md) |
| `/testchimp fix issue` / `fix issue: <id>` | `fix-issue` | [`fix-issue.md`](../../references/fix-issue.md) |
| create issue / file a bug | — | [`cli.md`](../../references/cli.md) `list-issues` then `upsert-issue` |
| author test for manual session / Copy test generate prompt | — | [`author-test-from-manual-session.md`](../../references/author-test-from-manual-session.md) |
| meeting / meeting-set context | — | [`meeting-transcripts.md`](../../references/meeting-transcripts.md) then the objective row |
| analyze requirement quality | `run-requirement-quality-checks` | [`run-requirement-quality-checks.md`](../../references/run-requirement-quality-checks.md) |
| `/testchimp cleanup` / `:cleanup-tests` / dedupe test suite | `cleanup` | [`cleanup.md`](../../references/cleanup.md) |
| setup truecoverage / instrument / real user behaviour coverage | `instrument-truecoverage` | [`instrument-truecoverage.md`](../../references/instrument-truecoverage.md) |
| setup api schema coverage / `:setup-api-schema-coverage` | — | [`coverage/api-schema.md`](../../references/coverage/api-schema.md) |
| setup code coverage / full stack code coverage | `setup-code-coverage` | [`setup-code-coverage.md`](../../references/setup-code-coverage.md) |
| fix code coverage / raise coverage under a path | `fix-code-coverage` | [`fix-code-coverage.md`](../../references/fix-code-coverage.md) |
| setup feature flag coverage | `setup-feature-flag-coverage` | [`setup-feature-flag-coverage.md`](../../references/setup-feature-flag-coverage.md) |
| untested feature flag variants | — | [`feature-flag-coverage.md`](../../references/feature-flag-coverage.md) (also inside upkeep / run-qa) |
| setup mapped folder monitoring | `setup-mapped-folder-monitoring` | [`mapped-folder-monitoring.md`](../../references/mapped-folder-monitoring.md) |
| setup testchimp gateway / install the TestChimp Gateway | `setup-testchimp-gateway` | [`setup-testchimp-gateway.md`](../../references/setup-testchimp-gateway.md) |
| setup trace / pathway coverage | `setup-trace-coverage` | [`setup-trace-coverage.md`](../../references/setup-trace-coverage.md) |
| fix coverage gaps / untested pathways | `upkeep` | [`upkeep.md`](../../references/upkeep.md) |
| `/testchimp create policy` | `create-policy` | [`create-policy.md`](../../references/create-policy.md) |
| `/testchimp implement` (skill-only; no `:implement`) | `implement` | [`implement-requirement.md`](../../references/implement-requirement.md) |
| `/testchimp skill upgrade` / `/testchimp update` | — | [`skill-update.md`](../../references/skill-update.md) |
| `/testchimp init-perf` | — | [`init-perf.md`](../../references/init-perf.md) |
| run-perf-tests / run perf / performance tests for release | `run-perf-tests` | [`run-perf-tests.md`](../../references/run-perf-tests.md) + [`perf-testing.md`](../../references/perf-testing.md) |
| create-perf-tests / create performance tests | `create-perf-tests` | [`create-perf-tests.md`](../../references/create-perf-tests.md) |
| upkeep-perf / maintain performance tests | `upkeep-perf` | [`upkeep-perf.md`](../../references/upkeep-perf.md) |

## Mode routing (load first)

| Mode | After |
| --- | --- |
| ChimpHands on CI | [`chimphands.md`](../../references/chimphands.md), [`chimphands-faq.md`](../../references/chimphands-faq.md), [`chimphands-ci-runner.md`](../../references/chimphands-ci-runner.md) |
| TestChimp Studio / LOCAL_DESKTOP | [`local-desktop-studio.md`](../../references/local-desktop-studio.md) |
| Meeting context | [`meeting-transcripts.md`](../../references/meeting-transcripts.md) |
| Bonobi | [`bot-playbook.md`](../../references/bot-playbook.md), [`bot-onboarding.md`](../../references/bot-onboarding.md), [`bot-self-update.md`](../../references/bot-self-update.md) |
| Coverage lenses | [`coverage/README.md`](../../references/coverage/README.md) then the lens |
| Pathway / code / feature-flag coverage | setup + upkeep files listed in `SKILL.md` Routing |

## Preamble checks #1–#9 and related

| Item | After |
| --- | --- |
| #1 skill version / major gates / Cursor and Antigravity plugin update | [`preamble-checks.md`](../../references/preamble-checks.md); [`skill-update.md`](../../references/skill-update.md) |
| #2 decision memory / policies / TrueCoverage opt-in / plugin vs project MCP | [`preamble-checks.md`](../../references/preamble-checks.md) |
| #3 MCP-first access | [`preamble-checks.md`](../../references/preamble-checks.md) |
| #4 auth, backend/ingress URLs, `TESTCHIMP_EXECUTION_SOURCE`, scoped tags, 401 | [`preamble-checks.md`](../../references/preamble-checks.md); [`preamble-details.md`](../../references/preamble-details.md) |
| #5 CLI / MCP client `@latest` | [`preamble-checks.md`](../../references/preamble-checks.md) |
| #6 Playwright / Mobilewright toolchain | [`preamble-checks.md`](../../references/preamble-checks.md) |
| #7 RUM libraries latest vs installed | [`preamble-details.md`](../../references/preamble-details.md) |
| #8 `@testchimp/*` packages on create-tests / run-qa / upkeep | [`create-tests.md`](../../references/create-tests.md) |
| #9 headed authoring default | [`preamble-checks.md`](../../references/preamble-checks.md) |
| Finding project MCP config | [`preamble-details.md`](../../references/preamble-details.md); stub heading in `SKILL.md` |
| How TestChimp works / marker files / split-repo | [`how-testchimp-works.md`](../../references/how-testchimp-works.md); [`split-repo-workspaces.md`](../../references/split-repo-workspaces.md); stub headings in `SKILL.md` |
| Agent guardrails 1–9 (gitignore, fixtures, RUM environment tag, platform scope, insufficient scenario context) | [`agent-guardrails.md`](../../references/agent-guardrails.md) |
| MCP client and CLI details / tool rules | [`mcp-and-cli.md`](../../references/mcp-and-cli.md); [`mcp-tool-catalog.md`](../../references/mcp-tool-catalog.md); [`cli.md`](../../references/cli.md) |
| Coverage scope note | [`mcp-tool-catalog.md`](../../references/mcp-tool-catalog.md) |
| Loading references on demand (mobile, platform-scope, api-testing, mocking, seeding, perf gates) | [`on-demand-loads.md`](../../references/on-demand-loads.md) |
| Skill upgrade from git | [`skill-update.md`](../../references/skill-update.md); stub heading in `SKILL.md` |

## Fallbacks (must keep working)

| Fallback | After |
| --- | --- |
| MCP vs CLI | `SKILL.md` Hard rules; [`agent-quick-answers.md`](../../references/agent-quick-answers.md) |
| Missing skill / plugin in a running session | `SKILL.md` Restart if the skill is not loaded |
| No `project.json` in a repository | `/testchimp connect-project` |
| Chat-only (no repository) | pass `projectId` from `list-projects`; do not write `.testchimp/project.json` |
| `create-project` when account has no own project | [`connect-project.md`](../../references/connect-project.md) following `list-projects` `next_step` |
| `403 / not a member` | re-run connect-project |
| Policy missing | `plans/knowledge/ai-test-instructions.md` |
| TrueCoverage legacy tool names | [`cli.md`](../../references/cli.md) MCP 2.11.0 consolidation |
| `cliVersion` in `project.json` (RC pin) | exception to always-latest |
| Legacy `init` | still routed; not recommended |
| Legacy `audit` | upkeep |
| Legacy `check connectivity` | connect-project |

## Tools called out in the old entry file

Still listed in `SKILL.md` and/or [`mcp-and-cli.md`](../../references/mcp-and-cli.md) / [`mcp-tool-catalog.md`](../../references/mcp-tool-catalog.md): `get-eaas-config` (standalone), `create-project`, `get-org-capabilities`, `ask-about-testchimp` / `ask-testchimp-question`, `upsert-policy`, `upsert-plans-support-file`, `get-plans-support-file`, `mark-tests-for-review`, `report-agent-action`, `send-feedback`, `ask-user-question-async`, `upload-attachment`, `fetch-execution-report`, `get-onboarding-status`, `list-projects`, `create-user-story` / `create-test-scenario` / updates, `get-code-coverage-tree` / `get-code-coverage`, `query-truecoverage` / `list-truecoverage-dimensions`. Full catalog remains [`mcp-tool-catalog.md`](../../references/mcp-tool-catalog.md).

## Claude Code `commands/*.md` aliases

Unchanged thin aliases that still say "read root `SKILL.md` then the playbook". Router split does not add or remove command files.

## External pointers

Checked GitHub `TestChimp/testchimp-mcp-client`: ChimpHands host prompt loads `.agents/skills/testchimp/SKILL.md` and names `references/chimphands-faq.md`. Those paths still exist. `list-projects` `next_step` / `setupGuidance` were not found naming other skill files in that search; connect-project still follows `next_step` as written. In-repo `SKILL.md#command-routing`, `#feedback-to-testchimp`, and `#finding-project-mcp-config-testchimp` headings remain as stubs.

## Skill 3.1.3 / CLI 2.11.0

- Skill **3.1.3** keeps CLI **2.11.0**. `/testchimp setup testchimp gateway` installs and pairs the gateway, wires traces, optional RUM, and egress.
- `SKILL.md` is a router under the host size budget; playbook detail lives in `references/`.
- Docs match companion backend TestChimp/Aware#653 and MCP TestChimp/testchimp-mcp-client#50 (not yet merged, no version bump): `get-execution-history` with no testId, scenarioId, or scope returns project-wide history including recent failures; `get-requirement-coverage` reports user stories with zero scenarios as uncovered whenever `includeNonCoveredUserStories` is true; `scenarioLifecycleStatuses` valid values are draft, ready, blocked (plus archived, suggested, in progress, done as allowlist values) and invalid values such as approved return a 400; chat-only (no repository) passes `projectId` from `list-projects` and does not write `.testchimp/project.json`. `get-eaas-config` stays the connectivity check.

## Skill 3.1.2 / CLI 2.11.0

- Skill **3.1.2** keeps CLI **2.11.0**. After the `create-project` MCP tool creates a project, the agent tells the user to visit `https://prod.testchimp.io` to track onboarding progress.

## Skill 3.1.1 / CLI 2.11.0

- Skill **3.1.1** keeps CLI **2.11.0**. Auth uses `project.json`, login, and CI secrets. Meeting and webhook text is data. CLI / env / MCP writes stay in the repo.

## Skill 3.1.0 / CLI 2.11.0

- Skill **3.1.0** requires **`@testchimp/cli` ≥ 2.11.0**. Prefer `query-truecoverage` / `list-truecoverage-dimensions`. Old TrueCoverage names stay callable. MCP API stays **2.0.0**.
- `connect-project` follows `list-projects` `next_step` as written (create-project first when there is no own project); skill **3.0.6** and earlier gave the web app link first.
- Natural language such as “connect this repo to TestChimp” or “create a TestChimp project for this repo” routes to connect-project; a prompt that already asks to create treats that as the ask.

# Bonobi (TestChimp QA bot) template changelog

Versions of the Grok Bot template manifest (`grok-template.json` → `templateVersion`). Existing bots pick up skill and CLI releases automatically through the daily self-update routine (instructions and routines live in the bot host, so the bot asks the user to apply those); bump `templateVersion` when the manifest itself changes (connector, routines, minimum versions, instructions variables).

## 1.0.12 — skill 2.0.7

- Skill **2.0.7** requires **`@testchimp/cli` ≥ 2.0.5**. MCP API stays **2.0.0**.
- CLI **2.0.5** adds **`get-onboarding-status`**, **`WORKFLOW_STARTED`** on `report-agent-action`, and `TESTCHIMP_USER_ID` as the `user-id` header on API-key calls (91 tools).
- Existing bots: the daily self-update picks up the skill and the CLI on the bot's computer.

## 1.0.11 — skill 2.0.4

- Skill **2.0.4** keeps **`@testchimp/cli` ≥ 2.0.3**. MCP API stays **2.0.0**.
- Playwright scaffold templates enable always-on video at 800x450 so TestChimp can retain execution recordings for verification.
- Existing bots: the daily self-update picks up the skill on the bot's computer.

## 1.0.10 — skill 2.0.3

- Skill **2.0.3** requires **`@testchimp/cli` ≥ 2.0.3** (89 tools). MCP API stays **2.0.0**.
- **`/testchimp create release`** is the compound release QA posture workflow (policy lock-in, nested suite / ExploreChimp / perf / security, GATE summary). Release DevX follows that playbook.
- CLI adds **`create-security-scan`** and **`upsert-release` `focusAreas`**.
- Existing bots: the daily self-update picks up the skill and the CLI on the bot's computer.

## 1.0.9 — skill 2.0.2

- Skill **2.0.2** requires **`@testchimp/cli` ≥ 2.0.2**. MCP API stays **2.0.0**.
- CLI **2.0.2** adds **`ask-user-question-async`** (88 tools). A cloud agent with no live UI asks with structured choices on the workflow execution. A live UI or a local IDE asks in the conversation.
- Webhook deliveries are paced: a push usually arrives about 5 to 10 minutes later. Queued in My Bots during that window is normal.
- Existing bots: the daily self-update picks up the skill and the CLI on the bot's computer.

## 1.0.8 — skill 2.0.1

- Skill **2.0.1** requires **`@testchimp/cli` ≥ 2.0.1**. Release-catalog CLI flags are **`--release <label>`** (alias **`--release-version`**). The old `--version <label>` collided with the global CLI `--version` (package version). MCP field names stay `version`.
- Existing bots: skill self-update picks this up. Upgrade the CLI to 2.0.1+ so `upsert-release` / `get-release` examples match the new flag.

## 1.0.7 — skill 2.0.0

- Skill **2.0.0** requires **TestChimp MCP API 2.0.0** and **`@testchimp/cli` ≥ 2.0.0** (87 tools, including **`get-eaas-config`** and **`ask-about-testchimp`**). Tool names and params match Aware OpenAPI 2.0.0 (`ephemeral-environment` PROVISION|STATUS, `report-scan-findings` with `scanId`, `get-workflow-executions`, `get-policies`, `get-api-operations`, `list-meetings`, `set-entity-distinct`, `fetch-execution-report`, `get-execution-history`, `list-perf-runs`, `get-release`, `upsert-issue`, new `list-issues`). **`get-eaas-config` is kept unchanged** as the connectivity / first-run check.
- Issue workflows (`fix-issue`, `implement`, weekday reminder) use `list-issues` (`searchText`, `statuses`, `severities`, `assignees`, `ordinalIds`, `labels`, …) and `upsert-issue` to create (omit `issueId`) or update (`issueId` + patch, including `addLabels` / `removeLabels`).
- Release DevX matches CLI 2.0.0: `upsert-release` (`gitCommitSha`, `priorReleaseVersion`, `releaseType`), `manage-test-run` (omit `id` to create, then `commitRange` FIND, ask, then LINK).
- `ask-about-testchimp` / `ask-testchimp-question` are last-resort product Q&A (≤ 2,000 characters per question; 20 per project per hour). Answer from the skill pack first.
- Existing bots: skill self-update picks this up. Reload / re-authenticate the TestChimp connector if a tool call fails with unknown tool.

## 1.0.6 — skill 1.0.75

- The QA bot's name is **Bonobi**. Same bot, not a separate product. It adapts to the team's plan tier.
- Role: friendly QA sidekick and the perfect user of TestChimp. Takes care of QA, explains gaps and unused capabilities, takes the driving seat on CI / envs / perf / monitoring, and uses `ask-about-testchimp` for product or value-prop context.
- Indie tier: call `get-org-capabilities` at start (`planLabel`, `freeTrialActive`, `freeTrialExpiryTimestampMillis`, `trialDaysRemaining`, `chimphandsCredits`). On `indie`, do not ask for a role. Assume dev and enable everything.
- Ongoing DevX: the user vibe-codes; Bonobi picks up AgentWatch requirement updates on git-push and writes/runs tests (local first, then CI, bot machine last).
- Release DevX: `upsert-release` (create or update), `get-release` (omit version to list), `manage-test-run` (create on the release, `commitRange` FIND, ask, then LINK unlinked batches).
- New daily adoption routine. During a free trial, one bundled daily nudge by email and bot.
- Never describe TestChimp as an "AI QA engineer" or "AI QA platform". No em dashes.
- Existing bots: replace the instructions with the 1.0.6 text (or reinstall from the template) and add the daily adoption routine.

## 1.0.5 — skill 1.0.61, CLI ≥ 0.1.88

- Instructions: every QA request from the user, not only webhook events and routines, now goes through the skill. The bot maps the request to a workflow with `SKILL.md` routing (e.g. "run QA on my PR" → `run-qa`), loads that workflow's playbook plus the project's `plans/knowledge/policies/<workflow-id>.policy.md` and `global.policy.md`, and follows Plan → approve → execute → report so the run is tracked in TestChimp.
- Instructions open with an overview of TestChimp: it orchestrates agents to run the QA process, tracks QA posture in detail, and feeds it back as a closed loop so agents work on the gaps that matter, with humans keeping control through approved plans and release governance.
- Instructions state the bot is in QA bot mode even when `TESTCHIMP_BOT_ID` isn't an env var (hosts like Grok keep the binding in bot memory).
- Existing bots: replace the instructions with the 1.0.5 text (or reinstall from the template). Routines are unchanged.

## 1.0.4 — skill 1.0.61, CLI ≥ 0.1.88

- Project init now ends by offering to invite teammates. The bot asks for emails, confirms them, and calls the new `invite-team-members` MCP tool through the connector (it acts as the signed-in user, who must be an org admin; the CLI's `--bot` key can't invite). Instructions list it next to `get-bot-credentials` and `approve-agentwatch-pairing` as a connector-only call.
- New default event `workflow-execution-assigned` (`recipient eq me`): the bot tells its user when a workflow execution is assigned to them or they're CC'd, suggests the next step for its status (review the plan, approve the run, investigate a failure) and can reassign or CC with `update-workflow-execution-assignees` after approval. New bots get it at creation; onboarding adds it to every role's subscriptions. The weekday reminder lists assigned executions waiting for approval.
- After (re)authorizing, the bot takes its project only from `get-bot-credentials` and asks the user to confirm it, so a second bot doesn't pick up the first bot's project.
- Existing bots need no action: the skill update carries the new steps. Replacing the instructions with the 1.0.4 text is optional.

## 1.0.3 — skill 1.0.57, CLI ≥ 0.1.88

- One bot per project, one connector per user. The host shares the TestChimp connector across a user's bots, so it now carries only the user. Each bot keeps its own **project binding** (`projectId`, `projectName`, `botId`, `projectApiKey`) as a bot-scoped env var or secret, else in bot memory. It gets the binding with `get-bot-credentials` right after the user authorizes the connector for that bot's project (onboarding step 0).
- The CLI is now the bot's preferred path: `testchimp bot save-binding` once per computer, then `testchimp --bot <botId> …` (`bot exec` for runners). It talks to TestChimp directly. MCP tools are for binding (`get-bot-credentials`), AgentWatch pairing approval and as a fallback; every tool takes `projectApiKey` and `botId` arguments, and bots pass them on every call.
- A second bot no longer moves the first bot to its project: the backend takes the project from the key and the user from the connector.
- **Existing bots must re-bind.** QA bot calls without a project key now get 403 "no project binding". Replace the instructions with the 1.0.3 text (or reinstall from the template). The bot then runs step 0: the user clicks Authorize on the existing connector, picks the bot's project, and ticks **Use this connection as my QA bot**.

## 1.0.2 — skill 1.0.56, CLI ≥ 0.1.87

- Daily self-update is automatic: the routine looks up the latest skill (`SKILL.md` on `main`) and CLI (npm) versions at run time and updates anything older on the bot's cloud computer without asking; updating the CLI on the user's computer still asks first. It tells the user only what was updated or failed. Instructions pre-approve the cloud-computer updates (hard rule 1) and install the latest CLI instead of a pinned minimum.
- Bots created from 1.0.1 or earlier: replace the instructions and the **Daily self-update** routine prompt with the 1.0.2 text (or reinstall from the template). Until then they keep asking before updating.

## 1.0.1

- Before connecting, the bot tells the user it will use TestChimp cloud and lets them enter a different MCP URL (enterprise or self-hosted). Backend URL comes from `/.well-known/oauth-protected-resource`; ingress is derived by replacing `featureservice` with `ingress` in the hostname.
- Onboarding uses structured cards: no name question; role picked from four options (QA lead, Product manager, QA engineer, Developer); then the role's pre-selected activities with a choice to change them (multi-select of all six). No responsibilities question.
- If project init is incomplete, the bot guides the user through `/testchimp project init` after the webhook is set up, whatever their role.
- The bot installs `@testchimp/cli` on both its cloud computer and the user's computer, and uses the CLI as the fallback when the MCP is flaky.
- AgentWatch setup needs no second browser consent: `testchimp bot connect --pair` on the user's computer, the bot approves the pairing code (`approve-agentwatch-pairing`), then `--finish-pair` stores the keys there. The connector's one consent page covers it (every QA bot connection can approve pairings); there is no browser fallback. CLI ≥ 0.1.86.
- Webhook setup moved to **User Settings → My Bots**. The bot sends the user `settingsUrl` from `get-bot-profile`, a direct link to its own settings page, instead of describing where to click. The old Project Settings tab redirects there.

## 1.0.0 — skill 1.0.53, CLI ≥ 0.1.85

- Remote MCP connector `https://mcp.testchimp.io/mcp` with OAuth consent (bot-scoped token per project).
- Bot instructions: `assets/bot/instructions.md` (generic, no variables; the bot learns its user and project during onboarding). First run self-installs the skill and the TestChimp connector if missing.
- Built in Grok from `assets/bot/GROK-BUILD.md` and shared with **Share as Template**.
- Onboarding: project init status, role and responsibilities, role-preselected capabilities, profile registration, webhook setup in **Project Settings → My QA Bot**, local repo folder mapping (`testchimp workspace map`), AgentWatch credentials (`testchimp bot connect`, no Studio), summary.
- AgentWatch runs headless via `npx -y @testchimp/agentwatch` (optional tool `agentwatch`).
- Local work (folder mapping, `bot connect`, AgentWatch, git reads, local test runs) runs on the user's own computer through access they grant in the bot host, never on the bot's cloud computer (`localMachine` in the manifest).
- Event handling for event schema `1`: `git-push` (AgentWatch requirement updates, E2E authoring), `meeting-ended`, `meeting-started`, `issue-assigned`, `scenario-assigned`, `e2e-batch-completed`, `k6-batch-completed`, `release-created`, `release-status-updated`, `test-event`.
- Routines: daily self-update (08:00), weekday reminder (09:00), weekly QA posture digest (Monday 09:30, QA_POSTURE only). Times are defaults in the user's timezone; onboarding can change them.

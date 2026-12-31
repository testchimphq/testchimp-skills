# /testchimp init (legacy)

**Legacy / soft-retired.** New setups use **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)) per developer; TestChimp no longer suggests init. Run this playbook only when the user asks for `/testchimp init` explicitly (for example to wire a local test environment on a new machine).

**Per developer / workstation** — confirm the TestChimp MCP connection, confirm runner login, and wire a **local test environment** for authoring. Runs even when project init is incomplete; offer to continue remaining project-setup gaps via [`project-init-testchimp.md`](./project-init-testchimp.md).

**Claude Code plugin command:** **`/testchimp init`**. The `/` menu alias is **`/testchimp:init`**. Do **not** tell users to run `/testchimp:testchimp init`. Other hosts: **`/testchimp init`**.

**Project-level setup** (folder mapping, CI, shared test env, imports) → **`/testchimp project-init`** / **`/testchimp:project-init`** / **`/testchimp project init`** ([`project-init-testchimp.md`](./project-init-testchimp.md)). One person runs that once per project. Every other teammate then runs only init.

---

## Opening message (required)

When the user runs **`/testchimp init`** or **`/testchimp:init`**, the **first substantive message to the user** must set expectations: what init delivers, what they do after init, and the recommended day-to-day flow (**`/testchimp run QA`** after each PR; **`/testchimp create release`** when shipping). **Then** continue with the [Workstation gate](#workstation-gate-always-first) below (after the Preamble checks in `SKILL.md`) and the rest of this playbook.

**Include the following substance** (adapt wording slightly for tone; keep meaning):

- **During init** (this machine), TestChimp confirms the **MCP connection** (hosted/plugin OAuth via the host MCP UI, or a project MCP file), verifies API connectivity against the signed-in project, and wires **your local test environment** for authoring. **One-time project setup** (folder mapping, shared env strategy, CI) is **`/testchimp project init`** (hyphenated **`/testchimp project-init`** also routes here; Claude Code `/` menu: **`/testchimp:project-init`**) — see [`project-init-testchimp.md`](./project-init-testchimp.md). ChimpHands or a lead dev runs it once per repo.
- **After setup**, the user mainly runs **`/testchimp run QA`** (synonym **`/testchimp test`**) when they finish a PR and want it tested.
- **Ongoing**, the agent runs the full QA workflow (say in first person when addressing the user: *I will run the complete QA workflow* — author tests for relevant scenarios, author missing test plans for the PR, adjust QA infrastructure as needed — seed endpoints, TrueCoverage instrumentation via **`/testchimp instrument`**, fixture updates, find coverage gaps and address them).
- **When creating a release**, run **`/testchimp create release`** — lock release QA policy, ensure the catalog release exists, run **`coverage release-scan`** when code coverage is already configured and the org has `CODE_COVERAGE`, ensure suite execution for that cut (CI or local), nest ExploreChimp / perf / security per policy, and summarise GATE + QA posture ([`create-release.md`](./create-release.md)).
- **When testing a release already created on the platform**, run **`/testchimp test release <label>`** — same compound path as create-release (idempotent ensure-exists); local agents check out the release branch + commit first ([`test-release.md`](./test-release.md)).
- **Suite maintenance** (optional, not the ship loop): **`/testchimp upkeep`** (synonym **`/testchimp evolve`**) closes coverage gaps, fixes recently failing tests, cleanup, and TrueCoverage instrumentation ([`upkeep.md`](./upkeep.md)).
- If the user declines a tool call, continue to the next step. Do not stall.

**Always** share this doc link for a short overview of what TestChimp enables: [QA on Autopilot (TestChimp + Claude)](https://docs.testchimp.io/qa-autopilot-claude/intro).

---

## Workstation gate (always first)

**Plugin / extension already installed:** the host already registered `https://mcp.testchimp.io/mcp`. Do **not** write a second TestChimp server into the project's MCP file. One global URL, one sign-in. The project is the one the user picked on the OAuth consent screen.

**Host MCP sign-in** (when tools are missing or need re-auth):
- **Claude Code:** **`/mcp`** → **`plugin:testchimp:testchimp`** (or the TestChimp server) → **Authenticate**.
- **Cursor / Gemini CLI / Codex / Kiro / others:** the host’s MCP panel for the TestChimp server → Authenticate / reconnect.
- On the consent page they pick the TestChimp project for **this** repo and leave **Use this connection as my QA bot** **unticked** (that box is for Grok Bot). Then stop and wait — do not invent a project-level MCP file.

1. **MCP connection**
   - If TestChimp MCP tools are already available in the session (plugin server, Studio `.testchimp/mcp.json`, or a working remote `url`), keep that connection.
   - If tools are missing, return **401**, or the server shows as needing authentication: tell the user to complete **Host MCP sign-in** above.
   - If the plugin is not installed and no TestChimp server exists, offer the setups below; **plugin / remote OAuth is the default**:
     - **Remote MCP (OAuth):** see [Remote MCP (OAuth) setup](#remote-mcp-oauth-setup). Nothing to paste.
     - **TestChimp Studio:** map the folder in Studio. Nothing to paste.
     - **Never configure both** a project stdio server and a remote TestChimp server in the same project MCP file.
2. **Identify the linked project** — read `projectId` from `.testchimp/project.json`, or call **`list-projects`** / **`get-eaas-config`**. Tell the user the **`projectName`** / **`projectId`**. If there is no `project.json`, run **`/testchimp connect-project`**.
3. **Detect a project mismatch (blocking)** — the plugin MCP is user-level. If this repo belongs to a different project, every tool call will hit the wrong one. Compare:
   - **`<repo>/.testchimp/project.json`** `projectId` (when the file exists)
   - **`get-git-folder-mapping`**: `repository` / `repository_full_name` against this repo's remotes (`git remote -v`, `owner/repo`)
   - On-disk **`.testchimp-plans`** / **`.testchimp-tests`** markers that already map this tree, while the signed-in project's folder mapping points at a different repo
   If any of those disagree with the repo's `projectId`, **stop**. Tell the user this repo is bound to **project A** while this session's mapping is **project B**. They must re-run **`/testchimp connect-project`** and pick **this** repo's project. Do not write a `?projectId=` URL or a second server. After they reconnect, re-run this gate.
4. **CLI connectivity** — **`get-eaas-config`** `{}` (auth gate). Empty config is OK. Do **not** use `ephemeral-environment action=CONFIG`.
5. **Runner auth** — confirm **Preamble checks #4** (`testchimp login` locally, CI `TESTCHIMP_API_KEY`). If login is missing, follow [Save the runner login](#save-the-runner-login).
6. **Optional gaps** — call **`get-project-init-status`**. Read snake_case keys; if a key is missing, accept the camelCase twin (`overallComplete` for `overall_complete`, and the same for the item keys — [Reading init status](./project-init-testchimp.md#progress-tracking-platform)). If overall is not complete, summarize missing required items and ask whether to run **`/testchimp project-init`** / **`/testchimp:project-init`** now or defer.

Do **not** infer workstation setup from git — check local config every time.

### Remote MCP (OAuth) setup

Additive option when the Claude Code plugin is **not** already providing the server: the IDE talks to TestChimp's hosted MCP at the **global** URL and signs in with OAuth, so no key goes into IDE config. The user picks the project on the consent screen. Existing manual and Studio setups are unaffected.

1. Write the **project-level** MCP file for the user's host from [`../assets/sample-mcp.remote.json`](../assets/sample-mcp.remote.json) only when the user asked to set up this host and no plugin already provides the server. Always the plain URL, **no** `?projectId=`. No `sudo`, no system services:
   - **Cursor:** `.cursor/mcp.json` — `{"mcpServers": {"testchimp": {"url": "https://mcp.testchimp.io/mcp"}}}`
   - **Claude Code (no plugin):** `.mcp.json` — `{"mcpServers": {"testchimp": {"type": "http", "url": "https://mcp.testchimp.io/mcp"}}}`
   - **VS Code / Copilot:** `.vscode/mcp.json` — `{"servers": {"testchimp": {"type": "http", "url": "https://mcp.testchimp.io/mcp"}}}`
   - **Codex:** `.codex/config.toml` (trusted projects only) — `[mcp_servers.testchimp]` with `url = "https://mcp.testchimp.io/mcp"`, then `codex mcp login testchimp`.

   Staging / enterprise: use that deployment's MCP host. **Claude Code with the TestChimp plugin:** skip this write. The plugin already registered the same URL; a second entry would load a duplicate server.
2. Ask the user to reload MCP and complete the browser sign-in. On the consent page they pick the TestChimp project for this repo and leave **Use this connection as my QA bot** unticked.
3. The project is chosen by `/testchimp connect-project` and stored in `.testchimp/project.json`, not by the consent screen; if tools reject the saved `projectId` (403), re-run `connect-project`.
4. Link the repo — run **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)).

---

## Save the runner login

The project link lives in the committed **`<git root>/.testchimp/project.json`**, and each developer signs in through the MCP server (plus `testchimp login` before using the CLI or running tests locally). Linking is done by **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)). No API key is written into the repo.

**Already linked, do not rewrite:** a valid `.testchimp/project.json` keeps working.

**TestChimp Studio:** map the folder in Studio. Prefer `connect-project` so the repo has `project.json`.

## Local test environment

Follow **`connect-to-test-env.policy.md`** when present; else (legacy only) read **`plans/knowledge/ai-test-instructions.md` → Environment Provision Strategy → Local - Test Authoring** if that file already exists.

- Bring up the documented local stack (compose script, wait-for-healthy).
- Export **`BASE_URL`** / **`BACKEND_URL`** as documented.
- Run a minimal smoke (existing `@smoke` or one SmartTest) when feasible; record durable bring-up learnings in **`connect-to-test-env.policy.md`** (upsert-policy). Append FAQ Q/A only if **`ai-test-instructions.md` already exists**.

TrueCoverage is **not** part of thin init — use **`/testchimp setup truecoverage`** or **`/testchimp instrument`** when needed ([`instrument-truecoverage.md`](./instrument-truecoverage.md)).

---

## Completion

Thin init is **done** when:

- MCP works (`get-eaas-config` succeeds) against **this** repo's TestChimp project, and runners have login or the CI secret (**Preamble checks #4**; `.testchimp/project.json` present).
- Local test env strategy is documented or verified on this machine.
- User knows how to run **`/testchimp test`** and where project-level status lives (`get-project-init-status`).

Best-effort **`report-agent-action`** with `workflowId: init` after connectivity check. First row (creates the run without closing it): `entityType: POLICY`, `actionType: ANALYZED` (or `CREATED` / `UPDATED` if you wrote that policy this step), `entityIdentity: connect-to-test-env.policy.md` — a real **`*.policy.md` filename**. The server **400**s `POLICY entity_identity must be a *.policy.md filename` if you send `init` or any other non-filename. Close later with the whole-run type: `entityType: WORKFLOW`, `actionType: ACTION_COMPLETED`, `entityIdentity: init` (must equal `workflowId`). Never send `WORKFLOW` + `ANALYZED`, and never send `POLICY` + `entityIdentity: init`. If you hit a TestChimp bug or docs gap, you may **`send-feedback`** after telling the user what you will send and why; if they decline the tool, continue.

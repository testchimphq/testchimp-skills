# /testchimp connect-project

**Links this repo to one TestChimp project** by writing `.testchimp/project.json`. Run it once per repo. Natural language is enough (a slash command is not required): “connect this repo to TestChimp”, “create a TestChimp project for this repo”, “connect this repo to TestChimp project <name>”, “connect this repo to one of my TestChimp projects”. The project name is optional: without it, `list-projects` plus a picker. The agent's MCP sign-in is enough to connect; `testchimp login` is asked for only when the CLI or a local test runner needs it.

**Claude Code plugin command:** **`/testchimp connect-project`** (menu alias **`/testchimp:connect-project`**). Other hosts: the same words or the natural-language phrases above. `/testchimp init` delegates here. `/testchimp check connectivity` is retired (see [`check-connectivity.md`](./check-connectivity.md)).

Not a catalog workflow: no plan file, no approval, no `report-agent-action`.

## How a repo and a developer are identified

- **The repo names the project:** `<git root>/.testchimp/project.json`. It holds **no secret** and is **committed**, so teammates get it with `git pull`.
- **Your login names you:** `testchimp login` (CLI **2.9.0** or later) opens the browser; the CLI, the stdio MCP server and the test runners then act as you. The hosted MCP sign-in does the same for MCP tools. Removing someone from the organisation removes their access.
- **A project API key is for CI and cloud agents only** (`TESTCHIMP_API_KEY` in that environment's secret store). Never write one into a repo file.

Every hosted / plugin MCP call passes `project.json`'s `projectId` as the **`projectId` tool argument**.

## `.testchimp/project.json`

```json
{
  "schemaVersion": 1,
  "projectId": "<projectId>"
}
```

- 2-space JSON, trailing newline. Add `backendUrl` / `ingressUrl` (both, no trailing slash) only for staging / enterprise. Do not add `cliVersion`: it exists only for a user testing a CLI release candidate.
- **Commit it.** Gitignore secrets and caches only, never the whole `.testchimp/` directory: `.testchimp/creds.json`, `.testchimp/mcp.json`, `**/.testchimp/coverage/`, `.testchimp/.auth-migration-later`. If `git ls-files '*/.testchimp/coverage/*' '.testchimp/coverage/*'` lists tracked raw coverage, untrack it with `git rm -r --cached <those folders>` and tell the user.

## Steps

1. **Check the preamble output.** `TESTCHIMP_PROJECT_JSON:` means the repo is linked: unless the user asked to switch projects, skip to step 5 (verify). `TESTCHIMP_CREDS:` or `AUTH_MIGRATION_RECOMMENDED` means the repo still uses `creds.json` or the older `.testchimp/mcp.json`: follow [Moving from creds.json](#moving-from-credsjson).
2. **List the projects.** Call **`list-projects`** `{}`. (If no tool can list projects, run `npx -y @testchimp/cli@latest login` first, or ask the user to copy `project.json` from TestChimp, create-project wizard, **Install manually**.) When the result has `next_step`, follow it as written.
   - **Create asked in the prompt** (e.g. "create a TestChimp project for this repo"): that is the ask. Suggest a name from the repo folder (or the name they gave), confirm that name in one line, then call **`create-project`** `{ "projectName": "<name>" }`. Do not also ask whether to create. Use the returned `projectId` in step 3 and skip the rest of this step. If the tool is missing or answers 403 or 412, say why and give `https://prod.testchimp.io/create-project?utm_source=mcp&utm_medium=connect_project`.
   - **Named in the prompt:** match that `projectName` (case-insensitive) first and confirm it in one line. The name is optional: without one, list then pick as below.
   - **No real project** (the list is empty, or holds only the sample project: `isDemo`, named `.DemoProject`): the sample project is never linked to a repo. Offer **`create-project`** first: suggest a name from the repo folder, get their yes, and call **`create-project`** `{ "projectName": "<name>" }`. Never create a project they did not ask for. If the tool is missing or answers 403 or 412, say why and give `https://prod.testchimp.io/create-project?utm_source=mcp&utm_medium=connect_project`.
   - **One project:** confirm it in one line. **Several:** suggest the likely match and let the user pick.
3. **Write `.testchimp/project.json`** with the file-write tool, using the `projectId` returned by **`create-project`** when you just created, otherwise the id of the project picked above. Keep any `cliVersion` already there.
4. **Update `.gitignore`** as above and tell the user to commit `project.json`.
5. **Verify with one call:** **`get-eaas-config`** `{}` with `projectId` through the MCP server. Its OAuth sign-in is all this needs: do **not** ask for `testchimp login` when MCP tools work. No MCP tools: use the CLI as the fallback (log in as below, then `testchimp get-eaas-config` from inside the repo).
   - **Success:** "Linked this repo to **<projectName>** and connected." Then the [hand-back](./onboarding-next-step.md).
   - **401 / 403:** not a member of that project, or the sign-in expired. Sign in again (`testchimp login`; Claude Code MCP: **`/mcp`**).
   - **Network error:** check `backendUrl` and the network, then run it again.

## Test runners (Playwright, Mobilewright, k6)

`@testchimp/playwright` **1.1.0** or later uses your `testchimp login` with `project.json`, so nothing needs exporting. A runner is a separate process and **cannot** use the agent's MCP sign-in. An older reporter needs `TESTCHIMP_API_KEY`: ask the user to upgrade it rather than writing a key into the repo.

**Log in when first needed** (before a local test run, or as the CLI fallback): run `npx -y @testchimp/cli@latest whoami`. If it says not logged in, tell the user why, run `npx -y @testchimp/cli@latest login` and ask them to approve in the browser. Over SSH use `login --no-browser --port 8976` with a port forward. In a cloud agent or CI there is no login: ask the user to set `TESTCHIMP_API_KEY` as a secret.

## Moving from creds.json

`creds.json` is **deprecated**. It keeps working, so never break a repo that uses it. When the preamble prints `AUTH_MIGRATION_RECOMMENDED`, offer this once:

> This repo stores a project API key in `.testchimp/creds.json`. I can switch it to signing in with your own account, which is revoked if you leave the organisation. Shall I?

- **Yes:** run `npx -y @testchimp/cli@latest login`, then `npx -y @testchimp/cli@latest migrate` (it writes `project.json` and fixes `.gitignore`; with a `backendUrl` in `creds.json`, pass it as `login --backend <url>`), upgrade the runner packages, then verify. Leave `creds.json` in place until the verify succeeds and the user agrees to remove it. Never delete a key that CI reads.
- **Not now:** create the empty file `.testchimp/.auth-migration-later`; do not ask again for 14 days.

**Older `.testchimp/mcp.json` setups** (no `creds.json`): the same steps apply. `testchimp migrate` (CLI **2.9.2** or later) reads `TESTCHIMP_PROJECT_ID`, `TESTCHIMP_BACKEND_URL` and `TESTCHIMP_INGRESS_URL` from the `testchimp` server's `env` and leaves the file as it is. Do not write `project.json` by hand.

Never print the key, never put it in a shell command, never ask the user to paste it in chat.

## Fewer approval prompts

Offer this once, after the repo is linked and before the hand-back. Skip it in `--mode=non-interactive` runs, and when your host is not Claude Code, Codex or Cursor.

> Setting up takes many tool calls. I can allow just the ones TestChimp needs, so you are not asked to approve each one. Inviting teammates, creating environments and fetching keys will still ask. Shall I?

Only on an explicit yes, run (CLI **2.8.1** or later):

```bash
npx -y "@testchimp/cli@latest" allow-required-tools --host <claude-code|codex|cursor> --server-name <name> --yes
```

`<name>` is the TestChimp server as it appears in your own tool names (for `mcp__claude_ai_TestChimp__list-projects` it is `claude_ai_TestChimp`). Run it from the folder your session was started in (in a git worktree, from the worktree: the command picks the file Claude Code actually reads).

- If your app asks the user to approve this command, leave that decision to them.
- If it is blocked or fails, give the user the command to run themselves (in Claude Code, prefix it with `!`). Do not work around the block, and never edit the settings files by hand.
- If it prints manual steps, pass them on.
- A new session may be needed before the prompts stop.

## Rules for every other workflow

- Read `projectId` from `project.json` (else the legacy `creds.json`; the preamble prints it as `TESTCHIMP_PROJECT_ID:`) and pass it on **every** hosted / plugin MCP tool call. Never use a project id from memory or from a different repo.
- Neither file and a hosted / plugin server: stop and run this command first.
- Several repos or worktrees: use the file at or above the directory you are working in.

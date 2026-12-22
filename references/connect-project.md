# /testchimp connect-project

**Links this repo to one TestChimp project.** The only step that writes `.testchimp/creds.json`. Run it once per repo and per developer; after that every workflow knows which project it is working on.

**Claude Code plugin command:** **`/testchimp connect-project`** (menu alias **`/testchimp:connect-project`**). Other hosts: the same words. `/testchimp init` delegates here. `/testchimp check connectivity` is retired (see [`check-connectivity.md`](./check-connectivity.md)).

Not a catalog workflow: no plan file, no approval, no `report-agent-action`.

## Why this exists

The hosted MCP connector and the Claude Code plugin are installed **once per user**, so their sign-in names the **user**, not a project. The project comes from the repo: `<git root>/.testchimp/creds.json` (gitignored). Every hosted / plugin MCP call must pass that file's `projectId` as the **`projectId` tool argument**; TestChimp checks the signed-in user is a member of it.

## `.testchimp/creds.json`

```json
{
  "schemaVersion": 1,
  "projectId": "<projectId>",
  "projectName": "<projectName>",
  "projectApiKey": "<projectApiKey>",
  "userId": "<userId>",
  "backendUrl": "https://featureservice-staging.testchimp.io",
  "ingressUrl": "https://ingress-staging.testchimp.io"
}
```

- 2-space JSON, trailing newline. **Omit `backendUrl` / `ingressUrl` for production** (set both, no trailing slash, only for staging / enterprise). Optional `cliVersion` pins `npx @testchimp/cli@<version>` (testing release candidates); leave it out otherwise.
- Directory `.testchimp/` mode **0700**, file mode **0600**. Gitignore **secrets/caches only** (not the whole directory): `.testchimp/creds.json`, `.testchimp/mcp.json`, `**/.testchimp/coverage/` — so committed config like `.testchimp/git-sync.yml` and `.testchimp/coverage.json` can stay in the repo. The coverage entry needs the `**/` prefix: the Playwright reporter writes raw coverage to `.testchimp/coverage/` under the folder Playwright runs from (usually the mapped tests folder), not the repo root. Files readable by group or others are ignored by the CLI and the preamble.
- Env mapping for runners and the CLI: `projectApiKey` → `TESTCHIMP_API_KEY`, `projectId` → `TESTCHIMP_PROJECT_ID`, `userId` → `TESTCHIMP_USER_ID`, `backendUrl` → `TESTCHIMP_BACKEND_URL`, `ingressUrl` → `TESTCHIMP_INGRESS_URL`. The CLI reads the nearest file itself; Playwright / Mobilewright / k6 do **not**, so export these in the shell that runs them (see [`cli.md`](./cli.md#authentication-and-api-host-testchimp_api_key-testchimp_backend_url-testchimp_ingress_url)).
- Never print the key, never put it in a shell command, never ask the user to paste it in chat.

## Steps

1. **Check the preamble output.** If `TESTCHIMP_CREDS:` names a file and the user did not ask to switch projects, the repo is already linked: skip to step 6 (verify). If the user wants a different project, continue and confirm the overwrite before step 5.
2. **Legacy file with a real key (no network):** if the preamble found a legacy `.testchimp/mcp.json` (or another project MCP file) whose TestChimp `env` has a real `TESTCHIMP_API_KEY` and `TESTCHIMP_PROJECT_ID`, write `creds.json` from those values (`TESTCHIMP_USER_ID` too when present), then go to step 6. Leave the old file alone.
3. **List the projects.** Call **`list-projects`** `{}`. (stdio / API-key setups without OAuth cannot list: ask the user to copy `creds.json` from TestChimp, create-project wizard, **Install manually**.)
   - **Named in the prompt:** if the user ran `/testchimp connect-project for "<name>"` (or otherwise named a project), match that `projectName` (case-insensitive) first and confirm it in one line. Only ask when no project matches the name.
   - **No real project** (the list is empty, or holds only the sample project: `isDemo`, named `.DemoProject`): the sample project never counts and is never linked to a repo. When the result has `next_step`, give the user the web app link in it first: setting up there walks them through their first project. If they set it up there, call `list-projects` again and continue. If they would rather do it here, create one, then carry on with step 4 in this same run:
     1. Suggest a name from the repo folder or git remote and have the user confirm it. Never create a project without that yes.
     2. Call **`create-project`** `{ "projectName": "<name>" }` (add `initialUrl` when you know the app's URL; `projectType` defaults to `web`). Use the returned `projectId` in step 4 and skip the rest of this step. `created: false` means they already had it.
     3. If the tool is missing (CLI before 2.8.0, or an older hosted server) or it answers 403 (only organisation admins can add projects) or 412 (plan's project limit), tell the user what it said and give the web link: `https://prod.testchimp.io/create-project?utm_source=mcp&utm_medium=connect_project`. Then run this command again.
   - **Named project not listed, others exist:** offer to create it the same way, or to pick one of theirs.
   - **One project:** confirm it in one line. (Count only real projects, here and below.)
   - **Several:** suggest the likely match (named project from the prompt, else repo folder or git remote name against `projectName`) and let the user pick, using the host's multiple-choice question tool when it has one.
4. **Fetch the key.** Call **`get-project-credentials`** with **`projectId`** set to the chosen project. It returns `projectId`, `projectName`, `projectApiKey`, `userId` (and `backendUrl` / `ingressUrl` on non-production deployments).
5. **Write the file** with the **file-write tool** (never Bash with the key in the command), keeping any `cliVersion` already in an existing file. Then, where a shell exists: `chmod 700 .testchimp && chmod 600 .testchimp/creds.json`. If `.gitignore` still ignores the whole `.testchimp/` directory, replace that with the secret/cache entries (`.testchimp/creds.json`, `.testchimp/mcp.json`, `**/.testchimp/coverage/`). If those secret lines are missing, append them. Replace an old root-only `.testchimp/coverage/` line with `**/.testchimp/coverage/`, and if `git ls-files '*/.testchimp/coverage/*' '.testchimp/coverage/*'` lists tracked raw coverage, untrack it with `git rm -r --cached <those folders>` (files stay on disk) and tell the user to commit that with the `.gitignore` change. If there is no file-write tool, tell the user to create the file in their editor from the shape above (they paste the key; you never echo it).
6. **Verify with one call:** **`get-eaas-config`** `{}` with `projectId` set to the repo's project (CLI: `testchimp get-eaas-config` from inside the repo). Any successful call is what TestChimp uses to show "your agent is connected" in the create-project wizard and setup guide, so make no other call first.
   - **Success:** "Linked this repo to **<projectName>** and connected." Then the [hand-back](./onboarding-next-step.md).
   - **401 / 403:** the user is not a member of that project, or the sign-in expired. Re-authenticate the TestChimp server (Claude Code: **`/mcp`**; claude.ai desktop: reconnect the connector) and run this command again.
   - **Network error:** check `backendUrl` and the network, then run it again.
   - **Tool missing:** the TestChimp server is not loaded in this session; install the plugin or connector from TestChimp's setup guide and restart the session.
   - If the hand-back still shows `LAUNCHPAD_STEP_CONNECT_AGENT` as `LAUNCHPAD_TODO` right after a successful call, TestChimp could not tell who you are: check `userId` is in `creds.json` and the CLI is **2.0.6 or later**, then restart the session. Never answer "Next: run `/testchimp connect-project`" right after this command.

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

- Read `projectId` from `creds.json` (preamble prints it as `TESTCHIMP_PROJECT_ID:`) and pass it on **every** hosted / plugin MCP tool call. Never use a project id from memory or from a different repo.
- No `creds.json` and a hosted / plugin server: stop and run this command first (the preamble prints the action).
- Several repos or worktrees: each has its own `creds.json`; use the one at or above the directory you are working in.

# Preamble details: auth, MCP config discovery, RUM version check

Detail moved out of `SKILL.md` so the entrypoint stays short. `SKILL.md` keeps the rule every flow needs (Preamble checks #1 to #9, compact). Read this file when a compact rule points here: no `project.json`, auth you cannot verify, a 401 you cannot explain, locating a project MCP config, or Preamble #7 (RUM library versions).

**`.testchimp/project.json`:** when it exists, the project is its `projectId` and the CLI and runners use the developer's `testchimp login` (CI: `TESTCHIMP_API_KEY`).

## Preamble #4: full credential resolution

- **Linked repo:** read `projectId`, and when present `backendUrl` / `ingressUrl`, from **`<repo>/.testchimp/project.json`**. Pass `projectId` on every hosted / plugin MCP call. Local CLI and runners use `testchimp login` (`npx -y @testchimp/cli@latest whoami`; if not logged in, `testchimp login`). CI and cloud agents set `TESTCHIMP_API_KEY` in the job secret store. Export `TESTCHIMP_BACKEND_URL` / `TESTCHIMP_INGRESS_URL` from `project.json` or the process env when those values are set.
- **Remote MCP (OAuth):** a TestChimp entry with a remote **`url`** (e.g. `https://mcp.testchimp.io/mcp`, the connector, or the plugin's server) and **no** `env` block is a valid setup. The sign-in names the **user**, not a project. **In a repository the project comes from `.testchimp/project.json`.** Never rely on the project picked at consent, and never use a project id from another repo or from memory. If **`project.json` is missing in a repository**, stop and run **`/testchimp connect-project`** ([`connect-project.md`](./connect-project.md)): it lists the user's projects, lets them pick, and writes the file. Chat-only (no repository): pass `projectId` from **`list-projects`** and proceed; do not write `.testchimp/project.json` and do not refuse tools. If tool calls come back **403 / not a member**, the saved `projectId` is not one this user belongs to: tell the user to re-run **`/testchimp connect-project`** (or re-authenticate through the **host MCP UI** — Claude Code: **`/mcp`**).
- Setup details: [`references/connect-project.md`](./connect-project.md).

## Preamble #4: missing auth (full flow)

- **No login and no CI `TESTCHIMP_API_KEY`** (and no working remote MCP connection): **STOP**; run **`/testchimp connect-project`** first when a plugin / connector is installed; during **`/testchimp init`**, use the plugin / remote OAuth path ([Workstation gate](./init-testchimp.md#workstation-gate-always-first)). If a plugin or hosted server is already installed, tell the user to authenticate it in the **host MCP UI** (Claude Code: **`/mcp`** → Authenticate — do not write a project `.mcp.json`). When there is no plugin or remote server, write hosted OAuth config from [`assets/sample-mcp.remote.json`](../assets/sample-mcp.remote.json). For **cloud / CI** agents, inject `TESTCHIMP_API_KEY` from GitHub Actions secrets (or the host’s secret store) into the job environment — see [Setting up cloud agents](https://docs.testchimp.io/automations/setting-up-cloud-agents).

## Preamble #4: on 401 / unauthorized (full checklist)

- **On 401 / unauthorized (checklist — do in order):**
  1. Confirm **`TESTCHIMP_BACKEND_URL`** / **`TESTCHIMP_INGRESS_URL`** from `project.json` or process env were exported into **this** shell when configured (wrong host is the most common agent failure mode).
  2. Confirm `testchimp whoami` succeeds, or that CI set **`TESTCHIMP_API_KEY`** (never print it).
  3. Re-run the failing CLI/MCP call; if still 401, ask the user to verify login / the CI key for that backend (staging vs prod vs enterprise). **Remote MCP setups:** re-run **`/testchimp connect-project`** and sign in again with `testchimp login`.
- **Symptoms (same fix):** reporter **disabled**, **401**, missing-auth logs → re-apply **#4** (login or CI key **and** backend/ingress URLs) on the **runner**/CLI env, then re-run.

## Preamble #7: RUM client libraries, latest vs installed (full procedure)

7. **RUM client libraries (TrueCoverage) — latest vs installed (required when RUM is in scope)** — Whenever TrueCoverage is **in scope** (see **#2**) or the task adds, upgrades, or validates RUM / session instrumentation, the agent MUST look up the **latest published** RUM library for the **relevant platform** and confirm the project has a **correct, up-to-date install**. **Do not** assume an existing dependency pin is current without checking the registry or upstream tags.
   - **Latest sources (prefer network once per flow):**
     - **Web:** the npm view command for the package `@testchimp/rum-js`, field version → **npm** latest for **`@testchimp/rum-js`**.
     - **iOS:** Newest **SemVer tag** on **`https://github.com/testchimphq/testchimp-rum-ios`** (e.g. GitHub **Tags** / **`git ls-remote --tags`** on that repo). SwiftPM consumers use **`.package(url:…, from: "x.y.z")`** or an equivalent Xcode rule — compare to that tag.
     - **Android:** Newest **SemVer tag** on **`https://github.com/testchimphq/testchimp-rum-android`**; JitPack artifact **`com.github.testchimphq:testchimp-rum-android:<tag>`** — compare to **`build.gradle(.kts)`** / version catalog.
   - **Verify in repo:** Locate the real consumer manifest (**`package.json`** / lockfile for web; **`Package.swift`** or Xcode SPM for iOS; Gradle for Android). Confirm the declared version is **present**, **resolved**, and **≥ latest** (semver). If the project **intentionally** stays below latest, add a **one-line justification** to the branch plan or **`plans/knowledge/ai-test-instructions.md`** FAQ; default is to **bump to latest** and reinstall.
   - **Corrective action:** Update the dependency, then **`npm install`** / **`npm ci`** (web), **File → Packages → Resolve** or CLI resolve (iOS), **Gradle sync** (Android). Re-validate **`init` / `initialize`** and automation URL wiring per [`references/instrument-truecoverage.md`](./instrument-truecoverage.md).
   - If npm/GitHub is **unreachable**, state that explicitly, use the lockfile or last-known tag as fallback, and **tell the user** to confirm against npm / tags when online.
   - **Omit** this check when TrueCoverage is not in scope and the task does not touch application RUM code.

## Finding project MCP config (TestChimp)

Locate a JSON file that registers the TestChimp MCP server. **Do not assume a single path** — hosts differ, and cloud agent repos often commit a generic `mcp.json`.

**Example candidate paths (check in order from SmartTests root upward, then repo root):**

1. `<project dir>/.cursor/mcp.json`
2. `<project dir>/.mcp.json`
3. `<project dir>/mcp.json`
4. `<project dir>/.vscode/mcp.json` (when present)
5. `<project dir>/.github/mcp.json` (when present)

At each ancestor directory from **`.testchimp-tests`** up to the git root, check for mcp.json. Accept the first file whose JSON has **`mcpServers.testchimp`** **or** any `mcpServers` entry whose **`args`** array includes a string containing **`@testchimp/cli`**.

**Remote MCP entries:** An entry with a **`url`** on a TestChimp MCP host (e.g. `https://mcp.testchimp.io/mcp`; Codex: `[mcp_servers.testchimp] url = …` in `.codex/config.toml`) also counts as TestChimp. The project comes from **`.testchimp/project.json`**; if there is none, run **`/testchimp connect-project`**.

**If walk-up finds nothing:** from the git root, search for files named `mcp.json` or `.mcp.json` (limit to a shallow find; skip `node_modules`, `.git`). Prefer a hit that contains TestChimp as above.

**Cloud / CI:** The committed file may use `${TESTCHIMP_API_KEY}` (or `$TESTCHIMP_API_KEY`) as the `env` value — see [`assets/sample-mcp.cloud.json`](../assets/sample-mcp.cloud.json). Treat that as “the host injects the secret,” not as a missing key. Hosts such as Cursor Cloud dashboard MCP, Copilot `COPILOT_MCP_*` secrets, Claude Code Action inline `--mcp-config`, and OpenHands MCP settings may inject the real key without rewriting the file.

**TestChimp Studio (LOCAL_DESKTOP):** When running in Studio or against a Studio-mapped folder, follow [`references/local-desktop-studio.md`](./local-desktop-studio.md) — shared worktree across threads, prefer Playwright CLI (not Playwright MCP by default), do not install GHA ChimpHands workflows for local runs.

## Reference MCP config files

**Reference config:** hosted OAuth template (global URL): [`assets/sample-mcp.remote.json`](../assets/sample-mcp.remote.json). Cloud/CI template with `${TESTCHIMP_API_KEY}` refs: [`assets/sample-mcp.cloud.json`](../assets/sample-mcp.cloud.json). Stdio template: [`assets/sample-mcp.json`](../assets/sample-mcp.json). **`/testchimp init`** writes hosted OAuth config only when no plugin / remote server is already connected. Discovery rules: **[Finding project MCP config](../SKILL.md#finding-project-mcp-config-testchimp)**.

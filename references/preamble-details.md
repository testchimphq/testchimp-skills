# Preamble details: credentials, MCP config discovery, RUM version check

Detail moved out of `SKILL.md` so the entrypoint stays short. `SKILL.md` keeps the rule every flow needs (Preamble checks #1 to #9, compact). Read this file when a compact rule points here: no `creds.json`, a missing or placeholder key, a 401 you cannot explain, locating a project MCP config, or Preamble #7 (RUM library versions).

**First, `.testchimp/project.json`:** when it exists, the project is its `projectId` and the CLI and runners use the developer's `testchimp login` (CI: `TESTCHIMP_API_KEY`); nothing below about keys is needed. The rest covers the deprecated `creds.json` and older MCP config files.

The text below is the original wording, unchanged except for link paths.

## Preamble #4: full credential resolution

   - **Resolve (never print secrets):** **First** use **`<repo>/.testchimp/creds.json`** (walk up from the working directory to the git root; the preamble prints `TESTCHIMP_CREDS:` and `TESTCHIMP_PROJECT_ID:`). Its fields map to the runner env: `projectApiKey`→`TESTCHIMP_API_KEY`, `projectId`→`TESTCHIMP_PROJECT_ID`, `userId`→`TESTCHIMP_USER_ID`, `backendUrl`→`TESTCHIMP_BACKEND_URL`, `ingressUrl`→`TESTCHIMP_INGRESS_URL` (details: [`references/connect-project.md`](./connect-project.md)). **If there is no creds.json** (older setups), find a project MCP JSON that contains a **TestChimp** server entry (see **[Finding project MCP config](../SKILL.md#finding-project-mcp-config-testchimp)**). Prefer SmartTests root ( **`.testchimp-tests`** ) → walk **up** checking candidate paths at each directory; if none, search the git repo for `mcp.json` / `.mcp.json` files whose `mcpServers` include **`testchimp`** (or whose `args` include **`@testchimp/cli`**). Then read that entry’s **`env`** and **export / inject all of**:
     1. **`TESTCHIMP_API_KEY`** (required) — if the value is a placeholder like `${TESTCHIMP_API_KEY}` / `$TESTCHIMP_API_KEY`, resolve from the **current process environment** or host secret store (never print)
     2. **`TESTCHIMP_USER_ID`** **when present** (needed for get-my-tasks / list-tests-awaiting-verification and run attribution — optional but recommended)
     3. **`TESTCHIMP_BACKEND_URL`** **when present** in that `env` block (staging, enterprise, or self-hosted **featureservice** base URL — used by **CLI / MCP / ai-wright**)
     4. **`TESTCHIMP_INGRESS_URL`** **when present** in that `env` block (staging / enterprise **ingress** host — used by **`@testchimp/playwright` CI ingest** and RUM emit overrides). Parallel to `TESTCHIMP_BACKEND_URL` in mcp.json.
     5. **`TESTCHIMP_PROJECT_ID`** when present (TrueCoverage RUM `projectId` if not already in app config — [`references/instrument-truecoverage.md`](./instrument-truecoverage.md))
   - **Remote MCP (OAuth) — no key in the IDE config:** The TestChimp entry may be a remote **`url`** (e.g. `https://mcp.testchimp.io/mcp`, the connector, or the plugin's server) with **no** `env` block. That is a valid setup, not a missing key — the sign-in names the **user**, not a project, and MCP tools work without a key. **The project comes from the repo's `.testchimp/creds.json`:** pass its `projectId` as the **`projectId` argument on every hosted / plugin MCP call**. Never rely on the project picked at consent, and never use a project id from another repo or from memory. Runners still need **`TESTCHIMP_API_KEY`**, which is in that same file. If **creds.json is missing**, stop and run **`/testchimp connect-project`** ([`references/connect-project.md`](./connect-project.md)): it lists the user's projects, lets them pick, and writes the file. If tool calls come back **403 / not a member**, the saved `projectId` is not one this user belongs to: tell the user to re-run **`/testchimp connect-project`** (or re-authenticate through the **host MCP UI** — Claude Code: **`/mcp`**).
     1. **Legacy files:** a real key in `.testchimp/mcp.json` (Studio / older setups) keeps working: the CLI and preamble still read it when there is no creds.json. `/testchimp connect-project` moves the repo to `project.json` and a login.
     2. **Local-npm or stdio MCP:** if **`save-workspace-creds`** is listed it still writes Studio's `.testchimp/mcp.json`; prefer **`/testchimp connect-project`** for new setups. Never pass the key as an argument and never run `testchimp workspace save-creds <key>`.
     3. Re-run the resolution above (now satisfied by `.testchimp/project.json` and your login).
     Only stop and ask the user to paste a key when no TestChimp MCP connection works at all. Setup details: [`references/connect-project.md`](./connect-project.md).

## Preamble #4: missing / blank / placeholder API key (full flow)

   - **Missing / blank / placeholder API key** (and no working remote MCP connection — see the remote bullet above): **STOP**; run **`/testchimp connect-project`** first when a plugin / connector is installed; during **`/testchimp init`**, use the plugin / remote OAuth path ([Workstation gate](./init-testchimp.md#workstation-gate-always-first)). If a plugin or hosted server is already installed, tell the user to authenticate it in the **host MCP UI** (Claude Code: **`/mcp`** → Authenticate — do not write a project `.mcp.json`). Only when there is no plugin or remote server, create or merge the project MCP file from [`assets/sample-mcp.json`](../assets/sample-mcp.json), ask the user to paste API key + project ID (and backend/ingress URLs when not using SaaS prod), reload MCP, then re-export for the **runner**. For **cloud / CI** agents, inject `TESTCHIMP_API_KEY` from GitHub Actions secrets (or the host’s secret store) into the MCP `env` / job environment — see [Setting up cloud agents](https://docs.testchimp.io/automations/setting-up-cloud-agents).

## Preamble #4: on 401 / unauthorized (full checklist)

   - **On 401 / unauthorized (checklist — do in order):**
     1. Re-read project MCP `env` and confirm **`TESTCHIMP_BACKEND_URL`** / **`TESTCHIMP_INGRESS_URL`** were exported into **this** shell when configured (wrong host is the most common agent failure mode).
     2. Confirm **`TESTCHIMP_API_KEY`** from the **same** MCP entry is exported (not blank/placeholder; never print it).
     3. Re-run the failing CLI/MCP call; if still 401, ask the user to verify the key for that backend (staging vs prod vs enterprise). **Remote MCP setups:** re-run **`/testchimp connect-project`** and sign in again with `testchimp login`.
   - **Symptoms (same fix):** reporter **disabled**, **401**, missing-key logs → re-apply **#4** (key **and** backend/ingress URLs) on the **runner**/CLI env, then re-run.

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

1. `<project dir>/.testchimp/creds.json` is **not** an MCP file and is read first by [Preamble checks #4](../SKILL.md#preamble-checks-run-first) (project identity and runner key; see [`references/connect-project.md`](./connect-project.md)). **Legacy:** `<project dir>/.testchimp/mcp.json` (**runner credentials** — TestChimp Studio / LOCAL_DESKTOP / older hosted save-key file; gitignored) is still read when there is no creds.json. It is often stdio-shaped (`npx` + `env`) even when the **session** MCP is the plugin’s hosted HTTP server (`https://mcp.testchimp.io/mcp`). Do not treat this file alone as “stdio (local process)” if a plugin / `.mcp.json` HTTP server is also configured.
2. `<project dir>/.cursor/mcp.json`
3. `<project dir>/.mcp.json`
4. `<project dir>/mcp.json`
5. `<project dir>/.vscode/mcp.json` (when present)
6. `<project dir>/.github/mcp.json` (when present)

At each ancestor directory from **`.testchimp-tests`** up to the git root, check for mcp.json. Accept the first file whose JSON has **`mcpServers.testchimp`** **or** any `mcpServers` entry whose **`args`** array includes a string containing **`@testchimp/cli`**.

**Remote MCP entries:** An entry with a **`url`** on a TestChimp MCP host (e.g. `https://mcp.testchimp.io/mcp`; Codex: `[mcp_servers.testchimp] url = …` in `.codex/config.toml`) also counts as TestChimp, but carries no key. For runner env and the project, use **`.testchimp/creds.json`**; if there is none, follow the **Remote MCP (OAuth)** bullet in **Preamble checks #4** (`/testchimp connect-project`).

**If walk-up finds nothing:** from the git root, search for files named `mcp.json` or `.mcp.json` (limit to a shallow find; skip `node_modules`, `.git`). Prefer a hit that contains TestChimp as above. Also accept legacy **`.testchimp/mcp.json`** in that search.

**Cloud / CI:** The committed file may use `${TESTCHIMP_API_KEY}` (or `$TESTCHIMP_API_KEY`) as the `env` value — see [`assets/sample-mcp.cloud.json`](../assets/sample-mcp.cloud.json). Treat that as “read from process env / host secrets,” not as a missing key—if the process env already has a non-placeholder `TESTCHIMP_API_KEY`, export that for runners. Hosts such as Cursor Cloud dashboard MCP, Copilot `COPILOT_MCP_*` secrets, Claude Code Action inline `--mcp-config`, and OpenHands MCP settings may inject the real key without rewriting the file.

**TestChimp Studio (LOCAL_DESKTOP):** When running in Studio or against a Studio-mapped folder, follow [`references/local-desktop-studio.md`](./local-desktop-studio.md) — shared worktree across threads, prefer Playwright CLI (not Playwright MCP by default), do not install GHA ChimpHands workflows for local runs.

## Reference MCP config files

**Reference config:** [`assets/sample-mcp.json`](../assets/sample-mcp.json) — shows **`command`**, **`args`** (package `@testchimp/cli` with tag=latest, then **`mcp`**), and **`env`** with **`TESTCHIMP_API_KEY`** and **`TESTCHIMP_PROJECT_ID`** placeholders. Cloud/CI template with `${TESTCHIMP_API_KEY}` refs: [`assets/sample-mcp.cloud.json`](../assets/sample-mcp.cloud.json). Hosted OAuth template (global URL): [`assets/sample-mcp.remote.json`](../assets/sample-mcp.remote.json). **`/testchimp init`** writes the stdio blob only when no plugin / remote server is already connected. Replace placeholders with values from **TestChimp → Project Settings → Key management**; **do not commit** real secrets. Discovery rules: **[Finding project MCP config](../SKILL.md#finding-project-mcp-config-testchimp)**.

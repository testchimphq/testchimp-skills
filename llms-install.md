# Installing TestChimp for an AI agent

TestChimp works through an MCP server plus this agent skill. No local build is needed.

**Any agent:** `npx skills add testchimphq/testchimp-skills -g -y` installs the skill at user level for every agent it finds.

**Claude Code (connector + skill):**

```
claude mcp add --transport http --scope user testchimp https://mcp.testchimp.io/mcp
npx skills add testchimphq/testchimp-skills -g -y
```

Then `/mcp` → **testchimp** → **Authenticate**, and run **`/testchimp connect-project`** in the repo to pick its TestChimp project (writes the committed `.testchimp/project.json`). On the consent screen leave **Use this connection as my QA bot** unticked (that box is for Bonobi, TestChimp's QA bot). One person runs `/testchimp project-init`; everyone else runs `/testchimp init`. Other hosts: `/testchimp project init` / `/testchimp init`. Plain language such as “set up TestChimp for this repo” also starts the skill.

**Claude Code plugin (optional alternative, bundles both):**

```
/plugin marketplace add testchimphq/testchimp-skills
/plugin install testchimp@testchimp
```

Restart the session so the plugin loads, then `/mcp` → **plugin:testchimp:testchimp** → **Authenticate**.

## Option A: hosted MCP server (recommended)

- URL: `https://mcp.testchimp.io/mcp`
- Auth: OAuth 2.1. The client opens a browser sign-in on first use, where you sign in as yourself; no API key is stored in config. The project for each repo is picked by `/testchimp connect-project` and stored in `.testchimp/project.json`.
- Plugin installs: the `.mcp.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json`, and `.codex-plugin/plugin.json` files in this repo register that same global URL. The token names the user, not a project. To work on a different project's repo, run `/testchimp connect-project` in that repo; no re-authentication is needed.

```json
{
  "mcpServers": {
    "testchimp": {
      "type": "http",
      "url": "https://mcp.testchimp.io/mcp"
    }
  }
}
```

## Option B: local stdio server

Requires Node.js 18+ and a TestChimp project API key (TestChimp app: Project Settings, API key). Use this only when you are not using the plugin.

```json
{
  "mcpServers": {
    "testchimp": {
      "command": "npx",
      "args": ["-y", "@testchimp/cli@latest", "mcp"],
      "env": {
        "TESTCHIMP_API_KEY": "<your project API key>",
        "TESTCHIMP_USER_ID": "<your user ID>",
        "TESTCHIMP_PROJECT_ID": "<your project ID>"
      }
    }
  }
}
```

`TESTCHIMP_USER_ID` is optional but needed for get-my-tasks, list-tests-awaiting-verification, and run attribution.

## Skill

Install the workflow skill so the agent knows when and how to use the tools:

```bash
npx skills add testchimphq/testchimp-skills
```

Claude Code plugin users already have the skill; they do not need this extra install.

## Feature Flag Coverage (optional)

Skill 2.1.0 and `@testchimp/cli` ≥ 2.0.8 add `get-feature-flag-setup-status`, `get-feature-flag-coverage` and `set-story-feature-flag-relevance` (hosted MCP exposes them too). To instrument an app, ask the agent: "Set up feature flag coverage with TestChimp for this repo" (or run `/testchimp setup feature flag coverage`). It installs `@testchimp/flags`, shows a plan first, and tells you when to connect the flag provider in TestChimp Project settings. Never paste provider credentials into chat. Test-side capture is on by default in `@testchimp/playwright` ≥ 0.4.0; set `TESTCHIMP_FLAG_ECHO=1` only in test environments.

## Pathway coverage (optional, enterprise)

Skill 2.2.0 adds `get-pathway-coverage` and `get-pathway-coverage-setup-status` (`@testchimp/cli` 2.1.0 and later; the hosted MCP exposes them too). They need the `TRACE_COVERAGE` capability, which TestChimp grants to enterprise organizations. To set up, ask the agent: "Set up pathway coverage with TestChimp for this repo" (or run `/testchimp setup trace coverage`). It shows a plan first and walks you through the TestChimp Gateway, OpenTelemetry traces and test tagging. Never paste a gateway key, API key or OTLP token into chat: you create them in TestChimp settings and the gateway. Set `TESTCHIMP_ENABLE_TRACE_TAGGING` and `TESTCHIMP_TRACE_TAG_ORIGINS` in test environments only.

## Verify

Ask the agent: "Use TestChimp to show the QA posture for this project." It should call `get-qa-posture`.

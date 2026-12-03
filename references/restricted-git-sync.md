# Restricted git sync (CI-workflow)

Use when the project **cannot** install the GitHub App / GitLab / Bitbucket token (enterprise), but still needs plans, SmartTests, and OpenAPI into TestChimp.

## What it does

- Marks the project **git connected** as **CI_WORKFLOW** (provider + default branch + repo).
- On every push, the Action uploads only paths listed in committed `.testchimp/git-sync.yml`.
- Surfaces that need a live remote (Raise PR, push-to-git, ChimpHands App install) stay unavailable until **FULL** connect.

## Install (ops / agent)

1. **CI integration API key** — Project Settings → Key management → restricted → **CI integration** (`ci_git_sync`, `ci_execution_ingest`, `ci_perf_ingest`). Store as repo secret `TESTCHIMP_CI_API_KEY`. Never print the key.

2. **Gitignore secrets only** (not the whole `.testchimp/` directory):

   ```gitignore
   .testchimp/creds.json
   .testchimp/mcp.json
   .testchimp/coverage/
   ```

3. **Commit** `.testchimp/git-sync.yml` (example in AwareRepo `actions/restricted-git-sync/examples/git-sync.yml`):

   ```yaml
   testsFolder: tests
   plansFolder: plans
   openapiRootPaths:
     # - path/to/openapi.yaml
   ```

4. **Workflow** — copy `actions/restricted-git-sync/examples/workflow.yml`, or:

   ```yaml
   - uses: testchimp/restricted-git-sync@v1
     with:
       api-key: ${{ secrets.TESTCHIMP_CI_API_KEY }}
       backend-url: https://featureservice.testchimp.io
   ```

   Staging: `https://featureservice-staging.testchimp.io` (or ingress URL if that proxies `/api/ci/git/*`).

5. Run **workflow_dispatch** once (optionally `force_baseline=true`) or push to register.

## Upgrade

Installing the GitHub App (or GitLab/Bitbucket token) sets kind **FULL**. The Action eligibility check then no-ops (exit 0). Removing FULL credentials while CI config remains auto-resumes sync.

## Gateway OpenAPI

After OpenAPI roots sync via this Action, a paired TestChimp Gateway pulls those specs automatically (heartbeat + post-enroll). Operators can also **Sync now from TestChimp** on Traces. Use a **TestChimp Gateway** restricted key (includes `gateway_openapi`). Ops: AwareRepo `docs/docs/gateway/operating-the-testchimp-gateway.md`.

## Agent notes

- Prefer `/testchimp connect-project` for developer creds; CI sync is a separate ops secret.
- Do not ask the user to ignore all of `.testchimp/` — that blocks committing `git-sync.yml`.
- Full runbook: AwareRepo `docs/ops/ci-git-sync.md`.

# Restricted git sync (CI-workflow)

Use when the project **cannot** install the GitHub App / GitLab / Bitbucket token (enterprise), but still needs plans, SmartTests, and OpenAPI into TestChimp.

## What it does

- Marks the project **git connected** as **CI_WORKFLOW** (provider + default branch + repo).
- On every push, the Action uploads only paths listed in committed `.testchimp/git-sync.yml`.
- Surfaces that need a live remote (Raise PR, push-to-git, ChimpHands App install) stay unavailable until **FULL** connect.

## Install (ops / agent)

1. **One CI key, one secret.** Project Settings → Key management → restricted → **CI integration**. It is scoped to everything a pipeline does: file sync (`ci_git_sync`), test execution reporting (`ci_execution_ingest`), k6 perf (`ci_perf_ingest`), code coverage (`ci_code_coverage_ingest`), smart-smoke selection (`select_smart_smoke_tests`), and ephemeral environment procurement (`get_eaas_config`, `ephemeral_environment`, `destroy_ephemeral_environment`, `get_branch_specific_endpoint_config`). A key created before this template grew must be refreshed: open it in Key management and click the **CI integration** template. Store it as the repo secret **`TESTCHIMP_API_KEY`**, the same secret the Playwright reporter (`@testchimp/playwright`) and the k6 reporter already read to report executions. Do **not** introduce a second secret. Never print the key. If the repo already has a `TESTCHIMP_API_KEY` secret holding a full-access key, ask the user to replace its value with the CI integration key (restricted projects should not keep a broad key in CI).

2. **Gitignore secrets only** (not the whole `.testchimp/` directory):

   ```gitignore
   .testchimp/creds.json
   .testchimp/mcp.json
   .testchimp/coverage/
   ```

3. **Commit** `.testchimp/git-sync.yml` (paths are repo-root relative; example in the action repo `examples/git-sync.yml`):

   ```yaml
   testsFolder: tests
   plansFolder: plans
   openapiRootPaths:
     # - path/to/openapi.yaml
   ```

4. **Workflow** — add `.github/workflows/testchimp-git-sync.yml` (full example: `examples/workflow.yml` in https://github.com/TestChimp/restricted-git-sync):

   ```yaml
   name: TestChimp git sync
   on:
     push:
     workflow_dispatch:
       inputs:
         force_baseline:
           default: 'false'
   jobs:
     sync:
       runs-on: ubuntu-latest
       permissions:
         contents: read
       steps:
         - uses: actions/checkout@v4
           with:
             fetch-depth: 0   # needed for git diff; a shallow clone falls back to full uploads
         - uses: testchimp/restricted-git-sync@v1
           with:
             api-key: ${{ secrets.TESTCHIMP_API_KEY }}
             backend-url: https://featureservice.testchimp.io
             force-baseline: ${{ github.event.inputs.force_baseline || 'false' }}
             before-sha: ${{ github.event.before }}
             after-sha: ${{ github.sha }}
             default-branch: ${{ github.event.repository.default_branch }}
   ```

   Staging: `https://featureservice-staging.testchimp.io` (or ingress URL if that proxies `/api/ci/git/*`).

   The same `TESTCHIMP_API_KEY` secret also feeds the test-execution workflow (see `configure-ci-test-execution.md`) and k6 perf jobs. The sync Action needs only the key. `TESTCHIMP_PROJECT_ID` stays a separate repo secret/variable for the reporters and RUM / TrueCoverage; do not remove it from existing CI.

5. Run **workflow_dispatch** once (optionally `force_baseline=true`) or push to register.

## Upgrade

Installing the GitHub App (or GitLab/Bitbucket token) sets kind **FULL**. The Action eligibility check then no-ops (exit 0). Removing FULL credentials while CI config remains auto-resumes sync.

## Gateway OpenAPI

After OpenAPI roots sync via this Action, a paired TestChimp Gateway pulls those specs automatically (heartbeat + post-enroll). Operators can also **Sync now from TestChimp** on Traces. Use a **TestChimp Gateway** restricted key (includes `gateway_openapi`). Ops: AwareRepo `docs/docs/gateway/operating-the-testchimp-gateway.md`.

## Agent notes

- Prefer `/testchimp connect-project` for developer creds (local, in `.testchimp/creds.json`); CI uses the `TESTCHIMP_API_KEY` repo secret holding the CI integration key.
- Never ask the user to create two keys for CI. Sync, Playwright execution reporting and k6 perf reporting all use the one `TESTCHIMP_API_KEY`. `TESTCHIMP_PROJECT_ID` is a separate, non-key identifier (needed for RUM / TrueCoverage), kept as its own secret/variable.
- Do not ask the user to ignore all of `.testchimp/` — that blocks committing `git-sync.yml`.
- Full runbook: AwareRepo `docs/ops/ci-git-sync.md`.

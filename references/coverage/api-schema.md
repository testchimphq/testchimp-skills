# API schema coverage

## Command routing note

Read this note after this file is loaded.

[`references/coverage/api-schema.md`](api-schema.md): restricted CI sync with `openapiRootPaths`, **or** full git connection with paths under **Configure**; plus API capture on test runs.

Which operations, request and response fields and response codes in your OpenAPI spec your tests exercise. Command: `/testchimp setup api schema coverage`.

**Plan:** `API_CONTRACT_COVERAGE` in `get-org-capabilities`, or `freeTrialActive: true`. Otherwise say it needs the Teams plan or above, and change nothing.

## What it needs

TestChimp has to receive the OpenAPI spec, in **one** of two ways:

| Route | Where the spec paths go |
|---|---|
| **A. Restricted CI sync** (no GitHub App or repo token) | `openapiRootPaths` in `.testchimp/git-sync.yml`, uploaded by the sync job |
| **B. Full git connection** | TestChimp → API schema coverage → **Configure** |

Either route is enough. **A full git connection is not required.** Do not tell the user to connect one.

Coverage also needs test runs with `TESTCHIMP_ENABLE_API_CAPTURE=1`.

**Set up already?** `get-api-operations` with no arguments returns at least one OpenAPI root, **and** test runs set `TESTCHIMP_ENABLE_API_CAPTURE=1`. Roots without capture list operations but show no coverage.

## Flags and user steps

| Flag | Where to set it | Needed |
|---|---|---|
| `TESTCHIMP_ENABLE_API_CAPTURE=1` | Test runner: local runs and the CI test job | Always. Off by default |

- **User steps:** route A, store the CI key as the `TESTCHIMP_API_KEY` secret and merge the PR; route B, add the spec paths under **Configure**. Either way, add the flag to CI if the agent cannot edit that pipeline.

## Setup

1. Find the OpenAPI or Swagger spec root files. If the repo has none, say so and stop; do not generate a spec unless the user asks.
2. Call `get-git-folder-mapping` and read `gitConnectionKind`, then follow that route:
   - `full` (route B): ask the user to add the root paths under API schema coverage → **Configure**. The CI sync stays paused on a full connection, so paths in the yml are not enough.
   - `ci_workflow` (route A): list the roots in `openapiRootPaths` (files, folders or globs), and check the sync job's path filters cover the spec files and what they `$ref`.
   - `none` or missing (route A): list the roots in `openapiRootPaths`, then set up the sync job ([`../mapped-folder-monitoring.md`](../mapped-folder-monitoring.md)). The user stores the CI key.
   - Changes go on a `testchimp-` branch with a PR.
3. Turn on API capture, which is off by default: set `TESTCHIMP_ENABLE_API_CAPTURE=1` wherever Playwright runs (local runs and the CI test job). It needs `@testchimp/playwright` 0.2.17 or later and tests that use the `installTestChimp` fixtures. API tests that call through Playwright's API client (`request`, `page.request`, `context.request`, `request.newContext()`) are covered from `@testchimp/playwright` 1.3.0; older versions capture only browser page traffic. Calls in `beforeAll`/`afterAll` and through other HTTP clients are not captured.
4. After the sync, confirm the services with `get-api-operations`. Until then, say the spec has not arrived yet.
5. Run tests that call the API, with capture on, then check `get-api-operations --root-file-path <path>` for covering tests. Scores can lag a short time after a run.

**Close gaps:** [`../api-testing.md`](../api-testing.md).

**When you are done:** give the user the [results page link](./README.md#send-the-user-to-the-results).

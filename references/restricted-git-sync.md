# Restricted git sync (CI-workflow): reference

Background for **mapped folder monitoring**. The procedure the agent follows is [`mapped-folder-monitoring.md`](./mapped-folder-monitoring.md) (`/testchimp setup mapped folder monitoring`).

Use it when the project does **not** install the GitHub App / GitLab / Bitbucket token (for example enterprises), but still needs plans, SmartTests and OpenAPI in TestChimp.

## What it does

- Marks the project **git connected** as **CI_WORKFLOW** (provider, default branch, repo) on the first run from any branch.
- On every run, uploads only paths listed in the committed `.testchimp/git-sync.yml` (a diff against the previous push, or the full mapped folders when no base is available).
- Runs through the GitHub Action `testchimp/restricted-git-sync@v1`, or `npx -y @testchimp/cli@latest git-sync` for GitLab, Bitbucket and other CI. Both run the same logic.
- Surfaces that need a live remote (Raise PR, push-to-git, ChimpHands App install) stay unavailable until a **FULL** connection is made. TestChimp asks for it when the user reaches one of those actions.

## The history job

Restricted mode has no provider API, so TestChimp cannot ask a repo for its branches or commits. A second, always-on job (`testchimp git-history`) fills that gap: on **every push to every branch, with no path filter**, it sends commit metadata only (sha, parent shas, first line of the message, commit time; no files, no author names). TestChimp stores it per project and uses it for the release branch/commit picker and for the commits in a release (exact when the stored graph covers the range, flagged **approximate** from commit times when it does not).

- It fetches commit objects only (`--filter=tree:0`) and does the fetch itself, so the checkout can be shallow. On very large repos the first run downloads every commit object (about 0.45 KB each); only the 90-day window and the newest 1,000 default-branch commits are sent.
- First run seeds (default branch tip, branches active in the last 90 days, up to 10,000 commits in chunks of 1,000); later runs send only commits new to the branch.
- It is separate from the sync job on purpose: the sync job is path-filtered and skips pushes that touch no mapped file, which would leave holes in the history.
- It no-ops (exit 0) without a key or when a full git connection exists.

## The CI key

**One CI key, one secret.** Project Settings → Key management → restricted → **CI integration**, or **Create CI key** on the Suggested next steps mapped-folder card. It is scoped to everything a pipeline does: file sync (`ci_git_sync`), test execution reporting (`ci_execution_ingest`), k6 perf (`ci_perf_ingest`), code coverage (`ci_code_coverage_ingest`), smart-smoke selection (`select_smart_smoke_tests`), and ephemeral environment procurement (`get_eaas_config`, `ephemeral_environment`, `destroy_ephemeral_environment`, `get_branch_specific_endpoint_config`). A key created before this template grew must be refreshed: open it in Key management and click the **CI integration** template.

Store it as the CI secret **`TESTCHIMP_API_KEY`**, the same secret the Playwright reporter (`@testchimp/playwright`) and the k6 reporter read. The sync needs only the key. `TESTCHIMP_PROJECT_ID` stays a separate secret or variable for the reporters and RUM / TrueCoverage; do not remove it from existing CI.

## Behaviour worth knowing

- **Heartbeat.** Every run calls eligibility, then register, then sync. The first register from any branch marks the Suggested next steps card done; the UI then shows "Last synced …".
- **No key yet.** The job warns and exits successfully, so merging the workflow before the secret exists never turns CI red.
- **Default branch** comes from the CI provider where it exposes it (GitHub event payload, GitLab `CI_DEFAULT_BRANCH`), else `defaultBranch` in `git-sync.yml`, else `origin/HEAD`, else the server's value, else `main`. Bitbucket exposes none, so set `defaultBranch` there.
- **Diff base.** The push's previous commit when the CI exposes one. Otherwise, on the default branch only, the last commit TestChimp synced (when it is an ancestor). Anything else uploads the mapped folders in full, which is always correct.
- **Upgrade.** Installing the GitHub App (or a GitLab / Bitbucket token) sets kind **FULL**. The job then no-ops with exit 0. Removing the FULL credentials while the CI config remains resumes the sync.

## Gateway OpenAPI

After OpenAPI roots sync this way, a paired TestChimp Gateway pulls those specs automatically (heartbeat + post-enroll). Operators can also **Sync now from TestChimp** on Traces. Use a **TestChimp Gateway** restricted key (includes `gateway_openapi`). Ops: AwareRepo `docs/docs/gateway/operating-the-testchimp-gateway.md`.

## Agent notes

- Prefer `/testchimp connect-project` for developer creds (local, in `.testchimp/creds.json`); CI uses the `TESTCHIMP_API_KEY` secret holding the CI integration key.
- Never ask the user to create two keys for CI, and never ask for or print the key.
- Always set up **both** jobs (sync and history); the history job is what makes releases and the commit picker correct. Never path-filter it.
- Do not ask the user to ignore all of `.testchimp/`: that blocks committing `git-sync.yml`.
- Full runbook: AwareRepo `docs/ops/ci-git-sync.md`.

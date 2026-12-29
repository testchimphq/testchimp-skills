# Set up mapped folder monitoring

## Command routing note

Read this note after this file is loaded.

[`references/mapped-folder-monitoring.md`](mapped-folder-monitoring.md): Suggested next steps card (not a main launchpad step); wires CI (GitHub Actions, GitLab CI, Bitbucket Pipelines, other) to sync only the mapped folders in `.testchimp/git-sync.yml` via `testchimp/restricted-git-sync@v1` or `npx -y @testchimp/cli@latest git-sync`, **plus a separate always-on history job** (`npx -y @testchimp/cli@latest git-history`, every push, no path filter) that feeds releases and the branch/commit picker. `get-git-folder-mapping` with `gitConnectionKind` full → stop. The user stores the CI key as `TESTCHIMP_API_KEY` (**never ask for or print the key**).

Playbook for **`/testchimp setup mapped folder monitoring`** (Claude Code menu: `/testchimp:setup-mapped-folder-monitoring`). It wires a small CI job that syncs **only the mapped folders** (plans, SmartTests, OpenAPI roots from `.testchimp/git-sync.yml`) to TestChimp. It needs read access to the repo and **no GitHub App, token or OAuth**, and works with GitHub, GitLab, Bitbucket and other CI.

This is the Suggested next steps card "Set up mapped folder monitoring" (step id `LAUNCHPAD_STEP_CONNECT_REPO`). It is **not** part of the six main launchpad steps. A user who connects the repo fully in TestChimp does not need it. Background on the CI key and the sync itself: [`restricted-git-sync.md`](./restricted-git-sync.md).

## Rules

- **The agent never sees the CI key.** The user creates it in TestChimp (Suggested next steps card → **Create CI key**, or Project Settings → Key management → restricted key → **CI integration**) and stores it in the CI system as **`TESTCHIMP_API_KEY`**. Never ask for it, never print it, never write it to a file. Do not introduce a second secret. `TESTCHIMP_PROJECT_ID` is a separate, non-secret identifier owned by other workflows.
- **Never edit the default branch directly.** Push a branch with the **`testchimp-`** prefix and raise a PR/MR.
- **Merge or edit existing CI files, never overwrite them.** Add the job beside what is there.
- The sync is **read-only** and stops on its own once a full git connection exists in TestChimp.
- **Write two jobs, not one.** The *sync* job (path-filtered, uploads mapped files) and the *history* job (every push, every branch, **no path filter**, sends commit metadata only: sha, parent shas, first line of the message, commit time; never file content or author names). Releases and the branch/commit pickers read from the history job, so without it they show only the commits the sync job happened to see. Never merge the two or give the history job the sync job's path filters.
- Skip silently in `--mode=non-interactive` unless the user's prompt asked for it.

## Preconditions

1. Run the Preamble checks (the project must be connected: `get-git-folder-mapping` must not 401; otherwise follow [`connect-project.md`](./connect-project.md)).
2. Call **`get-git-folder-mapping`** and read `gitConnectionKind`:
   - `full` — TestChimp already has a full git connection, so CI sync is not needed and would pause itself. Say so in one line, set the release branch if unset ([`release-branch.md`](./release-branch.md)), stop, and hand back ([`onboarding-next-step.md`](./onboarding-next-step.md)).
   - `ci_workflow` — monitoring is already registered. Report `repositoryFullName`, `lastSyncAtMillis` (as "last synced …"), set the release branch if unset ([`release-branch.md`](./release-branch.md)) and stop, unless the user asked to change the setup.
   - `none`, or the field is missing (older server) — continue.
3. Confirm **`.testchimp/git-sync.yml`** exists and matches the markers on disk (`.testchimp-plans`, `.testchimp-tests`). If not, the scaffold step of project-init is unfinished: write the file as described in [`project-init-testchimp.md`](./project-init-testchimp.md) (Key Area 2) first.

   ```yaml
   testsFolder: tests          # repo-root relative
   plansFolder: plans
   openapiRootPaths: []        # spec root files, folders or globs, e.g. services/*/openapi.yaml
   # defaultBranch: main       # only for Bitbucket, which does not expose it
   ```

4. Make sure `.gitignore` covers secrets only (`.testchimp/creds.json`, `.testchimp/mcp.json`, `**/.testchimp/coverage/`) and **not** all of `.testchimp/`, or `git-sync.yml` cannot be committed. Raw coverage is never synced (the CLI and the Action skip any `.testchimp/` folder inside a mapped folder), but it still must not be committed.

## Plan, then approve

Show a short plan before changing files: provider detected, the file you will add or edit, the paths the job triggers on, the branch name, and the one thing the user must do (store the secret). Get approval. Skip the approval only when the user's prompt already says to go ahead.

## 1. Detect the provider

Use `git remote get-url origin`:

| Remote host | Provider | File |
|---|---|---|
| `github.com` (or GitHub Enterprise) | GitHub Actions | `.github/workflows/testchimp-git-sync.yml` |
| `gitlab.com`, a self-hosted GitLab, or a repo that already has `.gitlab-ci.yml` | GitLab CI | job in `.gitlab-ci.yml` |
| `bitbucket.org`, or a repo that already has `bitbucket-pipelines.yml` | Bitbucket Pipelines | step in `bitbucket-pipelines.yml` |
| anything else (Jenkins, CircleCI, Buildkite, Azure DevOps, ...) | Other CI | a shell step the user pastes into their CI |

If the host is ambiguous, ask once.

## 2. Write the job

Generate the **trigger paths** from `.testchimp/git-sync.yml`. Run `npx -y @testchimp/cli@latest git-sync --print-trigger-paths` (local, needs no key): it prints `<testsFolder>/**`, `<plansFolder>/**`, the folder of **every file an OpenAPI root references** (shared schemas can live outside the spec's folder) and the config file, one per line. If the CLI is unavailable, derive the same list by hand: follow each root's local `$ref`s and list those folders. Then always add **the workflow file itself**; listing it makes the push that adds it the first heartbeat.

`openapiRootPaths` entries are spec **root** files, folders, or globs (`services/*/openapi.yaml`, `**/openapi.{yaml,json}`); the job follows each root's local `$ref`s anywhere in the repo and uploads exactly that set. Tell the user to re-run the command (or add the folder to the path filter) when a spec later references a file in a new folder. A spec with an unresolved reference is skipped with a warning in the job log.

**GitHub** (`.github/workflows/testchimp-git-sync.yml`):

```yaml
name: TestChimp git sync
on:
  push:
    paths:
      - 'tests/**'
      - 'plans/**'
      - '.testchimp/git-sync.yml'
      - '.github/workflows/testchimp-git-sync.yml'
  workflow_dispatch:
    inputs:
      force_baseline:
        description: 'Upload full trees for configured roots'
        required: false
        default: 'false'
jobs:
  sync:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: testchimp/restricted-git-sync@v1
        with:
          api-key: ${{ secrets.TESTCHIMP_API_KEY }}
          force-baseline: ${{ github.event.inputs.force_baseline || 'false' }}
```

**GitLab** (job in `.gitlab-ci.yml`; the variable must be **masked and not protected**, because protected variables are not passed to feature branches). The job has no `stage:`, so it runs in `test`; if the file declares `stages:` without `test`, add `stage:` with one of the declared stages:

```yaml
testchimp-git-sync:
  image: node:20
  variables:
    GIT_DEPTH: "0"
  rules:
    - if: '$CI_PIPELINE_SOURCE =~ /^(web|api|trigger)$/'
    - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH'
      changes:
        - tests/**/*
        - plans/**/*
        - .testchimp/git-sync.yml
        - .gitlab-ci.yml
  script:
    - npx -y @testchimp/cli@latest git-sync
```

**Bitbucket** (step in `bitbucket-pipelines.yml`; the variable must be **Secured**; Bitbucket gives the job no default branch, so put `defaultBranch` in `git-sync.yml`):

```yaml
pipelines:
  default:
    - step:
        name: TestChimp git sync
        image: node:20
        clone:
          depth: full
        condition:
          changesets:
            includePaths:
              - "tests/**"
              - "plans/**"
              - ".testchimp/git-sync.yml"
              - "bitbucket-pipelines.yml"
        script:
          - npx -y @testchimp/cli@latest git-sync
  custom:
    testchimp-git-sync:
      - step:
          name: TestChimp git sync (manual)
          image: node:20
          clone:
            depth: full
          script:
            - npx -y @testchimp/cli@latest git-sync --force-baseline
```

**Other CI**: run `npx -y @testchimp/cli@latest git-sync` from the repo root with full history and `TESTCHIMP_API_KEY` available. If the CI does not expose them, set `TESTCHIMP_GIT_PROVIDER` (`GITHUB|GITLAB|BITBUCKET`), `TESTCHIMP_GIT_REPOSITORY` (provider path, `owner/name`), `TESTCHIMP_GIT_BRANCH`, `TESTCHIMP_GIT_AFTER_SHA`, optionally `TESTCHIMP_GIT_BEFORE_SHA`, `TESTCHIMP_GIT_DEFAULT_BRANCH`, `TESTCHIMP_GIT_HOST_URL` (self-hosted).

Staging or enterprise backends: set `TESTCHIMP_BACKEND_URL` (CLI) or the `backend-url` input (Action) to the featureservice URL; do not hard-code the SaaS URL.

## 2b. Write the history job (always on)

Add this beside the sync job, with **no path filter**, so it runs on every push to every branch. It reports commit metadata so TestChimp can list branches and commits and work out which commits are in a release, without the GitHub App. It needs `@testchimp/cli` ≥ 2.7.0 (`npx -y @testchimp/cli@latest git-history`), `TESTCHIMP_API_KEY` (the same CI key), and **read access to the repo for the job's own checkout token**. It fetches commit objects only (`--filter=tree:0`, no files), so it stays fast on large repos, and does that fetch itself.

**GitHub** (second file `.github/workflows/testchimp-git-history.yml`; keep `persist-credentials: false` because the job passes the token itself):

```yaml
name: TestChimp git history
on:
  push:
    branches: ['**']
jobs:
  history:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 1
          persist-credentials: false
      - run: npx -y @testchimp/cli@latest git-history
        env:
          TESTCHIMP_API_KEY: ${{ secrets.TESTCHIMP_API_KEY }}
          TESTCHIMP_GIT_TOKEN: ${{ github.token }}
```

**GitLab** (second job in `.gitlab-ci.yml`, no `changes:`; the default clone credentials are used):

```yaml
testchimp-git-history:
  image: node:20
  variables:
    GIT_DEPTH: "1"
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH'
  script:
    - npx -y @testchimp/cli@latest git-history
```

**Bitbucket** (a second step in the branch pipeline, no `condition:`; set `TESTCHIMP_GIT_TOKEN` as a **Secured** repository variable holding a read-only repository access token if the step's own fetch is refused):

```yaml
pipelines:
  branches:
    '**':
      - step:
          name: TestChimp git history
          image: node:20
          clone:
            depth: 1
          script:
            - npx -y @testchimp/cli@latest git-history
```

**Other CI**: run `npx -y @testchimp/cli@latest git-history` on every push with the same `TESTCHIMP_GIT_*` overrides as the sync job, and `TESTCHIMP_GIT_TOKEN` (a read-only token) when the checkout has no fetch credentials.

The first run also sends a one-off seed (default branch tip, plus branches active in the last 90 days). Later runs send only the new commits. A manual rerun with `--seed` resends the seed. The job is safe to retry: every message carries a deterministic id.

If the repo already has a push workflow, add the history job to it **only if it has no path filter**; otherwise create the separate file.

## Forcing a full resync

A manually started run always uploads the mapped folders in full (GitHub `workflow_dispatch`, GitLab `web`/`api`/`trigger` pipelines; the Bitbucket custom pipeline and other CI pass `--force-baseline`). Use it when the job log says an OpenAPI spec was not synced (the server needed files the job could not provide) and the user has fixed it, or when the TestChimp side looks out of date. Start it for the user:

- GitHub: `gh workflow run testchimp-git-sync.yml --ref <branch>` (the workflow must have `workflow_dispatch:` on that branch), then `gh run watch`.
- GitLab: `glab ci run --branch <branch>`.
- Bitbucket: tell the user to start the `testchimp-git-sync` custom pipeline (or `POST /2.0/repositories/<workspace>/<repo>/pipelines/` with a `custom` selector, if they have a token).

Never run `npx @testchimp/cli@latest git-sync` locally: the CI key is a CI secret, not on this machine.

## 3. Secret

Tell the user, once, where to store the key for their provider (the UI shows the same steps in a popover on the Suggested next steps card):

- **GitHub**: repo Settings → Secrets and variables → Actions → New repository secret `TESTCHIMP_API_KEY`, or `gh secret set TESTCHIMP_API_KEY` in the repo.
- **GitLab**: Settings → CI/CD → Variables → `TESTCHIMP_API_KEY`, **Mask** on, **Protect** off.
- **Bitbucket**: Repository settings → Pipelines → Repository variables → `TESTCHIMP_API_KEY`, **Secured** on.
- **Other**: a secret named `TESTCHIMP_API_KEY` in that CI.

Optionally confirm the **name** exists (never the value): `gh secret list`, or `glab variable list` when the CLI is installed and authenticated. If it is missing, remind the user once and continue: the job warns and skips until the secret exists, it never fails CI. If the repo already has a `TESTCHIMP_API_KEY` holding a full-access key, ask the user to replace it with the CI integration key.

## 4. Push a branch and wait for the first heartbeat

1. Commit the CI file (and `.testchimp/git-sync.yml` if it was missing) on a branch named **`testchimp-mapped-folder-monitoring`** and push it. The commit touches the trigger paths, so CI runs from that branch.
2. Poll **`get-git-folder-mapping`** every 15–20 seconds, up to about 5 minutes, until **`registeredAtMillis`** is set (the first run from **any branch** registers; no merge is needed for that).
   - If the secret is not set yet, say what is missing and keep waiting; the user can add it and re-run the job (GitHub: **Run workflow**; GitLab: **Run pipeline**; Bitbucket: the custom pipeline).
   - If `registeredAtMillis` stays empty, go to Troubleshooting.
3. On success, say that monitoring is connected and that the Suggested next steps card turns green.
4. Raise a **PR/MR to the default branch** for the CI file (use the provider CLI when authenticated: `gh pr create`, `glab mr create`; otherwise give the user the compare URL) and **tell the user to merge it**, so the job also runs on the default branch. Do not wait for the merge.
5. **Set the release branch** by following [`release-branch.md`](./release-branch.md): work it out from the repo or ask, call **`update-release-branch`**, and if it is not the default branch, get the CI file into it too.
6. Hand back the next setup step ([`onboarding-next-step.md`](./onboarding-next-step.md)).

## What "done" means

TestChimp marks the follow-up done on the **first heartbeat from any branch** and then shows "Last synced …" with the commit. Merging the workflow to the default branch is still needed for syncs from the default branch; say so, but do not block on it.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Job did not run | The push did not touch a trigger path (the CI file itself is listed, so check it was committed), or Pipelines is disabled (Bitbucket: Repository settings → Pipelines). |
| Job ran, log says `TESTCHIMP_API_KEY is not set` | Secret missing or, on GitLab, protected (feature branches cannot read it). Fix and re-run. |
| `eligibility auth failed HTTP 401/403` | The key is wrong or is not a CI integration key. Create a fresh **CI integration** key and replace the secret. |
| Job says a full git connection is active | The project is connected through the GitHub App or token, so CI sync is paused by design. Nothing to do. |
| First sync uploads everything every time | Shallow clone. Use `fetch-depth: 0` (GitHub), `GIT_DEPTH: "0"` (GitLab) or `clone: depth: full` (Bitbucket). |
| Self-hosted GitLab / Bitbucket Server | Set `TESTCHIMP_GIT_HOST_URL` to the instance base URL (GitLab sets it automatically as `CI_SERVER_URL`). |
| Release shows "approximate" commits, or the branch picker is empty | The history job is missing, path-filtered, or has not run on that branch yet. It must run on every push with no path filter. |
| History job: `fetch` refused / 401 | The job cannot read the repo. GitHub: keep `permissions: contents: read` and pass `TESTCHIMP_GIT_TOKEN: ${{ github.token }}`. Bitbucket / other CI: set `TESTCHIMP_GIT_TOKEN` to a read-only token. |
| Job still runs an old CLI / Action | The workflow pins a version. Switch GitLab/Bitbucket/other CI to `npx -y @testchimp/cli@latest git-sync`, and GitHub to `testchimp/restricted-git-sync@v1` (floating major tag). |

Full guide for users: https://testchimp.io/docs/integrations/code-repository/mapped-folder-monitoring/

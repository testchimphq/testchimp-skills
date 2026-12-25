# Release branch

The branch the team releases from. A verified test goes stale when its code changes on this branch. Empty means the repository default branch.

Run this once git sync is wired: after mapped folder monitoring registers ([`mapped-folder-monitoring.md`](./mapped-folder-monitoring.md)), or during project init when the git connection is already `full` or `ci_workflow`. Skip it when `gitConnectionKind` is `none`.

## 1. Read the current setting

Call **`get-release-branch`**. If it already names a branch, report it and stop, unless the user asked to change it. If the tool is missing (older CLI), ask the user to set it in TestChimp → Project Settings → Verified Tests.

## 2. Work it out from the repo

Look before asking:

- **Deploy and release pipelines** (`.github/workflows/*`, `.gitlab-ci.yml`, `bitbucket-pipelines.yml`, other CI config): which branch triggers the production deploy, publish or release job, or which branch release tags are cut from. This is the strongest signal.
- **Release docs and config** (`CONTRIBUTING.md`, `RELEASING.md`, `release-please`, `semantic-release`): the branch they name.
- **Branches** (`git branch -r`, `git remote show origin`): long-lived `develop`, `release`, `production` or `main`. A branch name alone is not proof.

## 3. Set it

- **Clear** (the production pipeline or release docs name one branch, and nothing contradicts it): call **`update-release-branch`** with it, then tell the user which branch, what showed it, and that it can be changed in Project Settings → Verified Tests.
- **Unclear** (no signal, or signals disagree): ask which branch releases are made from, offering what you found. Then call **`update-release-branch`**.

`releaseBranchName` is the branch name without `origin/`; pass an empty string for the repository default. `branch_seen: false` means TestChimp has not seen that branch yet: check the spelling (with CI sync it is also expected until the branch has had a push that ran the job). On **403**, ask an org admin to set it in Project Settings → Verified Tests. If the user does not answer, leave the default and say so.

## 4. CI sync: the job must be on the release branch

With `ci_workflow`, TestChimp only sees changes on branches where the sync job runs. If the release branch is not the default branch, raise a PR/MR with the CI file and `.testchimp/git-sync.yml` into the **release branch** too.

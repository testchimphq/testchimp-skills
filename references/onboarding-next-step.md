# Onboarding next step (hand-back)

New TestChimp projects show a setup guide on the dashboard: create project → connect your agent → initialize the project → author a few test plans → run QA → create a release. When those six are done or skipped, **Suggested next steps** cover requirement coverage, verify a test, code coverage, mapped folder monitoring, invite teammates, and CI test execution. The agent does most of the main steps, so when a workflow finishes, tell the user what comes next instead of leaving them to work it out.

## When

At the very end of these commands (for catalog workflows, after the closing `report-agent-action`):

- `/testchimp connect-project`
- `/testchimp project-init` (`project-init`)
- `/testchimp setup mapped folder monitoring` (`setup-mapped-folder-monitoring`)
- `/testchimp author plans` (`author-plans`)
- `/testchimp run-qa` (`run-qa`)
- `/testchimp create release` (`create-release`)
- `/testchimp invite team`
- `/testchimp setup feature flag coverage` (`setup-feature-flag-coverage`)
- `/testchimp setup trace coverage` (`setup-trace-coverage`)
- `/testchimp configure execution of tests in CI`
- `/testchimp init` (`init`, legacy)

Skip it in `--mode=non-interactive` runs and for any other workflow.

## How

1. Call **`get-onboarding-status`** (MCP) or `testchimp get-onboarding-status` (CLI). Pass `userId` when you have the workspace user (same value you use for `report-agent-action`).
2. Read the response (protobuf JSON, camelCase):
   - `nextStepCommand` — the `/testchimp …` command to suggest next. Empty means the next step happens in the TestChimp UI, setup is done, or only follow-ups remain.
   - `steps[]` — main guide only: `{ id, state, command, subItems? }` with ids `LAUNCHPAD_STEP_*` and states `LAUNCHPAD_TODO | LAUNCHPAD_DONE | LAUNCHPAD_SKIPPED | LAUNCHPAD_STUCK`.
   - `followUps[]` — suggested next steps, same shape. Includes `LAUNCHPAD_STEP_CONNECT_REPO` (mapped folder monitoring), `LAUNCHPAD_STEP_REQUIREMENT_COVERAGE`, `LAUNCHPAD_STEP_VERIFY_TEST`, `LAUNCHPAD_STEP_CODE_COVERAGE`, `LAUNCHPAD_STEP_INVITE_TEAM`, `LAUNCHPAD_STEP_CI_EXECUTION`.
   - `completed` — every **main** step is done, skipped, or stuck (complete-with-gaps). Follow-ups (including mapped folder monitoring) do **not** block `completed`.
   - `visible` — the project is on the setup launchpad (new projects only).
3. If `visible` is not `true`, stop: existing projects get no hand-back.
4. Treat **`LAUNCHPAD_STUCK` and `LAUNCHPAD_SKIPPED` as closed** for sequencing. Do **not** re-suggest that step’s command, and do **not** mention its gaps (folder mapping, skipped git, and so on) on ordinary hand-backs. `nextStepCommand` already skips them; follow it.
5. Tell the user in **one short line**, using the first that applies:
   - `nextStepCommand` is non-empty: "Next: run `<nextStepCommand>`." Optionally one short reason for **that** next step only (from its title/purpose). Nothing about earlier stuck or skipped steps.
   - `completed` is true: "Setup is done — see Suggested next steps in TestChimp (requirement coverage, verify a test, mapped folder monitoring, invite teammates, CI)." Say it once per session at most.
   - First **TODO** follow-up is `LAUNCHPAD_STEP_VERIFY_TEST` and `nextStepCommand` is empty (main list not finished yet is rare): "Next: open a test in TestChimp, watch its run video and Verify it." Prefer the completed line above when `completed` is true.
   - Never suggest `/testchimp init`.
   - If you just ran `/testchimp connect-project` and `nextStepCommand` is still `/testchimp connect-project`, do not repeat it: follow [`connect-project.md`](./connect-project.md) (missing `TESTCHIMP_USER_ID` or an old CLI) and name the step after it.
6. **Do not** invent lines like "run `/testchimp project-init` (folder mapping still open)" or "After that, …" when `nextStepCommand` already names a later step. Mid-launchpad hand-backs are only the immediate next command (or the UI step above).
7. **Do not** treat `LAUNCHPAD_STEP_CONNECT_REPO` as a main-step next command. It lives in `followUps[]` only; `nextStepCommand` will not name `/testchimp setup mapped folder monitoring` once the main list is done. Use the create-release gap nudge below (or the completed Suggested next steps line) instead.

## After `/testchimp create release` only — mapped folder monitoring gap

When the workflow you just finished is **`create-release`**, after the normal next-step line above, check whether TestChimp is still not watching the repo. Look in **`followUps[]`** (not `steps[]`):

- `LAUNCHPAD_STEP_CONNECT_REPO` is `LAUNCHPAD_SKIPPED` or `LAUNCHPAD_TODO`, **or**
- `LAUNCHPAD_STEP_PROJECT_INIT` is `LAUNCHPAD_STUCK` (folder mapping still open, older projects)

If so, add **one** extra sentence nudging the gap, for example: "TestChimp isn't syncing your plans and tests yet — run `/testchimp setup mapped folder monitoring` (no GitHub App needed) so coverage and verification follow your repo." Do **not** re-run project-init from this hand-back; do **not** add this nudge after any other workflow.

CI executions can still bind without git (reporter path/title → stub SmartTests with empty script). Empty source in Studio after those runs means set up mapped folder monitoring (or connect git) and map the tests folder — see [`agent-quick-answers.md`](./agent-quick-answers.md#empty-smarttests-after-ci-when-git-was-skipped).

## Failure handling

The call is best-effort. If the tool is missing (older CLI/MCP), returns an error, or the backend answers 404, skip the hand-back silently — never fail or retry the workflow because of it. Never call `update-*` tools as part of this step; it is read-only.

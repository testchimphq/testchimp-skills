# Onboarding next step (hand-back)

New TestChimp projects show a setup guide on the dashboard: create project → connect your agent → initialize the project → run QA → create a release. When those five are done or skipped, **Suggested next steps** cover requirement coverage, verify a test, code coverage, mapped folder monitoring, invite teammates, and CI test execution. The agent does most of the main steps, so when a workflow finishes, tell the user what comes next instead of leaving them to work it out.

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
- `/testchimp setup testchimp gateway` (`setup-testchimp-gateway`)
- `/testchimp setup trace coverage` (`setup-trace-coverage`)
- `/testchimp configure execution of tests in CI`
- `/testchimp init` (`init`, legacy)

Skip it in `--mode=non-interactive` runs and for any other workflow.

If the **`create-project` MCP tool** created the project in this run (`created: true`), tell the user once: "Visit https://prod.testchimp.io to track onboarding progress." Do this even when the rest of this hand-back is skipped. Skip it when you already said it after `create-project`.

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
5. Hand off, using the first that applies:
   - `nextStepCommand` is non-empty, in three short parts: **what you got** (one sentence with a real number or name from this session), **why the next step matters** (one sentence, see the table), then "Next: run `<nextStepCommand>`." Nothing about earlier stuck or skipped steps.
   - `completed` is true and you just finished something other than `create-release`: "Setup is done. See Suggested next steps in TestChimp (requirement coverage, verify a test, mapped folder monitoring, invite teammates, CI)." Say it once per session at most.
   - Never suggest `/testchimp init`.
   - If you just ran `/testchimp connect-project` and `nextStepCommand` is still `/testchimp connect-project`, do not repeat it: follow [`connect-project.md`](./connect-project.md) (missing `TESTCHIMP_USER_ID` or an old CLI) and name the step after it.

   | Next step | Why it matters (adapt the facts, keep the meaning) |
   |---|---|
   | `/testchimp project-init` | "Your repo is linked to <project>. Project setup tells your agent where plans and tests live and how to reach your app, so it can test it. It takes about 5-8 minutes." |
   | `/testchimp run-qa` | "Your project is ready. Run QA writes and runs tests for your app and explores it for UX problems. You will use it on every change." |
   | `/testchimp create release` | "<N> tests are in place. A release pulls test results, coverage and UX findings into one readiness view. Create one before you ship." |

6. **Do not** invent lines like "run `/testchimp project-init` (folder mapping still open)" or "After that, …" when `nextStepCommand` already names a later step. Mid-launchpad hand-backs are only the immediate next command.
7. **Do not** treat `LAUNCHPAD_STEP_CONNECT_REPO` as a main-step next command. It lives in `followUps[]` only; `nextStepCommand` will not name `/testchimp setup mapped folder monitoring` once the main list is done. Use the create-release gap nudge below (or the completed Suggested next steps line) instead.

## After the first `/testchimp create release`: show the release

When you just finished `create-release` with `first_release: true` in its plan, give the `releaseUrl` that **`get-release`** (`detail=GATE`) returned for **that release** in Phase E (`upsert-release` returns the same link). Give it exactly as returned: never build the URL yourself, and never use another release's link.

> Your first release is ready: <releaseUrl>
> Open it to see which tests passed, which scenarios they cover, and the UX problems ExploreChimp found.
> From here your loop is: run QA on each change, then create a release before you ship.

Mention ExploreChimp only if it ran. If the release's test run shows no pass or fail results, do not call it ready: say no test results are attached yet and offer to attach or run them. If the response has no `releaseUrl`, this server does not provide links: name the release and say nothing about a link. For a later release, give `releaseUrl` in one line.

### Then: verification (once)

Only on the first release, when `LAUNCHPAD_STEP_VERIFY_TEST` in `followUps[]` is `LAUNCHPAD_TODO` and `verifyTestsUrl` is present, add this after the release message:

> **Make your tests something you can trust.**
> Tests written by an agent lack accountability: often no one has checked that they cover the scenario they claim to.
> TestChimp records each test run as video. Watch it on the platform and, if the test does what it says, mark it verified. At release time, your team then knows which scenarios are covered by verified tests.
> When your agent changes a verified test, TestChimp asks you to check it again, so you can keep trusting your suite.
> Start here: <verifyTestsUrl>

For a project with only API tests there is no video: replace the video sentence with "Check each test's run result on the platform and, if the test does what it says, mark it verified."

## After `/testchimp create release` only — mapped folder monitoring gap

When the workflow you just finished is **`create-release`**, after the messages above, check whether TestChimp is still not watching the repo. Look in **`followUps[]`** (not `steps[]`):

- `LAUNCHPAD_STEP_CONNECT_REPO` is `LAUNCHPAD_SKIPPED` or `LAUNCHPAD_TODO`, **or**
- `LAUNCHPAD_STEP_PROJECT_INIT` is `LAUNCHPAD_STUCK` (folder mapping still open, older projects)

If so, add **one** extra sentence nudging the gap, for example: "TestChimp isn't syncing your plans and tests yet. Run `/testchimp setup mapped folder monitoring` (no GitHub App needed) so coverage follows your repo." Do **not** re-run project-init from this hand-back; do **not** add this nudge after any other workflow.

CI executions can still bind without git (reporter path/title → stub SmartTests with empty script). Empty source in Studio after those runs means set up mapped folder monitoring (or connect git) and map the tests folder — see [`agent-quick-answers.md`](./agent-quick-answers.md#empty-smarttests-after-ci-when-git-was-skipped).

## After the first `/testchimp create release`: the other coverage lenses (once)

Only when you just finished `create-release` with `first_release: true` and its test run shows pass or fail results. Put it **last** in the message: after the release message, the verification pitch and the mapped folder monitoring sentence, whichever of those apply. Follow [`coverage/README.md`](./coverage/README.md) to check what each lens needs.

> What you have now is one coverage lens: requirement coverage. TestChimp measures five more:
> - API schema coverage
> - Full-stack code coverage
> - Feature flag coverage
> - Real user behaviour coverage
> - Trace pathway coverage (Enterprise)
>
> Want to set up one of these for this project?

- Mark a lens that is already set up as "(set up)". If the organisation's plan does not include one, say which plan does.
- Offer only. Change nothing until the user picks a lens, then follow its file in [`coverage/`](./coverage/README.md).
- If the user says no or ignores it, do not raise it again.

## Failure handling

The call is best-effort. If the tool is missing (older CLI/MCP), returns an error, or the backend answers 404, skip the hand-back silently — never fail or retry the workflow because of it. Never call `update-*` tools as part of this step; it is read-only.

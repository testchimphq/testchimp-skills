# Feature flag coverage: reading arms and closing gaps

Per user story, TestChimp shows which feature flags matter to it and which **arms** (values) of each flag the linked tests actually ran. This playbook is how agents read that and close the untested arms. It is used by **`upkeep`** (fix-coverage-gaps), **`run-qa`**, and any request such as "untested flag variants" or "which flag arms do we not test". Setup of the app itself is [`setup-feature-flag-coverage.md`](./setup-feature-flag-coverage.md).

Vocabulary, sources and the arm model are defined in the setup playbook ([What it is](./setup-feature-flag-coverage.md#what-it-is)). Docs: [Feature Flag Coverage](https://testchimp.io/docs/coverage/feature-flag-coverage/intro/).

## Gate: only when evaluations exist

1. Call **`get-feature-flag-setup-status`** (CLI ≥ **2.0.8**).
2. **`anyEvaluationsIngested: false`** (or the tool is missing or errors): **skip silently** from `upkeep` / `run-qa`. Do not nag, do not add a plan section, do not suggest setup there. If the **user asked** about flag coverage, say flags are not set up yet and offer `/testchimp setup feature flag coverage`.
3. `anyEvaluationsIngested: true`: continue. Note `providerConnected`. If it is false, only arms some test has seen can be listed (no catalog), so "no untested arms" is weak evidence; mention the `settingsUrl` once.

## Reading `get-feature-flag-coverage`

```bash
# default: untested arms only, up to 20 stories
testchimp get-feature-flag-coverage --story-ordinal-ids 12,14
testchimp get-feature-flag-coverage --folder-path plans/stories/checkout
testchimp get-feature-flag-coverage --release 1.4.0 --max-stories 50
testchimp get-feature-flag-coverage --story-ordinal-ids 12 --all-arms     # include tested arms
```

Inputs: `scopes` (plan `FileScope`: `folderPath[]`, `ids[]`, `artifactType`; CLI `--folder-path`, `--artifact-type`), `storyOrdinalIds` (`US-<n>` numbers, no prefix), `branchName` (an unknown branch is **HTTP 400**: retry without it), `environment`, `release`, window (default last 30 days), `untestedOnly` (default **true**; CLI `--all-arms` sets false), `maxStories` (default 20, max 100). Full table: [`cli.md`](./cli.md) § Feature Flag Coverage.

Output, per story: `storyOrdinalId`, `storyTitle`, `armsCovered` / `armsTotal` / `untestedArmCount`, **`linkedScenarios`** (`ordinalId`, `title`), and **`flags[]`**:

| Field | Read it as |
|-------|------------|
| `flagKey`, `displayName`, `kind` | the flag (`BOOLEAN`, `MULTIVARIATE`, `JSON_OR_NUMBER`) |
| `relevance` | `AUTO` (seen in the story's linked tests), `PINNED` (a user said it matters), `EXCLUDED` is dropped from the default view |
| `catalogKnown`, `archived` | `false` / `true` means the provider no longer lists it: low priority, check before writing tests |
| `arms[].variantKey` | the value to put the app into |
| `arms[].status` | `ARM_UNTESTED`: no in-scope run recorded it. `ARM_TESTED`: a run recorded it from `FRONTEND` or `BACKEND`. `ARM_TESTED_FORCED`: only `FORCED` evidence. `ARM_IGNORED`: a human chose **Ignore gap** in TestChimp; **never work it** |
| `arms[].rolloutPercent` | share of users the provider serves this arm to (when the catalog has it) |
| `arms[].inCatalog` | `false`: a test saw this arm but the provider catalog does not list it |
| `arms[].sources` | which sources recorded it |
| `arms[].coveringTests` | `testId`, `testName`, `latestFailed`: tests that ran this arm (a failing one is weak coverage: fix it first) |

Top level: `matchingStoryCount` and **`truncated`** (more stories exist than returned: narrow the scope or raise `--max-stories`, do not assume the rest are clean), `flagsRelevant`, `armsCovered`, `armsTotal`, `observedUnmappedFlagKeys` (flags tests saw that are linked to no story), `coverageUrl`.

**Prioritise:** untested arms with high `rolloutPercent` first (most users get them), then by the business weight of the story and its `linkedScenarios`, and arms of flags on journeys already in the plan. Absent `rolloutPercent` means unknown, not zero. A 0 % arm (dark launch) is still worth one run before it ships.

Untested arms are a **test coverage problem**: the fix is a meaningful test of the scenario in that arm, never an empty "visit the page" run. Assertions must check the behaviour that differs in that arm.

## Closing an untested arm

For each chosen story, flag and arm:

1. Take a **`linkedScenarios`** entry and the existing test for it (`coveringTests` of another arm, or the scenario's linked tests). If the scenario has no test, plan a new one through [`create-tests.md`](./create-tests.md) (the arm is part of its Arrange).
2. Prefer **extending or parametrising the existing test** over a new file: one test body, run once per arm, assertions that differ per arm made explicit.
3. Put the app into the arm (next section), run the test, and let capture record it. Tests need no flag-specific reporting code.
4. Re-read with `get-feature-flag-coverage --story-ordinal-ids <n>` after the run and confirm the arm is `ARM_TESTED` (or `ARM_TESTED_FORCED`, and say so). Report `armsCovered` / `armsTotal` before and after.

## Putting the app into a given arm

In order of preference. Stop at the first that works for the flag and say which one you used.

### 1. Provider targeting (real evidence)

Target the **test user or test environment** to the arm in the provider (LaunchDarkly, PostHog or Statsig targeting rules, or a per-environment override). The app then evaluates the flag for real, so the arm is recorded as `FRONTEND` or `BACKEND`: the strongest evidence, and the only one that also exercises backend-evaluated flags.

The agent has **no provider write access** and never asks for credentials. So this is a **user step**: write it into the plan as the exact request (flag key, arm, the targeting key the tests use, for example the seeded user's key or attribute, which environment) and continue with options 2 and 3 for anything that cannot wait. Verify provider-specific details against the provider's current docs before describing them.

### 2. The app's own override

Many apps honour a test-only override: a query parameter, cookie, local-storage key, request header, dev-tools panel or a seed endpoint. **Find it by reading the repo's existing tests and fixtures first** (search for the flag key, `variant`, `feature`, `override`, `localStorage`, `cookie`, in `tests/`, `fixtures/`, `shared/`), then the app code that reads it. Do not invent an override the app does not implement; adding one to product code is a product change, so put it in the plan for approval.

- If the override changes what the SDK returns, the SDK still evaluates and reports, so the arm is recorded normally.
- If the override **bypasses** the SDK (nothing is evaluated, so nothing is reported), pin the evidence yourself with `testchimp.flags.force(flagKey, variant)` (below).

### 3. Mock the provider bootstrap (recorded `FORCED`)

For flags the **browser** evaluates, mock the provider's client response with `page.route` and `route.fulfill`. The `@testchimp/playwright` fixture recognises these client endpoints and records every flag in the mocked payload as **`FORCED`**, with no extra code:

| Provider | Endpoint the fixture recognises | Payload it reads |
|----------|----------------------------------|------------------|
| LaunchDarkly | `*.launchdarkly.com` `/sdk/evalx/…` or `/sdk/eval/…` | object keyed by flag key, each with `value` |
| PostHog | `/decide` or `/flags` | `featureFlags` (decide), or `flags` with `variant` / `enabled` (flags) |
| Statsig | `/v1/initialize` | `feature_gates`, **only** when the request body has `hash: "none"`; otherwise not detected: use `force()` |

Fulfil with `json:` (or a JSON string / buffer body); other body shapes are not parsed. Patch the real response so unrelated flags keep their real values:

```ts
await page.route('**/sdk/evalx/**', async (route) => {
  const response = await route.fetch();
  const flags = await response.json();
  flags['new-checkout'] = { ...flags['new-checkout'], value: true }; // the arm to run
  await route.fulfill({ response, json: flags });
});
```

Check the provider's current docs for the exact endpoints and payload your SDK version uses before relying on this. Mocking follows [`mocking_strategy.md`](./mocking_strategy.md). It only affects **browser-evaluated** flags: a flag the backend evaluates is untouched, so use option 1 or 2 for it.

**`testchimp.flags.force(flagKey, variant)`** (from `@testchimp/playwright`) records a `FORCED` arm for the running test. Use it **only** when the value is pinned some other way that the fixture cannot see (option 2 bypassing the SDK, a cookie, a seed endpoint). It does not change the app. It is a no-op outside a TestChimp fixture or with capture disabled. Do not call it alongside a recognised bootstrap mock: that already records the arm.

### FORCED-only coverage is weaker evidence

`ARM_TESTED_FORCED` shows as covered with a "forced" marker, but it proves only that the UI works when handed that value. It does not show the provider can serve the arm, that targeting or rollout rules work, or that backend code ran. So:

- Prefer upgrading to real evidence (option 1) for high-`rolloutPercent` arms and for flags on release-critical journeys.
- Say in your report which arms are forced-only. Do not present them as equal to real coverage.
- `get-feature-flag-coverage` hides them under the default `untestedOnly=true`; use `--all-arms` to review them.

## Pin or exclude a flag for a story

Which flags a story shows is automatic (**AUTO**): flags evaluated in its linked tests' runs. Use **`set-story-feature-flag-relevance`** when that is wrong. It is idempotent.

```bash
testchimp set-story-feature-flag-relevance --story-ordinal-id 12 --flag-key new-checkout --state PINNED
testchimp set-story-feature-flag-relevance --story-ordinal-id 12 --flag-key nav-banner --state EXCLUDED
testchimp set-story-feature-flag-relevance --story-ordinal-id 12 --flag-key nav-banner --state AUTO   # undo
```

| State | When |
|-------|------|
| `PINNED` | The flag gates the story's feature but no linked test has evaluated it yet (new flag, or tests never reach it), so it would never appear. Also for a key in `observedUnmappedFlagKeys` that clearly belongs to the story. Needs the flag in the provider catalog (or later evaluations) to show arms. |
| `EXCLUDED` | The flag is unrelated to the story but its tests evaluate it anyway: a global layout flag, an ops kill switch, an analytics or banner flag. |
| `AUTO` | Remove an earlier override. |

Rules: both changes alter what the team sees, so **list each in the plan** (story, flag, state, one-line reason) and apply after approval. **Never exclude a flag to make a gap disappear.** Exclude only with a reason about the story, not about test effort. Use the numeric `storyOrdinalId` (no `US-` prefix) or `storyId`.

## Report

In the plan and the final report, per story: flag, arms closed, how each was put in the arm (provider targeting requested / app override / mocked bootstrap / `force()`), evidence class (real or forced), arms still untested and why (user step pending, backend-only flag without echo, out of scope), any pin/exclude applied, and `armsCovered` / `armsTotal` before and after.

## When you are done

Give the user the link to this lens's results page: [`coverage/README.md`](./coverage/README.md#send-the-user-to-the-results).

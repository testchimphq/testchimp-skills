# Fix code coverage: close gaps under a path

## Command routing note

Read this note after this file is loaded.

[`references/fix-code-coverage.md`](fix-code-coverage.md): read gaps with `get-code-coverage-tree` then `get-code-coverage` for the given release, path and layers; **skip ignored code** (`ignoreState`, `ignored` bucket) and never un-ignore; write or extend tests, run against the instrumented SUT, report. Not a `run-qa` / `upkeep` subflow.

Used when the user pastes a prompt that starts with **`/testchimp fix code coverage`** (the **Fix coverage** action on a row of the release code coverage tree in TestChimp), or asks to raise code coverage for a folder, file or function. Setup of the instrumented run is [`setup-code-coverage.md`](./setup-code-coverage.md); run that first when `.testchimp/coverage.json` is missing.

## The prompt

The pasted prompt carries these lines. Read them as the scope; do not widen it.

| Line | Meaning |
|------|---------|
| `Release:` | the release to read coverage for (`release` on the tools) |
| `Path:` | a folder, file or component path from the tree; use it as the `path` of `get-code-coverage-tree` and the `pathPrefix` of `get-code-coverage` |
| `Function:` / `Function id:` | present only for one function; pass `functionId` to `get-code-coverage` |
| `Layers:` | which test layers count: `E2E`, `Unit/Integration` or both (`layers` on the tools: `E2E`, `UNIT`, `INTEGRATION`) |

## Steps

1. **Read the gaps.** Call `get-code-coverage-tree` with the release, the path and the layers to see the buckets under it. Then call `get-code-coverage` with `states` of the uncovered and partial states, `pathPrefix` set to the path (or `functionId` for one function) to list the functions. Page with `pageToken` until done, or narrow the path when `truncated` is true.
2. **Skip ignored code.** A node whose `ignoreState` is `IGNORED_DIRECT` or `IGNORED_INHERITED`, and the `ignored` bucket, are code the team chose not to track. They are not gaps: do not write tests for them, and do not un-ignore anything. If the whole path is ignored, say so and stop.
3. **Pick the layer.** Follow `Layers:`. Prefer the layer the project already uses for that code: unit or integration tests for logic that has them, a SmartTest (see [`create-tests.md`](./create-tests.md)) for behaviour reached through the UI or API.
4. **Write or extend tests** so the uncovered and partial functions run. Extend an existing test when one already targets the same behaviour. Keep each test about one behaviour; do not add assertions only to touch lines.
5. **Run them against the instrumented SUT** the way [`create-release.md`](./create-release.md#code-coverage-two-steps-both-required) describes, so the run reports coverage for the release.
6. **Report** which functions you covered, which you left and why (for example code only reachable in production, or generated code that the team may want to ignore in TestChimp). Offer to open an issue for anything left; never mark code ignored yourself, since ignoring is the user's choice in TestChimp. End with the code coverage results page link ([`coverage/README.md`](./coverage/README.md#send-the-user-to-the-results)).

Source code never leaves the machine: only hashes, signatures, paths and line numbers are uploaded.

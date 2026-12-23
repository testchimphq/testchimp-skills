# Requirement coverage

Which scenarios in your test plans have tests, and whether those tests passed.

**Plan:** all.

**Set up already?** Yes, always: it is on by default, with no setup command. It comes from the Playwright `scenario` annotations on tests ([`../write-smarttests.md`](../write-smarttests.md)) and their reported results. Read it with `get-requirement-coverage`.

## Flags and user steps

- **Flags:** none.
- **Where tests run (local and CI):** the `@testchimp/playwright` reporter and `TESTCHIMP_API_KEY`, so results are reported.
- **User steps:** store `TESTCHIMP_API_KEY` as a CI secret, if tests run in CI.

**Improve it:** `/testchimp run-qa` on each change; [`../author-plans.md`](../author-plans.md) for new scenarios; [`../upkeep.md`](../upkeep.md) for gaps.

**When you are done:** give the user the [results page link](./README.md#send-the-user-to-the-results).

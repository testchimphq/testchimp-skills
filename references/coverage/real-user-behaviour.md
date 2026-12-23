# Real user behaviour coverage (TrueCoverage)

Which things real users do in your app that no test covers. Command: `/testchimp setup truecoverage`; `/testchimp setup real user behaviour coverage` (or `behavior`) means the same.

**Plan:** `TRUE_COVERAGE` in `get-org-capabilities`, or `freeTrialActive: true`.

**Set up already?** Any of the signals in the [opt-in rule](../instrument-truecoverage.md#opt-in-rule).

## Flags and user steps

- **Flags:** no environment variable turns it on. The app's RUM `init` needs `projectId`, `apiKey` and an `environment` tag, which is not read from `TESTCHIMP_ENV` automatically.
- **No sampling in test environments:** keep `captureEnabled` true there. A session that is sampled out sends no events, so tests look as if they covered nothing. Sample in production only.
- **Tests:** specs use the `installTestChimp` fixtures barrel, with `TESTCHIMP_API_KEY` in the runner.
- **User steps:** deploy the instrumented app. Real user data appears only after it reaches the environment real users use; test runs need the instrumented build in the test environment too.

**Setup:** [`../instrument-truecoverage.md`](../instrument-truecoverage.md). Picking this lens is the user's opt-in.

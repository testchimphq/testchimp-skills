# Full-stack code coverage

Which functions changed in a release ran in end-to-end, unit or integration tests. Source never leaves the machine. Command: `/testchimp setup code coverage` (also `setup full stack code coverage`).

**Plan:** `CODE_COVERAGE` in `get-org-capabilities` (Growth, or the free trial).

**Set up already?** `.testchimp/coverage.json` exists at the repo root.

## Flags and user steps

| Flag | Where to set it | Needed |
|---|---|---|
| `TESTCHIMP_ENABLE_CODE_COVERAGE=1` | Test runner: local runs and the CI test job | Reporter 1.0.0 or later turns it on by itself when `.testchimp/coverage.json` exists; `0` turns it off |
| `TESTCHIMP_COVERAGE_SHARED=1` | Test runner | Only when other runs use the same server |
| `TESTCHIMP_COVER_ADDR` | The Go or Rust server under test (test environment only) | Only for their live mode |
| `TESTCHIMP_COVER_ALLOW_NONLOOPBACK=1` | Same server, in Docker | Only for live mode in a container |

- **Older reporters:** `@testchimp/playwright` before 1.0.3 reads only the older name `TESTCHIMP_CODE_COVERAGE`, which still works everywhere.
- **Also needed:** the server under test must be started with its collector (agent or instrumented build), as the setup playbook lists per language.
- **User steps:** restart or redeploy the test environment that way; for the CI upload step, store a CI key with the `ci_code_coverage_ingest` scope.

**Setup:** `/testchimp setup code coverage` → [`../setup-code-coverage.md`](../setup-code-coverage.md).

**Read and close gaps:** `get-code-coverage-tree`, then `get-code-coverage`.

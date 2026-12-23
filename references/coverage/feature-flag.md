# Feature flag coverage

Which variants of your feature flags tests have run. Command: `/testchimp setup feature flag coverage`.

**Set up already?** `get-feature-flag-setup-status` shows `anyEvaluationsIngested: true`.

## Flags and user steps

| Flag | Where to set it | Needed |
|---|---|---|
| `TESTCHIMP_FLAG_ECHO=1` | Node backend in **test environments only, never prod** | Only when the backend evaluates flags |

- **No test-side flag:** capture is on by default (`TESTCHIMP_DISABLE_FLAG_CAPTURE=1` turns it off).
- **User steps:** an org admin connects the provider in TestChimp under **Project settings → Integrations → Feature flags** (this is what reveals untested variants); restart or redeploy the test environment.

**Setup:** `/testchimp setup feature flag coverage` → [`../setup-feature-flag-coverage.md`](../setup-feature-flag-coverage.md). The user connects the flag provider; never ask for its credentials.

**Read and close gaps:** [`../feature-flag-coverage.md`](../feature-flag-coverage.md).

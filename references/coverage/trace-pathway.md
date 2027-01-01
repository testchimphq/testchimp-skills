# Trace pathway coverage (Enterprise)

Which request pathways seen in production traces no test takes. Command: `/testchimp setup trace coverage` (also `setup pathway coverage`, `setup trace pathway coverage`).

**Plan:** `TRACE_COVERAGE` in `get-org-capabilities`. A free trial does not enable it. Enterprise upgrade does. Without it, name the lens as Enterprise and do not offer setup. If the capability is on and no gateway is enrolled, start with `/testchimp setup testchimp gateway`.

**Set up already?** `get-pathway-coverage-setup-status` shows `nextStep: TRACE_SETUP_DONE`.

## Flags and user steps

| Flag | Where to set it | Needed |
|---|---|---|
| `TESTCHIMP_ENABLE_TRACE_TAGGING=1` | Test runner, **test environments only** | Always |
| `TESTCHIMP_TRACE_TAG_ORIGINS=<test origins>` | Test runner, **test environments only** | Always; never a production origin |

- **Also needed:** test APIs called cross-origin from the browser must allow the `x-testchimp-execution-id` header.
- **User steps:** create the gateway key and run the gateway; put the OTLP token in their secret manager; mark the test environments; upload the OpenAPI files; approve trace bundles. Never ask for any of these secrets in chat.

**Gateway install:** `/testchimp setup testchimp gateway` → [`../setup-testchimp-gateway.md`](../setup-testchimp-gateway.md).

**Setup:** `/testchimp setup trace coverage` → [`../setup-trace-coverage.md`](../setup-trace-coverage.md).

**Read and close gaps:** [`../upkeep.md`](../upkeep.md) § Pathway coverage.

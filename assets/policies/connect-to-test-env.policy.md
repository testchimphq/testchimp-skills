---
workflow-id: connect-to-test-env
version: 1.0.0
---

### Summary

How this project procures and connects to test environments for create-tests, smart smoke, ExploreChimp, and related flows.

### Pre-Execute Workflows

### Post-Execute Workflows

### Scoping Rules

Use the skill-wide rule (explicit scope → feature-branch changes → default branch). Narrow here only if needed.

## Local Agent

### When on a feature branch

<!--
REQUIRED: concrete local (or EaaS) bring-up for authoring SmartTests on a feature branch:

1. Single local-up command/script (or EaaS provision steps)
2. Explicit wait-for-healthy criteria
3. BASE_URL / backend URL mapping for the runner
4. Teardown notes if needed
5. If the repo has .testchimp/coverage.json: how to attach server collectors on this SUT
   (e.g. JaCoCo -javaagent=address=0.0.0.0 + container/containerClassesPath, Node --inspect=0.0.0.0:9229 + pathMap + inline source maps, coverage.py / dotnet-coverage bind mounts + pathMap, all host-published on 127.0.0.1 matching coverage.json). Suite BASE_URL must hit this process when
   TESTCHIMP_ENABLE_CODE_COVERAGE=1.

Pick one: local spin-up | EaaS (e.g. Bunnyshell) | custom instructions | SKIP (do not attempt feature-scoped QA env procurement; tell the user it was skipped)
-->

### When on default branch

<!-- Shared env (e.g. staging): how to connect; ensure .env-<env> has BASE_URL; or same local-up contract as feature branch -->

## CI / Cloud

<!--
REQUIRED for ChimpHands / GITHUB_ACTIONS agents — concrete on-runner (or EaaS MCP) bring-up:

1. Commands to start the stack ON THIS RUNNER (or provision via EaaS), health checks, BASE_URL / backend URLs
2. Env vars for Playwright/Mobilewright (same contract as Local Agent when applicable)
3. Teardown notes if needed

ALSO document (separately) how merge-gate / PR check workflows procure env — do NOT tell agents to
`gh workflow run` those checks as a substitute for (1). ChimpHands is already on a runner; it must
follow (1) then use that stack for create-tests / execute / fix failures.

Update this section when bring-up learnings change; bump version + upsert-policy.
-->

## Auth flows

<!--
When the product has sign-up / email verify / magic link / OTP / SMS / MFA / password reset:
record the approach so create-tests / run-qa reuse it. See references/auth-flows.md.

- Provider: <Clerk | Auth0 | Firebase | Supabase | Cognito | NextAuth | Lucia | Better Auth | custom>
- Ladder step: <1 provider test mode | 2 app flag | 3 seeded + storageState | 4 TOTP | 5 manual>
- Env / secret names only (never values)
- Setup / storageState path if used
- Seed or guarded bypass notes (non-prod only)
-->

## Performance testing (when enabled)

<!--
Required before load/volume (smoke may remain allowed):
- isolated load-safe target + health check (production denied by default)
- owner-approved max VUs/RPS/duration/data cardinality
- seed + teardown contract and namespace
- rate-limit/autoscaling/cost protections, observability, abort command
- external dependency modes; LLM defaults to deterministic mock

Do not derive absolute load from TestChimp/TrueCoverage observations.
-->

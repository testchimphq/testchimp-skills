# /testchimp setup testchimp gateway

> **Plan → approve → execute → report:** When this workflow runs **standalone**, write `knowledge/workflow_plans/setup-testchimp-gateway/<workflow_execution_id>.plan.md`, call **`upsert-plans-support-file`** (blocking), then require explicit user approval before Execute (unless `--mode=non-interactive` or policy `allow-execute-without-approval`). Before finishing standalone, run **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED` with `WORKFLOW` + `setup-testchimp-gateway`). Nested under a composite: reuse the parent plan (parent closes). See [`policies-and-traceability.md`](./policies-and-traceability.md).

**Workflow id:** `setup-testchimp-gateway` (also **`/testchimp setup gateway`** and the alias **`/testchimp:setup-testchimp-gateway`**). Not a composite subflow of `run-qa` or `upkeep`.

Install and pair the **TestChimp Gateway** (enterprise, `TRACE_COVERAGE`), then wire trace ingress, optional RUM ingress, and egress to TestChimp. After the appliance is paired, hand back to [`setup-trace-coverage.md`](./setup-trace-coverage.md) for OpenAPI entrypoints, test tagging and the first bundles.

Docs: [Set up the TestChimp Gateway](https://testchimp.io/docs/gateway/setup-the-testchimp-gateway/).

## What it is

The gateway is a privacy-boundary appliance the customer runs inside their network: ClickHouse, a collector and a control plane. Services send OpenTelemetry traces to it. Browsers and phones can send RUM to it. It reduces what it stores and sends only the bundles the customer allows.

```
apps --OTLP 4317/4318--> collector --> ClickHouse --> summarizer --> spool / Queue --> TestChimp
browsers --RUM 4319--> rum receiver -------------------------------^
```

Unlike pathway setup, **this workflow may run install commands** when the agent has access to the gateway host or cluster the user named. Secrets stay user-entered.

## Hard rules

- **Never ask for, receive, store, write to a file or print** a gateway key, a TestChimp API key, the registry pull JSON, a ClickHouse password, an OTLP bearer token, RUM keys or any provider secret. The user creates and enters them. If the user pastes one into chat anyway, do not use or repeat it; tell them to rotate it.
- Files the agent writes use **placeholders or secret references only**, never a value.
- `get-pathway-coverage-setup-status` never returns keys. Do not look for them anywhere else.
- **Always run ClickHouse + collector + control together.** Do not `docker compose down -v`.
- Keep UI, OTLP and ClickHouse private. Expose only RUM port 4319 when RUM is in scope.
- After the gateway is paired, do not invent pathway tagging or OpenAPI work here: hand back to **`/testchimp setup pathway coverage`**.

## The steps

| # | Step | Who | How it is verified |
|---|------|-----|--------------------|
| 1 | **Check capability and status** | Agent | `TRACE_COVERAGE` in `get-org-capabilities`; `get-pathway-coverage-setup-status` |
| 2 | **Install or prepare** | Agent may install on the named host; user enters pull JSON and gateway key | Control plane `GET /healthz`; UI reachable |
| 3 | **Pair and set egress** | User pairs in the gateway UI; agent explains strategies | `gateways[]` has an entry that is not revoked |
| 4 | **Wire trace OTLP** | Agent edits exporter config in the repo; user copies the OTLP token from **Settings → Connect telemetry** | Telemetry sources on the gateway; later `anyProdData` |
| 5 | **Wire RUM (optional)** | User starts the receiver and enters RUM keys; agent points the SDK `testchimpEndpoint` | Receiver health on 4319 |
| 6 | **Hand back** | Agent | Status shows a non-revoked gateway; next command is pathway setup |

## Preamble

1. Run the **Preamble checks** from [`SKILL.md`](../SKILL.md) (CLI, MCP API 2.0.0).
2. Mint (or reuse) the `workflow_execution_id` ([`agent-quick-answers.md`](./agent-quick-answers.md#mint-workflow_execution_id-ulid)) and immediately call **`report-agent-action`** with `entityType: WORKFLOW`, `actionType: WORKFLOW_STARTED`, `entityIdentity: setup-testchimp-gateway`.
3. Call **`get-org-capabilities`**. If `TRACE_COVERAGE` is not in `capabilities[]`, stop: tell the user pathway coverage is an enterprise feature that is not enabled for their organization, change nothing, and close the workflow (`ACTION_COMPLETED`, plan note "TRACE_COVERAGE not enabled"). A free trial does not enable it. Enterprise upgrade does.
4. If **`get-pathway-coverage-setup-status`** is not a known tool, stop and tell the user to update `@testchimp/cli`.

## Phase 1: Analyze (read-only)

1. Call **`get-pathway-coverage-setup-status`**. If `capabilityEnabled` is `false`, stop as in Preamble step 3. Note `gateways[]`.
2. If a gateway is already enrolled and not revoked, say so. Offer to skip install and continue with pairing checks, traces, RUM and egress, or hand back to pathway setup.
3. Read the public docs, in order:
   - https://testchimp.io/docs/gateway/setup-the-testchimp-gateway/
   - https://testchimp.io/docs/coverage/pathway-coverage/deployment/
   - https://testchimp.io/docs/gateway/operating-the-testchimp-gateway/
   - https://testchimp.io/docs/gateway/expose-the-rum-endpoint/
   - https://testchimp.io/docs/coverage/pathway-coverage/setup/
4. Ask which host or cluster the gateway will run on, and whether the agent can reach it. If the agent cannot reach it, prepare files and commands for the user to run.
5. Note Compose vs Helm, whether RUM should go through the gateway, and the TestChimp URL (`https://ingress.testchimp.io` or the enterprise ingress).

## Phase 2: Plan (persisted plan file only)

Write `<MAPPED_PLANS_ROOT>/knowledge/workflow_plans/setup-testchimp-gateway/<workflow_execution_id>.plan.md` with frontmatter (`workflow_id`, `workflow_execution_id`, `LastRunOnCommit`, `PlanApproved: pending`, `ApprovedBy:`), then **`upsert-plans-support-file`** (blocking). Include:

1. Status at start (`capabilityEnabled`, `gateways[]`).
2. Install path (Compose `install.sh` or Helm) and whether the agent will run commands on the named host.
3. Pairing URL and data-area strategies (`TRACE_TREES` default `MANUAL_FLUSH`, `RUM_EVENTS` default `DISABLED`).
4. Trace exporter edits (exact files) and optional RUM SDK / receiver steps.
5. User-only secrets (gateway key, pull JSON, OTLP token, RUM keys), with no values.
6. Out of scope: Dynatrace, pathway tagging, OpenAPI uploads (those belong to pathway setup).

Show the plan, **get explicit user approval**, set `PlanApproved: yes`, **`upsert-plans-support-file` again** (blocking), then Execute.

## Phase 3: Execute

### Step 1: Install or prepare

When the agent can reach the named host:

- Prefer `install.sh` for a dedicated VM, or Helm for a cluster. Follow the public deployment page. Always bring ClickHouse, collector and control up together.
- Prompt the user to place pull JSON and enter the gateway key locally (`read -s`, Secret, or UI). Never put those values on a command line that will be logged.
- Confirm `GET /healthz`.

When the agent cannot reach the host, write the commands and file list for the user and wait.

### Step 2: Pair and egress

The user opens the gateway UI, pairs with the TestChimp URL, and leaves the key field empty when `TESTCHIMP_GATEWAY_API_KEY` is already set. Then they review **Data areas**: keep `TRACE_TREES` on `MANUAL_FLUSH` until a bundle is inspected; leave `RUM_EVENTS` `DISABLED` until RUM should leave. Air-gap uses `AIRGAP_EXPORT`.

**Verify:** re-run `get-pathway-coverage-setup-status`. `gateways[]` must show an entry that is not revoked. If not, check the pairing URL, outbound HTTPS, and whether the key belongs to this project. Never ask for the key.

### Step 3: Wire trace OTLP

Tell the user to copy the OTLP token from gateway **Settings → Connect telemetry** into their secret store. Edit repo exporter config with placeholders:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=https://gateway.internal:4318
OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer <token>"
```

Use TLS outside a fully isolated network. Keep 4317/4318 private.

### Step 4: Wire RUM (optional)

Ask whether browsers or phones should send RUM to the gateway. If yes:

- Compose `--profile rum` or Helm `rum.enabled=true`.
- User sets RUM keys (at least 32 characters, not the gateway API key) and accepted environments.
- Expose only 4319 per [Expose the RUM endpoint](https://testchimp.io/docs/gateway/expose-the-rum-endpoint/).
- Point SDK `testchimpEndpoint` at the public origin; add a dedicated host to CSP `connect-src`.
- Turn `RUM_EVENTS` on only when reduced RUM data should leave.

If RUM should keep going directly to TestChimp, skip this step and say so.

### Step 5: Verify

- Gateway **Home**: paired.
- **Traces → Telemetry sources** after traffic, or note that sources appear once senders export.
- Status `gateways[]` not revoked.
- `GET /healthz` 200.

## Hand back

1. Tell the user which steps are done and how each was verified.
2. Give the next command: **`/testchimp setup pathway coverage`** for OpenAPI entrypoints, test tagging and the first bundles.
3. Close the run: **[Report workflow execution](./policies-and-traceability.md#report-workflow-execution)** (`ACTION_COMPLETED`, `WORKFLOW`, `setup-testchimp-gateway`; `ACTION_FAILED` if aborted).
4. Then the onboarding hand-back in [`onboarding-next-step.md`](./onboarding-next-step.md).

## Checklist (before reporting done)

- [ ] `TRACE_COVERAGE` confirmed; stopped cleanly if off.
- [ ] Status read first; `gateways[]` checked after pairing.
- [ ] No gateway key, pull JSON, OTLP token, RUM key or API key asked for, written or printed.
- [ ] ClickHouse, collector and control ran together; volumes not wiped.
- [ ] Handed back to pathway setup when pairing succeeded.

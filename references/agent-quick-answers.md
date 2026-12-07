# Agent quick answers

Short answers for recurring workflow mechanics. When a step below applies, **use the answer directly** — run the command, follow the path, or apply the rule. Use normal planning for product scope, test strategy, and ambiguous user intent.

See also [`SKILL.md`](../SKILL.md) and workflow playbooks under `references/`.

**ChimpHands on CI:** For branch creation + end-of-turn commit (mandatory), load [`chimphands.md`](./chimphands.md) — do not rely on the short tables below alone.

---

## Mint `workflow_execution_id` (ULID)

| If | Then |
| --- | --- |
| Prompt already has `--workflow-execution-id <ulid>` or `workflow-execution-id: <ulid>` | **Reuse it** — never mint a second id for the same run. |
| Plan filename is `…/workflow_plans/<workflow-id>/<ulid>.plan.md` | **Reuse** that ULID from the path. |
| Otherwise | Run **`npx --yes ulid`** (Node is on GHA runners and typical dev machines). Use stdout (trimmed) as the id. |

Do **not** invent ids or write one-off ULID scripts. One ULID per workflow run; reuse on every `report-agent-action` and mutating MCP call in that run.

Full contract: [`policies-and-traceability.md`](./policies-and-traceability.md#ulid-before-execute).

---

## Workflow plan file path

| Field | Value |
| --- | --- |
| Relative path (for `upsert-plans-support-file`) | `knowledge/workflow_plans/<workflow-id>/<workflow_execution_id>.plan.md` |
| On disk | Under the **mapped plans root** (folder with `.testchimp-plans`), create parent dirs as needed |
| Order | **Write local file first**, then `upsert-plans-support-file` with the **same** content (blocking before Execute) |

Leading `plans/` in CLI paths is stripped automatically — pass path relative to mapped root.

---

## Read an existing named plan

1. **`get-plans-support-file`** (platform first).
2. When `found: true`, write `content` to the mapped local path.
3. Reuse ULID from filename/prompt; do not mint a new one.

---

## ChimpHands / cloud runner: interactive vs non-interactive

| Signal | Mode |
| --- | --- |
| Default (ChimpHands UI, GHA, `CLOUD_AGENT`) | **Interactive** — ask questions, show plan, **stop** for approval |
| Prompt contains `--mode=non-interactive` (or policy `allow-execute-without-approval`) | Auto-approve after plan upsert; then Execute |

`GITHUB_ACTIONS` / “running in CI” does **not** mean skip approval by itself.

### UI attached vs async (no live browser)

| Signal | Meaning |
| --- | --- |
| `CHIMPHANDS_UI_ATTACHED=true` (env) or bootstrap `ui_attached: true` | A browser tab has the ChimpHands session open — live streaming + worktree VCS diffs work |
| `CHIMPHANDS_UI_ATTACHED=false` | **Async** — runner is up but nobody is watching live. End-of-turn commit+push is critical for PR / **Files changed** |
| `GITHUB_ACTIONS` / `TESTCHIMP_EXECUTION_SOURCE=CLOUD_AGENT` | Where you execute — **not** the same as UI attached |

**Ask the user only in the live conversation when a UI is attached.** When you are on a cloud agent (`CHIMPHANDS_UI_ATTACHED=false`, `GITHUB_ACTIONS`, or `TESTCHIMP_EXECUTION_SOURCE=CLOUD_AGENT`) and you have a `--workflow-execution-id`, call **`ask-user-question-async`** (CLI ≥ **2.0.2**) with a question and structured choices (recommended choice first). Do **not** call it from a local IDE chat or when `CHIMPHANDS_UI_ATTACHED=true` / `TESTCHIMP_EXECUTION_SOURCE=LOCAL_AGENT` — ask in chat instead. The platform notifies the automation's humans, or shows the question in the open ChimpHands session when one is attached.

**Always** commit + push at end of any ChimpHands turn with a dirty worktree (UI attached or not). Full contract: [`chimphands.md`](./chimphands.md). Host fallback commit exists — do **not** rely on it.

---

## Agent branch and PR (ChimpHands)

**Canonical:** [`chimphands.md`](./chimphands.md) (blocking). Quick remap:

| If | Then |
| --- | --- |
| About to edit and on default or base branch | **Stop** — create/checkout a **`testchimp-*` agent branch** first |
| Prompt has `Base branch: <name>` (legacy `Working branch:`) | Parent branch only — shallow fetch if needed (`chimphands-ci-runner.md`); create **`testchimp-*`** from it; do **not** commit on the base branch |
| Bootstrap lists a **`testchimp-*`** agent branch | Checkout and stay on it |
| No agent branch yet | `git checkout -b testchimp-<scope>`, **`git push -u origin HEAD`**, then `report-branch` |
| End of turn with dirty worktree | **Commit + push** on the **`testchimp-*`** agent branch (plan files included) |
| After push / PR open | `testchimp chimphands report-branch --branch <testchimp-branch> [--pr-url <url>]` — PR targets the **base branch** |
| `git` / `gh` auth failure | **`testchimp chimphands refresh-git-auth`** then retry — never ask the user for a token ([`chimphands-faq.md`](./chimphands-faq.md)) |

Never commit to default or base branch. One **`testchimp-*`** agent branch + one PR per conversation unless the prior PR was merged/closed.

---

## ChimpHands playbook + FAQ (CI / cloud)

| Doc | Use |
| --- | --- |
| **[`chimphands.md`](./chimphands.md)** | Mandatory branch + end-of-turn commit/push |
| [`chimphands-ci-runner.md`](./chimphands-ci-runner.md) | Scoped git fetch, disk/Docker/build hygiene on GHA |
| [`chimphands-faq.md`](./chimphands-faq.md) | Auth expiry, disk full, workflow-file pushes, self-heal |

**Need a test env on ChimpHands** (author / run / fix tests): follow [`connect-to-test-env.md`](./connect-to-test-env.md) and the project’s **`## CI / Cloud`** policy section — bring the stack up **on this runner**. Do **not** loop on `gh workflow run` against merge-gate E2E workflows. Persist bring-up learnings back into that policy section.

---

## MCP vs CLI

| Order | Action |
| --- | --- |
| 1 | **MCP tools** (preferred) |
| 2 | **`testchimp` CLI** only if MCP fails — after exporting MCP `env` (`TESTCHIMP_API_KEY`, `TESTCHIMP_USER_ID`, `TESTCHIMP_BACKEND_URL`, `TESTCHIMP_INGRESS_URL`) into the shell, using the CLI resolved below |

Never narrate API results without tool output.

**A tool is missing from MCP** but the project's MCP config pins a CLI version that has it (e.g. after the user edited `.mcp.json`): the session has not reloaded the server. Tell the user once to restart the agent session; meanwhile use the resolved CLI.

### Resolving the CLI to run

Every CLI call (MCP fallback, `testchimp …` in playbooks, runners) uses the **same** CLI, picked in this order:

1. The **`@testchimp/cli@<version>`** spec in the `args` of the project's TestChimp MCP entry (see SKILL.md § Finding project MCP config) → `npx -y @testchimp/cli@<version> <subcommand>`.
2. Else the repo's installed CLI when `node_modules/.bin/testchimp` exists → `npx testchimp <subcommand>`.
3. Else `npx -y @testchimp/cli@latest <subcommand>`.

Never use a globally installed `testchimp` from `PATH` for project calls — it may be older than the project's pin. When a playbook writes `testchimp <subcommand>` or `npx @testchimp/cli@latest <subcommand>`, run it with the resolved CLI.

---

## Product Q&A (`ask-about-testchimp`) — last resort

Official TestChimp product / value-prop answers. **Last resort** — answer from this skill pack first.

| If | Then |
| --- | --- |
| [`SKILL.md`](../SKILL.md) / `references/` already answers | Use that answer. Do **not** call the tool. |
| Need official product / value-prop copy and the skill pack does not have it | Call **`ask-about-testchimp`** / **`ask-testchimp-question`** with `--question` ≤ **2,000** characters. Do not invent marketing copy. |
| Already used **20** questions this hour for this project | Stop. Reuse prior answers or the skill pack. Further calls return HTTP 429. |

Either name is the same family. Prefer the name your connected MCP lists. Flags and examples: [`cli.md`](./cli.md) § `ask-about-testchimp`.

---

## Mapped `plans/` and `tests/` roots

- Find **`.testchimp-plans`** / **`.testchimp-tests`** marker files (walk up from cwd).
- Platform paths always use logical prefix **`plans/…`** even when the repo folder has a different name (e.g. `ui/plans`).
- `upsert-plans-support-file --file-path` is relative to the mapped plans root.

---

## Playwright / Mobilewright runner env

Before spawning the test runner on ChimpHands / GHA:

```bash
export TESTCHIMP_EXECUTION_SOURCE=CLOUD_AGENT
# Plus TESTCHIMP_API_KEY, TESTCHIMP_BACKEND_URL, TESTCHIMP_INGRESS_URL from project MCP env
# execute-tests release scope: export TESTCHIMP_RELEASE=<label>
# execute-tests named test-run scope: export TESTCHIMP_TEST_RUN_ID=<id>
```

Forward release and test-run scope tags independently. A unique `TESTCHIMP_TEST_RUN_ID`
does not require a release lookup by the agent; the backend resolves and applies the
run's release to the automation batch. `TESTCHIMP_BATCH_INVOCATION_ID` is a different
identifier and must not be used as the named test-run ID.

After the suite, when `TESTCHIMP_TEST_RUN_ID` was set: verify the named test run has
results (`get-qa-posture` / manage-test-run). If still empty, **`manage-test-run`** with
the batch id(s) from reporter output. Release-stamped batches ≠ test-run linkage.

Never pass CLI `--reporter` (drops `@testchimp/playwright` reporter). See `SKILL.md` Preamble **#4** and **#8**.

---

## Git SHA for plan frontmatter (`LastRunOnCommit`, scope)

Use the real commit — **never fabricate** a SHA:

```bash
git rev-parse HEAD
```

Prefer **`git -C <dir> …`** over `cd <dir> && git …` (Claude Code warns when a command changes directory before a VCS command).

For branch scope vs default branch, use merge-base / `git log` as in [`policies-and-traceability.md`](./policies-and-traceability.md#scoping-overarching--all-workflows).

---

## `/testchimp` composer command → `workflow-id`

| User command (after `/testchimp` or `/testchimp:`) | `workflow-id` |
| --- | --- |
| `project-init` / `project init` | `project-init` |
| `author plan` | `author-plans` |
| `run qa` / `test` | `run-qa` |
| `upkeep` / `evolve` | `upkeep` |
| `create tests` | `create-tests` |
| `explore` | `run-explorechimp` |
| `setup code coverage` | `setup-code-coverage` |
| `setup feature flag coverage` | `setup-feature-flag-coverage` |
| `setup trace coverage` / `setup pathway coverage` | `setup-trace-coverage` |
| `setup mapped folder monitoring` | `setup-mapped-folder-monitoring` |
| `fix coverage gaps` | `upkeep` |
| `create perf tests` | `create-perf-tests` |
| `run perf tests` | `run-perf-tests` |
| `implement …` | `implement` |

Plan path pattern: `knowledge/workflow_plans/<workflow-id>/<ulid>.plan.md`.

---

## Empty SmartTests after CI when git was skipped

| If | Then |
| --- | --- |
| Git connect / tests-folder map was **skipped**, and CI / local Playwright still reported runs | Platform creates **stub** SmartTests from the reporter path + title. **Script content is empty** — that is expected, not a broken project. |
| User or you open a stub and see blank source | Do **not** invent file bodies to “fill” the stub. Remediation: run **`/testchimp setup mapped folder monitoring`** ([`mapped-folder-monitoring.md`](./mapped-folder-monitoring.md); CI sync, no GitHub App needed) or connect the repo in TestChimp (Project Settings → Integrations), with the tests folder mapped. Sync fills content and merges stubs into the real files. |
| Executions show under those stubs | Binding worked. Content and verification freshness still need git sync. |

---

## What belongs here vs elsewhere

| Normal planning | Quick answers below |
| --- | --- |
| Product design, test strategy, scope tradeoffs | ULID mint, plan path, branch checkout, MCP vs CLI, runner env, last-resort product Q&A |
| Ambiguous user intent | Preamble checks in [`SKILL.md`](../SKILL.md) |
| ChimpHands branch / end-of-turn commit | [`chimphands.md`](./chimphands.md) |
| ChimpHands GHA auth / CI self-heal | [`chimphands-faq.md`](./chimphands-faq.md) |
| Test env bring-up (local or ChimpHands) | [`connect-to-test-env.md`](./connect-to-test-env.md) + `plans/knowledge/policies/connect-to-test-env.policy.md` |
| Sign-up / OTP / MFA / magic link / password reset in tests | [`auth-flows.md`](./auth-flows.md) — detect provider; prefer test mode / guarded flag / seeded `storageState` / TOTP; record under policy **`## Auth flows`**; no hosted inboxes |
| Repo-specific env / bring-up blockers | Prefer the connect-to-test-env policy; legacy FAQ only if `ai-test-instructions.md` already exists ([`run-qa.md`](./run-qa.md#binding-test-env-contract-policy-and-legacy-faq)) |

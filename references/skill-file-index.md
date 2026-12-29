## References (this skill)

Everything routed above is linked in place. Other files in `references/` and `assets/`:

| Path | Purpose |
|------|---------|
| [`references/restricted-git-sync.md`](restricted-git-sync.md) | Background: CI integration key, sync behaviour, upgrade to full git connection |
| [`references/release-branch.md`](release-branch.md) | Set the branch releases are made from, once git sync is wired: infer from the repo or ask, then `update-release-branch` |
| [`assets/policies/run-qa.policy.md`](../assets/policies/run-qa.policy.md) | Default composite policy for **`run-qa`** |
| [`assets/policies/upkeep.policy.md`](../assets/policies/upkeep.policy.md) | Default composite policy for **`upkeep`** |
| [`assets/policies/create-release.policy.md`](../assets/policies/create-release.policy.md) | Seed skeleton for **`create-release`** / **`test-release`** (banner until user lock-in) |
| [`assets/policies/run-perf-tests.policy.md`](../assets/policies/run-perf-tests.policy.md) | Safety/limits skeleton for **`run-perf-tests`** |
| [`references/auth-flows.md`](auth-flows.md) | Sign-up / verify / magic link / OTP / MFA / password reset: detect provider, decision ladder (test mode → flag → seeded `storageState` → TOTP), record in connect-to-test-env policy |
| [`assets/bot/grok-template.json`](../assets/bot/grok-template.json) / [`assets/bot/CHANGELOG.md`](../assets/bot/CHANGELOG.md) | **Bonobi:** Grok Bot template manifest (remote MCP connector, CLI / skill versions, routines) and its changelog |
| [`assets/template_playwright.config.js`](../assets/template_playwright.config.js) | Web-only Playwright config |
| [`assets/template_mobile_mobilewright.config.ts`](../assets/template_mobile_mobilewright.config.ts) | Mobile: setup + api + ios + android |
| [`assets/template_multi_platform_playwright.config.js`](../assets/template_multi_platform_playwright.config.js) | Multi-platform web + api |
| [`assets/template_multi_platform_mobilewright.config.ts`](../assets/template_multi_platform_mobilewright.config.ts) | Multi-platform native matrix |

Also: [`references/preamble-details.md`](preamble-details.md) (credential resolution, MCP config discovery, RUM version check) and [`references/mcp-tool-catalog.md`](mcp-tool-catalog.md) (grouped tool catalog, coverage detail).

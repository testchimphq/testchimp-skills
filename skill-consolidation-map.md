# Skill consolidation map (3.1.0)

Human/PR reference. Not loaded by command routing. Maps behaviours removed or shortened in `SKILL.md` to where they live now.

| Behaviour | Was in `SKILL.md` | Now |
| --- | --- | --- |
| Full workflow plan contract (named-plan fetch, approval precedence, frontmatter, nested subflows, legacy paths) | Long "Workflow execution plans (canonical)" | Short hard sequence remains in `SKILL.md`; full contract in [`policies-and-traceability.md`](references/policies-and-traceability.md) |
| Coverage scope note (platform paths, branch aggregation, lifecycle / `rankedScenarios`) | "Coverage scope note" section | One-line pointer in `SKILL.md`; detail in [`mcp-tool-catalog.md`](references/mcp-tool-catalog.md)#coverage-scope-manual-automated-and-per-platform |
| Restated command routes (init, implement, upkeep, fix issue, TrueCoverage, performance) | "Loading references on demand" | Primary routes stay in Command routing; loading section keeps **extras only** |
| Full credential resolution / MCP discovery / RUM version procedure | Long Preamble #4 / Finding MCP / #7 | Compact rules stay in `SKILL.md`; full text in [`preamble-details.md`](references/preamble-details.md) |
| Guardrail calling `.testchimp/creds.json` canonical | Agent guardrail 3 | Aligned with project binding: `project.json` + `testchimp login` current; `creds.json` and MCP `env` remain legacy fallbacks |
| Minimum CLI floor drift (2.9.2 / 2.6.0 / 2.0.5 / "91 tools") | Frontmatter vs body vs `cli.md` / catalog | **2.11.0** everywhere current floors are stated; listed ~99 stdio / 98 hosted |
| TrueCoverage eight-tool teaching | Playbooks + catalog | Prefer `query-truecoverage` / `list-truecoverage-dimensions`; migration map in [`cli.md`](references/cli.md) § MCP 2.11.0 |
| Prefer `get-code-coverage` | Mixed with deprecated alias | Primary teaching uses `get-code-coverage`; alias remains callable |
| `references/run-smart-regression.md` stub | Stub file | Removed; synonym `/testchimp run smart regression` stays in Command routing → `run-smart-smoke.md` |
| `references/importing-existing-tests.md` stub | Stub + references table row | Removed; routing already points at `import-existing-tests.md` |
| `references/check-connectivity.md` stub | Retired command | **Kept** (Studio / older guides) |
| Contributor size budget / absorb-or-justify rule | (new) | [`AGENTS.md`](AGENTS.md) + `scripts/check-skill-size` (not loaded by end-user skill routing) |

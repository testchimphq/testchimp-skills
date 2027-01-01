# How TestChimp works

Moved from `SKILL.md`. Marker files, `project_type`, and split-repo / multi-root workspaces.

## How TestChimp works

1. Create a project in TestChimp and connect the Git repo. Map 2 folders in the repo to the project created in TestChimp platform **`tests`** (SmartTests) and **`plans`** (test plans). Those can be mapped after logging in to TestChimp -> Select Project -> Project Settings -> Integrations -> GitHub. **Recommended:** keep those folders in the **same repo as the product code**. Separation (plans/tests-only mapped repo + product elsewhere) is supported when you want it — see **[Split-repo / multi-root workspaces](how-testchimp-works.md#split-repo--multi-root-workspaces)** and [`references/split-repo-workspaces.md`](split-repo-workspaces.md).
2. Run SmartTests with **Playwright** (web) or **Mobilewright** (native mobile — **`project_type`** in **`.testchimp-tests`**); install **`@testchimp/playwright`** as documented in [`references/write-smarttests.md`](write-smarttests.md). On **web**, dependencies typically include **`ai-wright`** for intelligent steps; **mobile** does not use ai-wright yet ([`references/mobilewright-smarttests.md`](mobilewright-smarttests.md)).
3. Local CLI and runners use **`testchimp login`** with `project.json`; CI and cloud use **`TESTCHIMP_API_KEY`**. Runner rules: **Preamble checks #4**.

### Marker files

TestChimp adds **marker files** after mapping: **`.testchimp-tests`** at the **SmartTests root** (platform **tests**) and **`.testchimp-plans`** at the **plans root** (platform **plans**). On-disk folder names may differ (e.g. `ui_tests`, `plans`).

**`project_type`:** **`.testchimp-tests`** → **`web`**, **`mobile`**, or **`multi-platform`** (canonical layouts in [`references/project-types-and-scaffolds.md`](project-types-and-scaffolds.md)). **Empty or omitted** → **web**. Legacy **`ios`/`android`** → treat as **`mobile`**. **Run platform** for `@testchimp/playwright` comes from Mobilewright **`projects[].use.platform`** (`ios`/`android`); omit for web/API. Use **`installTestChimp(base, { uiFixture: 'screen' })`** in **`mobile/fixtures/index.js`**; **`api/fixtures`** and **`web/fixtures`** use default **`page`**.

**Finding them:** Markers are **dotfiles**; workspace Glob may omit them, so **an empty Glob search does not prove they are missing**. From the repo (or workspace) root, use the terminal—e.g. **`find . -name '.testchimp-*'`**, or **`ls -a`** in a candidate folder next to `package.json` or `plans/`.

**Using SmartTests root:** The directory that contains **`.testchimp-tests`** is the SmartTests root—use it for `project.json` lookup (**Preamble #4**), Playwright install resolution (**#6**), and every **`npx playwright …`** run (Agent guardrails).

**If markers are missing after mapping:** Confirm **sync PRs from the TestChimp platform were raised and merged for each mapped folder** and the **local workspace was updated** (e.g. `git pull`)—see [`references/init-testchimp.md`](init-testchimp.md) (Key Area 1 and Action item A).

### Split-repo / multi-root workspaces

**Recommended:** put `plans/` and `tests/` in the **same repo as the product**. The split layout below is only for teams that want separation.

Optional layout: a **TestChimp-mapped repo** that is mostly `plans/` + `tests/`, with product code in **other workspace roots**. Local agents should open a multi-root workspace (product folder(s) + mapped repo), read product roots for context, and write plans/tests only under the marked roots. Detect when the mapped git root looks plans/tests-only and sibling roots look like apps — **inform the user once** of the multi-root approach. Full rules: [`references/split-repo-workspaces.md`](split-repo-workspaces.md).


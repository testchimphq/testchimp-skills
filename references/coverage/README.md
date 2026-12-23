# Coverage lenses

TestChimp measures a project through six coverage lenses. Each has a short playbook here: what it shows, who can use it, how to tell whether it is set up, and where the setup steps live.

| Lens | It answers | Command (`/testchimp …`) | Playbook |
|---|---|---|---|
| Requirement coverage | Which scenarios have tests, and did they pass? | none: on by default | [`requirement.md`](./requirement.md) |
| API schema coverage | Which operations, fields and response codes in your OpenAPI spec do tests exercise? | `setup api schema coverage` | [`api-schema.md`](./api-schema.md) |
| Full-stack code coverage | Which functions changed in a release ran in a test? | `setup code coverage` | [`code.md`](./code.md) |
| Feature flag coverage | Which flag variants are untested? | `setup feature flag coverage` | [`feature-flag.md`](./feature-flag.md) |
| Real user behaviour coverage (TrueCoverage) | Which things real users do are untested? | `setup truecoverage` or `setup real user behaviour coverage` | [`real-user-behaviour.md`](./real-user-behaviour.md) |
| Trace pathway coverage (Enterprise) | Which production request pathways are untested? | `setup trace coverage` | [`trace-pathway.md`](./trace-pathway.md) |

## Rules

- Each playbook lists its environment flags and the steps only the user can do. Include both in the plan, and do not call a lens set up until they are done.
- Set up a lens only when the user asks for it or picks it. Read that lens's playbook first.
- One lens at a time. Show the plan and get approval before changing files.
- If a status check fails or the tool is missing, treat the lens as not set up and say you could not check.
- When work on a lens is done, send the user to its results page (next section).

## Send the user to the results

Whenever you finish work on a lens (set it up, or wrote tests or instrumentation for it), end your message with the link to that lens's page. The results are best explored there.

| Lens | Page |
|---|---|
| Requirement coverage | `<app>/insights/requirement-coverage?project_id=<projectId>` |
| API schema coverage | `<app>/operations?project_id=<projectId>` |
| Full-stack code coverage | `<app>/insights/code-coverage?project_id=<projectId>` |
| Feature flag coverage | `<app>/insights/feature-flag-coverage?project_id=<projectId>` |
| Real user behaviour coverage | `<app>/truecoverage?project_id=<projectId>` |
| Trace pathway coverage | `<app>/insights/pathway-coverage?project_id=<projectId>` |

- `<projectId>` comes from `.testchimp/project.json` (older repos: `.testchimp/creds.json`).
- `<app>` is `https://testchimp.io`. If `backendUrl` in that file is `https://featureservice-staging.testchimp.io`, use `https://staging.testchimp.io`. For any other `backendUrl`, do not guess: name the page under **Insights** instead.
- Give the full URL with the real project id, never the placeholders.
- Say truthfully what they will see. If results have arrived (you checked with the lens's read tool), give one real number or name from them. If not, give the link and say what still has to happen first, such as a deploy, a CI secret or a test run.

> Feature flag coverage is set up. Results appear after your next test run against the restarted test environment:
> https://testchimp.io/insights/feature-flag-coverage?project_id=<projectId>

One link per lens you worked on, once per task. A run that only checks status, or a lens you skipped, gets none.

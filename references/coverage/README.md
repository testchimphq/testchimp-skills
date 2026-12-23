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

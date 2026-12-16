---
workflow-id: create-release
version: 1.0.0
---

[SEED POLICY - REQUIRE USER DECISIONS TO LOCK-IN]

### Summary

# Fill after lock-in. Until then this file is a skeleton only — agents must not
# treat blank keys as decisions.

### Tag convention

# unset until locked — e.g. semver major.minor.patch ; optional prefix (release-)

### Scope default

# unset until locked
# MAJOR: full
# MINOR: changed
# HOTFIX: changed

### By release type

## MAJOR

# unset until locked:
# - upkeep:                 # yes | no
# - suite_execution:        # full | smart-smoke  (CI find/link is runtime preference, not a policy value)
# - explorechimp:           # yes | no
# - perf:                   # upkeep-and-run | run | never
# - security_static:        # yes | no
# - security_dast:          # ask | never
# - release_notes:          # yes | no  (default no until `/testchimp enable release notes`)

## MINOR

# unset until locked:
# - upkeep:
# - suite_execution:
# - explorechimp:
# - perf:
# - security_static:
# - security_dast:
# - release_notes:

## HOTFIX

# unset until locked:
# - upkeep:
# - suite_execution:
# - explorechimp:
# - perf:
# - security_static:
# - security_dast:
# - release_notes:

### Subflows

# Catalog ids agents may nest once policy enables them:
# upkeep, execute-tests, run-smart-smoke, run-explorechimp,
# upkeep-perf, run-perf-tests, run-release-check

### Code coverage unit batch

# unset until `/testchimp setup code coverage` wires it (or lock-in):
# - code_coverage_unit_batch:  # true | false
# - code_coverage_unit_command:  # e.g. testchimp coverage run-batch --layer unit --release <label> -- ./gradlew test --rerun-tasks
# Supported reports: JaCoCo exec, Istanbul JSON, lcov, Go coverprofile, coverage.py JSON, Cobertura.
# A coverage batch is not an execution / SmartTest batch. When true, create-release Phase D
# also runs the unit command after the E2E suite (org must still have CODE_COVERAGE).

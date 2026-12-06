---
workflow-id: release-notes
version: 1.0.0
---

[SEED POLICY - REQUIRE USER DECISIONS TO LOCK-IN]

### Summary

# Project-specific instructions for authoring catalog release notes.
# Agents must not treat blank keys as decisions until this file is locked
# (seed banner removed) via `/testchimp enable release notes for releases`.

### Audience

# Who reads these notes (engineering, customers, both). Default: engineering + product.

### Tone

# Concise, factual. Prefer customer-facing language over internal class/table names.

### Required sections

# Suggested outline (customize per project):
# - Highlights
# - Fixes
# - Breaking changes / migrations
# - Known issues

### Sources to consult

# - `get-release` with detail=GATE for the label
# - `get-qa-posture` for open blockers
# - git log / CHANGELOG since prior release commit
# - Plan Updates / focus areas on the release

### Do not include

# - Secrets, API keys, internal URLs that are not customer-facing
# - Unverified speculation about production impact
# - Full raw test dump (summarise posture instead)

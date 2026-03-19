# Regression Baseline & New-Feature Tests

## Overview

The pipeline separates stable regression coverage from new tests generated for each PR's specific code changes. These two concerns flow through different paths and are managed independently.

---

## Regression scenarios (AGT-01)

AGT-01 scans the full codebase and produces regression scenarios covering existing behaviour. These are **stable across PR runs** — they do not change unless the app gains entirely new modules.

AGT-01 is **skipped** if `pipeline-state/scenarios.json` already exists in the CI cache. The cached scenarios feed AGT-02 alongside the new-feature scenarios it generates.

To force a fresh regression scan:

```bash
# CLI
npm run pipeline -- --regen-scenarios

# Environment variable
REGEN_SCENARIOS=true npm run pipeline

# GitHub Actions — workflow_dispatch input
regen_scenarios: true
```

## Regression baseline — frozen by default

The regression baseline (`pipeline-state/regression-baseline.json`) is **frozen by default**. New regression modules detected by AGT-01 are silently skipped unless you explicitly opt in:

```bash
# Add new regression modules to the baseline (local)
npm run pipeline:add-regression

# GitHub Actions — workflow_dispatch input
add_regression: true
```

This prevents the pipeline from silently expanding regression scope on every PR.

---

## New-feature scenarios (AGT-02)

AGT-02 always runs. It reads the PR's changed files and JIRA story acceptance criteria to generate **new-feature scenarios** specific to this PR. These flow into AGT-03 and AGT-04, which append new tests to existing spec files without touching regression coverage.

---

## Preventing UUID drift (pending-promotion reuse)

On the **first push** of a branch:
1. AGT-02 generates new-feature scenarios
2. AGT-03 designs test cases with stable UUIDs and saves them to `pending-promotion.json`
3. AGT-04 generates spec files with `// TC-<uuid>` comments matching those UUIDs
4. CI commits `pending-promotion.json` back to the branch

On every **subsequent push**:
- AGT-03 detects `pending-promotion.json` exists and **reuses** the same cases — no LLM call
- Specs already contain the matching `// TC-<uuid>` comments
- AGT-05 sees 100% coverage for those cases → no remediation triggered
- Test count stays stable

Without this, LLM title drift would generate new UUIDs each run, causing AGT-05 to see 0% coverage → AGT-04 appends ~10 duplicate tests per push.

> **UUID format**: `// TC-<uuid>` comments must use the UUID-shaped format produced by `deterministicId()` (e.g. `4fdded8b-0d33-5f27-c59a-bffe9d992106`). If spec files contain short-hash IDs from an older pipeline version, delete `playwright-tests/specs/`, `pages/`, and `fixtures/` and let the next CI run regenerate them cleanly.

---

## Promoting new-feature tests to regression

New-feature test cases are staged in `pipeline-state/pending-promotion.json` and promoted to the regression baseline only when the PR is merged.

- **In CI**: The `promote-on-merge` job fires on `push` to `main`, reads `pending-promotion.json`, appends those cases (with `caseScope: "regression"`) to `regression-baseline.json`, and removes the staging file.
- **Locally**: Run `npm run promote` after a successful pipeline run, then commit the updated baseline before opening your PR.

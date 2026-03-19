# CI/CD

The workflow (`.github/workflows/qa-pipeline.yml`) defines three jobs.

---

## Job 1: `pr-pipeline` — Pull Request Gate

Triggered on every PR open/update targeting `main` or `develop`. Timeout: 60 minutes.

**State caching:** `pipeline-state/` is cached per branch using GitHub Actions cache.
- **First push on a branch**: no cache → AGT-01 runs, generates regression scenarios and test cases, saves cache
- **Subsequent pushes**: cache restored → AGT-01 skipped, AGT-02–07 run normally

**Blocking conditions:**

| Condition | Source | Detail |
|-----------|--------|--------|
| Alignment FAIL | AGT-02 | Code contradicts or is unrelated to the JIRA story |
| P0 UI coverage below threshold | AGT-05 | < 80% P0 coverage in UI specs after remediation |
| P0 API coverage below threshold | AGT-05 | < 80% P0 coverage in API specs after remediation |
| Pass rate below SLA | AGT-06 | `SLA_PASS_RATE=1` in CI — any failure blocks |
| AGT-07 did not complete | AGT-07 | Report Architect must finish for the check to pass |

**PR comment** posted immediately ("in progress"), updated with full report on completion:

```
| Test Type        | BOTH                       |
| Pass Rate        | 97.8%                      |
| Overall Coverage | 88.0%                      |
| P0 Coverage      | 84.0%                      |
| UI Coverage      | 90.0% (P0: 86.0%)          |
| API Coverage     | 85.0% (P0: 82.0%)          |
| Duration         | 127s                       |
```

After completing, the bot commits `regression-baseline.json`, `pending-promotion.json`, and generated specs back to the PR branch with `[skip ci]` to prevent a loop.

---

## Job 2: `full-pipeline` — Manual Dispatch

Triggered via `workflow_dispatch`. Supports all pipeline flags:

| Input | Default | Description |
|-------|---------|-------------|
| `from_agent` | `1` | Resume pipeline from this agent number (1–7) |
| `single_agent` | `0` | Run only this agent (0 = run all) |
| `test_type` | `both` | `ui` \| `api` \| `both` |
| `regen_scenarios` | `false` | Force AGT-01 to regenerate regression scenarios |
| `add_regression` | `false` | Allow new regression modules to be added to the baseline |
| `force_inspect` | `false` | Force fresh browser inspection — bypass app-observations.json cache |

---

## Job 3: `promote-on-merge` — Regression Promotion

Triggered on `push` to `main` (i.e. when a PR is merged). Reads `pipeline-state/pending-promotion.json`, promotes those new-feature test cases to `regression-baseline.json` (changing `caseScope` to `"regression"`), removes `pending-promotion.json`, and commits to main with `[skip ci]`.

---

## Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `ANTHROPIC_API_KEY` | Claude API key |
| `JIRA_EMAIL` | Atlassian account email (Basic auth with `JIRA_TOKEN`) |
| `JIRA_TOKEN` | JIRA API token — `Basic base64(email:token)` |
| `MONGO_ROOT_PASSWORD` | MongoDB root password |
| `ELASTICSEARCH_URL` | Full ES URL — `http://elastic:<pass>@<host>:9200` |
| `SMTP_HOST` | SMTP server for SLA alert emails |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password |

## Required GitHub Variables

| Variable | Example |
|----------|---------|
| `JIRA_HOST` | `https://yourcompany.atlassian.net` |
| `JIRA_PROJECT_KEY` | `TGDEMO` |
| `STAGING_URL` | `http://localhost:3000` |
| `STAKEHOLDER_EMAILS` | `qa@company.com,eng-lead@company.com` |
| `AZ_ELASTIC_HOST` | `cbts-elastic-vm.eastus.cloudapp.azure.com` |

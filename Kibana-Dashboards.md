# Kibana Dashboards

## Access

| Environment | URL | Credentials |
|-------------|-----|-------------|
| Local | http://localhost:5601 | `elastic` / (see `.env`) |
| Azure VM (CI) | http://cbts-elastic-vm.eastus.cloudapp.azure.com:5601 | `elastic` |

## One-time setup

Run the setup script once after provisioning to create all ES indices, Kibana data views, visualizations, and the dashboard:

```bash
# Local docker-compose stack
npm run kibana:setup

# Azure VM
npm run kibana:setup:azure
```

The script is idempotent — re-running it overwrites existing objects with stable IDs. It does **not** run on every pipeline execution; AGT-07 only indexes data.

## Elasticsearch indices

| Index | Time field | Contents |
|-------|-----------|---------|
| `qa-test-runs` | `@timestamp` | One doc per pipeline run: pass rate, coverage %, UI/API breakdown, heal metadata, SLA status |
| `qa-failed-tests` | `@timestamp` | One doc per failed test: name, file, error (≤500 chars), `failureType`, `retried` flag |
| `qa-test-results` | `@timestamp` | One doc per test result (pass + fail + skip): `testName`, `suite`, `testType`, `status`, `durationMs`, `retried` |

## Dashboard panels

| Panel | Type | Source index |
|-------|------|-------------|
| Overall / P0 / UI / API Coverage | Metric tiles | `qa-test-runs` |
| Pass Rate Trend | Line chart | `qa-test-runs` |
| Passed vs Failed per Run | Stacked bar | `qa-test-runs` |
| Run Duration Trend | Line chart | `qa-test-runs` |
| UI vs API Tests | Donut chart | `qa-test-results` |
| Test Status Breakdown | Donut chart | `qa-test-results` |
| Pass / Fail / Skip Over Time | Stacked bar (date histogram) | `qa-test-results` |
| Slowest Tests | Table (avg durationMs) | `qa-test-results` |
| Failures by Spec File | Horizontal bar | `qa-failed-tests` |
| Flaky Tests Leaderboard | Table (`retried=true`) | `qa-failed-tests` |
| SLA Breach History | Table (`slaBreached=true`) | `qa-test-runs` |

## Infrastructure

Elasticsearch and Kibana run on a **persistent Azure VM** provisioned via `infra/azure/vm-setup.sh`. The pipeline indexes results directly to this VM — no observability containers are started in CI. Only the app services run in CI:

```bash
docker compose up -d --build mongodb backend frontend
```

# Environment Variables

Copy `.env.example` → `.env` to get started.

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Claude API key |
| `JIRA_EMAIL` | Yes | Atlassian account email — used with `JIRA_TOKEN` for Basic auth |
| `JIRA_TOKEN` | Yes | Atlassian API token — paired with `JIRA_EMAIL` |
| `JIRA_HOST` | Yes | e.g. `https://yourco.atlassian.net` |
| `JIRA_PROJECT_KEY` | Yes | e.g. `TGDEMO` |
| `BASE_URL` | Yes | Staging app URL — also used by AGT-04 for live app inspection |
| `ALLOWED_TEST_URLS` | Yes | Comma-separated allowed test targets (security guardrail) |
| `ELASTICSEARCH_URL` | Yes (CI) | Azure VM URL with credentials; defaults to `http://localhost:9200` locally |
| `REPO_PATH` | No | Path to scan (default `./employee-app`) |
| `TEST_TYPE` | No | `ui` \| `api` \| `both` (default `both`) |
| `REGEN_SCENARIOS` | No | `true` to force AGT-01 to regenerate regression scenarios |
| `ADD_REGRESSION` | No | `true` to allow new regression modules into the baseline |
| `AUTO_HEAL_ENABLED` | No | `false` to disable AGT-06 auto-heal (default: enabled) |
| `MAX_TEST_CASES` | No | Total case cap (default 500) |
| `MAX_CASES_PER_SCENARIO` | No | Per-scenario cap (default 3) |
| `MAX_CASES_PER_SPEC` | No | Per-module spec cap for AGT-04 (default 20) |
| `MAX_REGRESSION_SCENARIOS_PER_CHUNK` | No | AGT-01 chunk size (default 20) |
| `MAX_REGRESSION_CASES` | No | Cap on regression test cases per run (default 50) |
| `MAX_NEW_FEATURE_CASES` | No | Cap on new-feature test cases per run (default 10) |
| `MAX_JIRA_SCENARIOS` | No | Cap on JIRA-derived scenarios (default 10) |
| `MAX_FILES_SCAN` | No | Codebase scan file limit for AGT-01 (default 1000) |
| `MIN_P0_COVERAGE` | No | P0 block threshold % (default 80) |
| `MIN_P1_COVERAGE` | No | P1 block threshold % (default 80) |
| `SLA_PASS_RATE` | No | Block threshold 0–1 (default `1` in CI; use `0.95` locally) |
| `STAKEHOLDER_EMAILS` | No | Comma-separated SLA alert recipients |
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` | No | Email transport for SLA alerts |
| `MONGODB_URI` | No | Backend MongoDB connection string |
| `MONGO_ROOT_PASSWORD` | No | MongoDB root password (docker-compose) |
| `CORS_ORIGIN` | No | Frontend CORS origin |

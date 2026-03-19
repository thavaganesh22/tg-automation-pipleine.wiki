# Guardrails

The pipeline enforces three categories of guardrails: security (what URLs tests may target), quality (coverage and pass-rate thresholds), and operational (LLM output caps).

---

## Security

### URL allowlist

`ALLOWED_TEST_URLS` is a comma-separated list of permitted test targets. Any spec that attempts to navigate outside this list will be rejected at generation time.

```
ALLOWED_TEST_URLS=http://localhost:3000,http://localhost:4000
```

### JIRA alignment gate (AGT-02)

AGT-02 produces one of three verdicts after comparing the PR's changed files against the JIRA story's acceptance criteria:

| Verdict | Effect |
|---------|--------|
| `PASS` | Pipeline continues normally |
| `WARN` | Pipeline continues; warning surfaced in PR comment |
| `FAIL` | Pipeline halts immediately; PR check blocked |

A `FAIL` means the code changes contradict the story, are unrelated to it, or no JIRA story could be determined. If JIRA is unreachable, AGT-02 falls back to `WARN` so the pipeline is not blocked by infrastructure issues.

---

## Quality thresholds

### Coverage (AGT-05)

AGT-05 audits UI and API specs separately. If either falls below threshold, AGT-04 runs a remediation pass to fill gaps. If coverage is still below after remediation, the pipeline halts.

| Variable | Default | Effect |
|----------|---------|--------|
| `MIN_P0_COVERAGE` | `80` | Block if P0 coverage < 80% |
| `MIN_P1_COVERAGE` | `80` | Block if P1 coverage < 80% |

### Pass rate (AGT-06)

| Variable | Default | Recommended for local |
|----------|---------|----------------------|
| `SLA_PASS_RATE` | `1` (100%) in CI | `0.95` (95%) |

Setting `SLA_PASS_RATE=0.95` locally means a single flaky test won't block your work. CI enforces 100% — any failure blocks the PR.

---

## Operational caps

These prevent runaway LLM token usage and oversized spec files.

| Variable | Default | Controls |
|----------|---------|---------|
| `MAX_TEST_CASES` | `500` | Total test cases across all modules |
| `MAX_CASES_PER_SCENARIO` | `3` | Max test cases AGT-03 generates per scenario |
| `MAX_CASES_PER_SPEC` | `20` | Max test cases per spec file (AGT-04) |
| `MAX_REGRESSION_CASES` | `50` | Max regression cases included per run |
| `MAX_NEW_FEATURE_CASES` | `10` | Max new-feature cases per run |
| `MAX_JIRA_SCENARIOS` | `10` | Max scenarios derived from a single JIRA story |
| `MAX_REGRESSION_SCENARIOS_PER_CHUNK` | `20` | AGT-01 chunk size for LLM calls |
| `MAX_FILES_SCAN` | `1000` | File limit for AGT-01 codebase scan |

---

## Auto-heal limits (AGT-06)

Auto-heal only fixes **script errors** — syntax issues, wrong selectors, missing awaits. It never fixes `toBeVisible` failures (treated as real app failures, not script errors) and never adds new `test()` blocks. The output file must contain exactly the same number of tests as the input.

Disable auto-heal entirely:

```
AUTO_HEAL_ENABLED=false
```

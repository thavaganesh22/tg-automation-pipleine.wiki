# Coverage Audit (AGT-05)

Coverage is audited **separately** for UI and API test types.

## How it works

AGT-05 reads `// TC-<uuid>` comments from every spec file and matches them against the test cases in `test-cases.json`. UI cases are matched against `*.spec.ts` files; API cases against `*.api.spec.ts` files.

```
[AGT-05] UI  — 18/20 covered (90.0%) | P0: 85.0% | P1: 88.0%
[AGT-05] API — 12/15 covered (80.0%) | P0: 75.0% | P1: 83.3%
```

## Thresholds

The pipeline blocks if **either** type's P0 or P1 coverage falls below the configured threshold:

| Variable | Default | Description |
|----------|---------|-------------|
| `MIN_P0_COVERAGE` | `80` | Minimum P0 coverage % |
| `MIN_P1_COVERAGE` | `80` | Minimum P1 coverage % |

## Remediation flow

When coverage is below threshold:
1. AGT-05 identifies which test case UUIDs are not covered by any `// TC-` comment
2. AGT-04 is re-invoked in **remediation mode** — it appends gap tests to existing specs without overwriting anything
3. AGT-05 re-audits; if still below threshold, the pipeline halts

## CoverageReport shape

```typescript
coverageReport.ui.coveragePercent      // UI-only coverage %
coverageReport.api.p0CoveragePercent   // API P0 coverage %
coverageReport.blocked                 // true if EITHER type fails threshold
```

The full report is saved to `pipeline-state/coverage-report.json` and a traceability matrix to `pipeline-state/traceability-matrix.json` (uploaded as a CI artifact with 30-day retention).

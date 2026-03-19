# Inter-Agent Data Flow

All agents communicate via JSON files written to `pipeline-state/`. No agent calls another directly — each reads from the previous agent's output file and writes its own.

## State file map

| File | Written by | Read by | Purpose |
|------|-----------|---------|---------|
| `app-observations.json` | `shared/browser-inspector.ts` | AGT-01, AGT-04, AGT-06 | `EnhancedAppStructure`: live selectors, form defaults, API schemas, dropdown options. Cached 30 min; bypass with `--force-inspect`. |
| `scenarios.json` | AGT-01 | AGT-02 | `Scenario[]` tagged `regression`, scoped by `testType`. Cached per-branch; regenerate with `--regen-scenarios`. |
| `validated-scenarios.json` | AGT-02 | AGT-03 | `ValidatedScenario[]` combining regression + new-feature scenarios, enriched with JIRA acceptance criteria. |
| `test-cases.json` | AGT-03 | AGT-04, AGT-05 | `TestCase[]` with deterministic UUIDs (`deterministicId()`). Includes both `regression` and `new-feature` cases. |
| `regression-baseline.json` | AGT-03 (promote script) | AGT-03 | Committed to repo. Stable regression test cases across all runs. Never modified during normal pipeline — only on promotion. |
| `pending-promotion.json` | AGT-03 | AGT-03 (reuse), promote script | New-feature cases staged for promotion. Committed back to the PR branch by CI (`git add -f`). Consumed by `promote-on-merge` job or `npm run promote` after merge. |
| `traceability-matrix.json` | AGT-05 | AGT-07 | Maps each `TestCase.id` to the spec file(s) that cover it. Used in the HTML report. |
| `coverage-report.json` | AGT-05 | AGT-06, AGT-07 | UI and API coverage percentages, gap lists, remediation flags. |
| `execution-result.json` | AGT-06 | AGT-07 | `ExecutionResult`: pass/fail/skip counts, `AllTestResult[]` per test, heal metadata, SLA status. |

## Restartability

The pipeline can be resumed from any agent using `--from=N` or `--agent=N`:

```bash
# Resume from AGT-04 (skip codebase scan, JIRA, and test case design)
npm run pipeline -- --from=4

# Run only AGT-06 (test execution) with existing spec files
npm run pipeline -- --agent=6
```

The orchestrator loads the appropriate state files for the requested starting agent. If a required input file is missing, the agent exits with an error indicating which upstream agent must run first.

## Cache behaviour

| Cache | Location | TTL / invalidation |
|-------|----------|--------------------|
| App observations | `pipeline-state/app-observations.json` | 30 min wall-clock; `--force-inspect` bypasses |
| Regression scenarios | `pipeline-state/scenarios.json` | Indefinite; `--regen-scenarios` regenerates |
| Pipeline state (CI) | GitHub Actions cache (`pipeline-state/`) | Per-branch; first push on a new branch starts cold |

## Type definitions

All cross-agent types are re-exported from `shared/types.ts`. Import from there — do not import from individual agent directories.

```typescript
import type {
  Scenario,
  ValidatedScenario,
  TestCase,
  CoverageReport,
  ExecutionResult,
  EnhancedAppStructure,
} from "../shared/types";
```

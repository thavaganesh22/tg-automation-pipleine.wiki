# Auto-Heal (AGT-06)

When Playwright tests fail, AGT-06 classifies each failure before deciding whether to escalate.

## Failure classification

| Type | Examples | Action |
|------|----------|--------|
| `script` | `TimeoutError`, wrong selector, missing POM method, bad route pattern | LLM repairs the spec and re-runs it |
| `app` | `ECONNREFUSED`, `net::ERR_*`, 5xx response, `expect.*toBeVisible.*failed`, element not found | Surfaced as a real failure — not healed |

> **`toBeVisible` failures are app errors.** If an element is absent it means the feature is not implemented — the healer cannot fix this. These are surfaced directly as test failures.

## Heal cycle

1. Failures are classified as `script` or `app`
2. Script failures are grouped by spec file
3. Each failing spec is rewritten by Claude with one constraint: *fix infrastructure problems (selectors, route patterns, navigation paths) — never weaken assertions, never add new `test()` blocks*
4. Only the healed spec files are re-run
5. Results are merged: run-1 results for non-healed files + run-2 results for healed files

## Guardrails

- Disabled with `AUTO_HEAL_ENABLED=false`
- Skipped if more than 50% of tests fail (app likely down, not a script issue)
- Only spec files are rewritten — POMs and fixtures are never touched
- At most one repair attempt per pipeline run

## Log output

```
[AGT-06] Auto-heal: 3 script errors (2 spec files) | 1 app error (skipped)
[AGT-06] Healing playwright-tests/specs/employee-drawer.spec.ts ...
[AGT-06] Re-running 2 healed spec file(s)...
[AGT-06] Post-heal: 9/10 passed (90.0%) — was 7/10 (70.0%)
```

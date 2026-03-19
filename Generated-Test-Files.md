# Generated Test Files

## File layout

AGT-04 writes to `playwright-tests/`. Naming convention determines which pipeline each file belongs to:

```
playwright-tests/
  pages/      {module}.page.ts        — Page Object Models (UI pipeline only)
  fixtures/   {module}.fixture.ts     — Route mocks (shared between UI + API)
  specs/      {module}.spec.ts        — UI specs (call POM methods only)
              {module}.api.spec.ts    — API specs (page.evaluate fetch, no POM)
```

## Browser strategy

| Environment | UI specs | API specs |
|-------------|----------|-----------|
| Local (`playwright.config.ts`) | Chromium + Firefox + WebKit | Chromium only |
| CI (AGT-06 generated config) | Chromium only | Chromium only |

## Live app inspection

Before any code generation, `shared/browser-inspector.ts` browses `BASE_URL` with headless Chromium and produces an `EnhancedAppStructure` containing:

- All `[data-testid]` selectors
- Form defaults and validation error behaviour
- Dropdown options (exact values)
- Full API response shapes
- Filter, search, and route behaviour
- UI timings

Results are cached to `pipeline-state/app-observations.json` (30-min TTL). Bypass the cache with `--force-inspect`. AGT-04's `generateBehaviorContext()` converts these observations into compact verified-fact prompts. If the app is unreachable, AGT-04 falls back to a static selector reference.

## UI spec rules

Enforced by the AGT-04 prompt:

- Import and instantiate the POM; call its methods only — never `page.click/fill/goto` directly in a test
- Every test starts with `await setup{Module}Mocks(page)` then navigates via POM
- Only navigate to `/` (the app's single frontend route)
- Selectors use `data-testid` attributes

## API spec rules

Enforced by the AGT-04 prompt:

- No POM import — no browser interaction
- HTTP calls via `page.evaluate(async () => fetch(...))` — never `page.request.*` (which bypasses `page.route()` mocks)
- Assert `response.status` and specific `response.body` fields
- URL patterns use trailing `**` (e.g. `**/api/employees**`) to match paginated/filtered variants

## TypeScript validation (spec truncation guard)

AGT-04 validates generated TypeScript in three passes:
1. `syntaxDepth()` checks brace and paren balance — valid cut points are after `});` not just `}`
2. `checkTypeScriptSyntax()` uses `ts.transpileModule()` for full syntax validation
3. If errors remain, a second `truncateToBalanced()` pass is applied

# MCP Server

The pipeline exposes five agents as MCP tools so Claude Code (or any MCP-compatible client) can call them directly without running the full pipeline.

AGT-02 (JIRA Validator) and AGT-07 (Report Architect) are **not** exposed — they require JIRA credentials and Elasticsearch access respectively.

## Registration

Add to `~/.claude/settings.json` (global) or `.claude/settings.json` (project-level):

```json
{
  "mcpServers": {
    "qa-pipeline": {
      "command": "npx",
      "args": ["ts-node", "mcp/server.ts"],
      "cwd": "/absolute/path/to/tg-automation-pipleine"
    }
  }
}
```

Start manually with `npm run mcp:server` (uses stdio transport).

## Available tools

| Tool | Agent | Returns |
|------|-------|---------|
| `analyse_codebase` | AGT-01 | `{ count, scenarios: Scenario[] }` |
| `design_test_cases` | AGT-03 | `{ count, cases: TestCase[] }` |
| `generate_playwright_tests` | AGT-04 | `{ outputDir, filesWritten, files[], warnings[] }` |
| `audit_coverage` | AGT-05 | `{ report: CoverageReport }` |
| `execute_tests` | AGT-06 | `{ result: ExecutionResult }` (auto-heal disabled) |

## Tool input parameters

**`analyse_codebase`**
```
repoPath   string   required  — absolute path to repo
testType   enum     optional  — "ui" | "api" | "both" (default "both")
```

**`design_test_cases`**
```
scenarios  array    required  — ValidatedScenario[] from AGT-01/AGT-02
```

**`generate_playwright_tests`**
```
cases            array    required  — TestCase[] (id, title, module, testType, caseScope, priority, steps[], expectedResult)
baseUrl          string   optional  — live app URL for selector inspection (default: $BASE_URL or http://localhost:3000)
outputDir        string   optional  — output directory (default: "playwright-tests")
remediationMode  boolean  optional  — append gap tests only; never overwrite existing specs (default: false)
```

**`audit_coverage`**
```
cases           array   required  — TestCase[] to check coverage for
specDir         string  optional  — spec file directory (default: "playwright-tests/specs")
minP0Coverage   number  optional  — minimum P0 coverage 0–100 (default: 80)
minP1Coverage   number  optional  — minimum P1 coverage 0–100 (default: 80)
```

**`execute_tests`**
```
specDir   string   optional  — spec file directory (default: "playwright-tests/specs")
baseUrl   string   optional  — test target URL (default: $BASE_URL or http://localhost:3000)
testType  enum     optional  — "ui" | "api" | "both" (default: "both")
headless  boolean  optional  — run browsers headless (default: true)
```

---

## Usage examples

These are natural-language prompts you can type in Claude Code once the MCP server is registered. Claude will invoke the corresponding tool automatically.

### AGT-01 — Scan codebase for regression scenarios

```
Use analyse_codebase to scan /Users/me/projects/employee-app and generate both UI and API regression scenarios.
```

```
Use analyse_codebase on /Users/me/projects/employee-app with testType "ui" only.
```

Returns a `Scenario[]` array you can pipe directly into `design_test_cases`.

---

### AGT-03 — Design test cases from scenarios

```
Use design_test_cases with these scenarios: [<paste Scenario[] JSON from analyse_codebase output>]
```

Typical chained usage — run `analyse_codebase` first, then pass its `scenarios` output:

```
First use analyse_codebase on /Users/me/projects/employee-app, then pass the resulting scenarios to design_test_cases.
```

Returns `TestCase[]` with stable UUIDs, priority, steps, and expected results.

---

### AGT-04 — Generate Playwright tests from test cases

```
Use generate_playwright_tests with these cases: [<paste TestCase[] JSON>] and baseUrl "http://localhost:3000"
```

To add tests for gaps only without overwriting existing specs:

```
Use generate_playwright_tests with cases [<TestCase[] JSON>], baseUrl "http://localhost:3000", and remediationMode true.
```

To write output to a custom directory:

```
Use generate_playwright_tests with cases [<TestCase[] JSON>], baseUrl "http://localhost:3000", and outputDir "/tmp/generated-tests".
```

Returns `{ filesWritten, files[], warnings[] }`.

---

### AGT-05 — Audit spec coverage

```
Use audit_coverage with cases [<TestCase[] JSON>] to check how well playwright-tests/specs covers them.
```

With custom thresholds:

```
Use audit_coverage with cases [<TestCase[] JSON>], minP0Coverage 90, and minP1Coverage 70.
```

Returns a `CoverageReport` with overall %, P0 %, UI %, API %, and a list of uncovered test case IDs.

---

### AGT-06 — Execute tests

```
Use execute_tests against http://localhost:3000 to run all UI and API specs headlessly.
```

Run only API specs:

```
Use execute_tests with testType "api" and baseUrl "http://localhost:3000".
```

Run headed (visible browser) for debugging:

```
Use execute_tests with headless false and baseUrl "http://localhost:3000".
```

Returns `ExecutionResult` with pass/fail/skip counts, per-test details, and pass rate.

---

### End-to-end chained example

Ask Claude to run the full non-JIRA pipeline in a single prompt:

```
Use analyse_codebase on /Users/me/projects/employee-app, then pass the scenarios to design_test_cases,
then generate_playwright_tests with baseUrl http://localhost:3000, then audit_coverage,
then execute_tests. Report the final pass rate and any coverage gaps.
```

Claude will call each tool in sequence, passing outputs between them.

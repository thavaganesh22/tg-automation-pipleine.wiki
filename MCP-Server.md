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

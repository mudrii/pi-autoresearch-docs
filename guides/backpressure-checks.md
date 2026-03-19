# Backpressure Checks

## Overview
Create `autoresearch.checks.sh` to run correctness checks (tests, types, lint) after every passing benchmark. This ensures optimizations don't break things.

## How It Works
1. If `autoresearch.checks.sh` doesn't exist -> everything works as before (no changes)
2. If it exists -> runs automatically after every benchmark that exits 0
3. Checks execution time does NOT affect the primary metric
4. If checks fail -> experiment logged as `checks_failed` (like crash: no commit, auto-revert)
5. Cannot use status `keep` when checks have failed
6. Separate timeout: default 300s, configurable via `checks_timeout_seconds` in run_experiment

## Example Script
```bash
#!/bin/bash
set -euo pipefail
# Run tests and typecheck -- suppress success output, only show errors
pnpm test --run --reporter=dot 2>&1 | tail -50
pnpm typecheck 2>&1 | grep -i error || true
```

## Output Handling
- Only the last 80 lines of checks output are fed back to the agent on failure
- Keep output minimal: suppress verbose progress/success, let only errors through
- This keeps context lean and helps the agent pinpoint what broke

## Dashboard Display
- `checks_failed` status shown separately in dashboard (red)
- Distinguished from benchmark crashes
- Helps track when optimizations break correctness vs when benchmarks fail

## When to Use
Create checks.sh when the user's constraints require correctness validation:
- "tests must pass"
- "types must check"
- "lint must pass"
- "no regressions in other tests"

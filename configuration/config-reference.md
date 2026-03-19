# Configuration Reference

## autoresearch.config.json

Optional configuration file. Lives in the pi session's working directory (ctx.cwd).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| workingDir | string | (session cwd) | Override directory for all autoresearch operations: file I/O (JSONL, md, sh), command execution, git operations. Absolute or relative paths (resolved against session cwd). Config file stays in session cwd. Fails if directory doesn't exist. |
| maxIterations | number | unlimited | Maximum experiments before auto-stopping. When reached, agent is told to stop and can't run more until a new segment is initialized. |

## Extension Constants

| Constant | Value | Description |
|----------|-------|-------------|
| EXPERIMENT_MAX_LINES | 10 | Max lines sent to LLM from experiment output |
| EXPERIMENT_MAX_BYTES | 4096 | Max bytes sent to LLM from experiment output |
| MAX_AUTORESUME_TURNS | 20 | Max auto-resume turns before stopping |
| Auto-resume cooldown | 5 minutes | Minimum time between auto-resumes |
| Default timeout | 600s | Default experiment timeout |
| Default checks timeout | 300s | Default checks script timeout |
| Spinner frames | braille dot animation | Animated spinner for running experiments |

## Secondary Metric Unit Detection

Units are auto-detected from metric name suffixes:

| Suffix | Unit |
|--------|------|
| us (endsWith) | us |
| _ms | ms |
| _s or _sec | s |
| _kb | kb |
| _mb | mb |
| (other) | (empty) |

## Protected Files (preserved during auto-revert)

- autoresearch.jsonl
- autoresearch.md
- autoresearch.ideas.md
- autoresearch.sh
- autoresearch.checks.sh

## Git Operations

- **keep**: `git add -A && git diff --cached --quiet` (check for changes) then `git commit -m "{description}\n\nResult: {json}"` (timeout: 10s)
- **discard/crash/checks_failed**: Stage protected files then `git checkout -- . && git clean -fd` (timeout: 10s)
- Commit message includes: description + `Result: {"status":"keep","metric_name":value,...}` trailer

## System Prompt Injection

When autoresearchMode is active, before_agent_start appends to the system prompt:

- "You are in autoresearch mode" instructions
- Path to autoresearch.md
- Benchmark guardrail: "Be careful not to overfit to the benchmarks and do not cheat on the benchmarks."
- If checks.sh exists: backpressure checks instructions
- If ideas.md exists: pointer to ideas backlog

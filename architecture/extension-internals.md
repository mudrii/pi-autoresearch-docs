# Extension Internals

Internal architecture of `extensions/pi-autoresearch/index.ts`.

## Type System

### ExperimentResult

| Field | Type | Description |
|-------|------|-------------|
| `commit` | string | Git commit hash |
| `metric` | number | Primary metric value |
| `metrics` | `Record<string, number>` | All parsed metrics |
| `status` | `"keep" \| "discard" \| "crash" \| "checks_failed"` | Outcome |
| `description` | string | What was tried |
| `timestamp` | number | Unix timestamp |
| `segment` | string | Experiment segment |
| `confidence` | number | Confidence score |

### MetricDef

| Field | Type |
|-------|------|
| `name` | string |
| `unit` | string |

### ExperimentState

| Field | Type |
|-------|------|
| `results` | `ExperimentResult[]` |
| `bestMetric` | number |
| `bestDirection` | string |
| `metricName` | string |
| `metricUnit` | string |
| `secondaryMetrics` | `MetricDef[]` |
| `name` | string |
| `currentSegment` | string |
| `maxExperiments` | number |
| `confidence` | number |

### RunDetails

| Field | Type | Description |
|-------|------|-------------|
| `command` | string | Command that was executed |
| `exitCode` | number | Process exit code |
| `durationSeconds` | number | Wall-clock duration |
| `passed` | boolean | Whether the run passed |
| `crashed` | boolean | Whether the process crashed |
| `timedOut` | boolean | Whether the timeout was hit |
| `tailOutput` | string | Tail of stdout/stderr |
| `checksPass` | boolean | Whether backpressure checks passed |
| `checksTimedOut` | boolean | Whether checks timed out |
| `checksOutput` | string | Checks stdout/stderr |
| `checksDuration` | number | Checks wall-clock duration |
| `parsedMetrics` | `Map<string, number>` | All parsed METRIC lines |
| `parsedPrimary` | number | Primary metric value |
| `metricName` | string | Primary metric name |
| `metricUnit` | string | Primary metric unit |

### LogDetails

| Field | Type |
|-------|------|
| `experiment` | `ExperimentResult` |
| `state` | `ExperimentState` |
| `wallClockSeconds` | number |

### AutoresearchRuntime

| Field | Type |
|-------|------|
| `autoresearchMode` | boolean |
| `dashboardExpanded` | boolean |
| `lastAutoResumeTime` | number |
| `experimentsThisSession` | number |
| `autoResumeTurns` | number |
| `lastRunChecks` | boolean |
| `lastRunDuration` | number |
| `runningExperiment` | object or null |
| `state` | `ExperimentState` |

## Tool Schemas (TypeBox)

### RunParams

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `command` | String | (required) | Command to execute |
| `timeout_seconds` | Number (optional) | 600 | Max execution time |
| `checks_timeout_seconds` | Number (optional) | 300 | Max time for backpressure checks |

### InitParams

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | String | (required) | Session name |
| `metric_name` | String | (required) | Primary metric name |
| `metric_unit` | String (optional) | -- | Unit of measurement |
| `direction` | String (optional) | -- | Optimization direction |

### LogParams

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `commit` | String | (required) | Git commit hash |
| `metric` | Number | (required) | Primary metric value |
| `status` | StringEnum | (required) | keep, discard, crash, or checks_failed |
| `description` | String | (required) | What was tried |
| `metrics` | Record (optional) | -- | Additional metrics |
| `force` | Boolean (optional) | -- | Force log even if inconsistent |

## Helper Functions

### Metric Parsing

**`parseMetricLines(output)`** -- Parses stdout for METRIC lines using the regex:

```
^METRIC\s+([\w.µ]+)=(\S+)\s*$
```

Returns `Map<string, number>`. Rejects `__proto__`, `constructor`, `prototype` keys (prototype pollution prevention). Last occurrence wins for duplicate metric names.

### Number Formatting

- **`commas(n)`** -- adds comma separators to numbers
- **`fmtNum(n, decimals)`** -- formats a number with specified decimal places
- **`formatNum(value, unit)`** -- formats a value with its unit

### Utilities

- **`createTempFileAllocator()`** -- lazy temp file path generator using `randomBytes` hex
- **`formatElapsed(ms)`** -- formats milliseconds as `"Xm XXs"` or `"XXs"`
- **`killTree(pid)`** -- tries `process.kill(-pid, SIGTERM)` then falls back to pid only

### Validation

- **`isAutoresearchShCommand(command)`** -- validates that a command runs `autoresearch.sh`. Strips env vars, `time`/`nice`/`nohup` wrappers, and checks known invocation patterns.

### Comparison and Statistics

- **`isBetter(current, best, direction)`** -- comparison helper for metric improvement
- **`sortedMedian(values)`** -- median of a sorted array
- **`computeConfidence(results, segment, direction)`** -- MAD-based confidence score. Requires 3+ data points. Returns `|best_delta| / MAD` or null.
- **`currentResults(results, segment)`** -- filters results by segment

### Configuration

- **`readConfig(cwd)`** -- reads `autoresearch.config.json`
- **`readMaxExperiments(cwd)`** -- reads `maxIterations` from config
- **`resolveWorkDir(ctxCwd)`** -- resolves effective working directory
- **`validateWorkDir(ctxCwd)`** -- validates working directory exists

### Baseline Lookups

- **`findBaselineMetric`** -- first experiment's primary metric in current segment
- **`findBaselineRunNumber`** -- first experiment's run number in current segment
- **`findBaselineSecondary`** -- first experiment's secondary metrics in current segment

### State Factories

- **`cloneExperimentState`** -- deep clone of experiment state
- **`createExperimentState`** -- creates a fresh state object
- **`createSessionRuntime`** -- creates a fresh runtime object
- **`createRuntimeStore()`** -- Map-based per-session runtime store with `ensure` and `clear` methods

## Event Handlers

| Event | Action |
|-------|--------|
| `session_start` | `reconstructState` -- rebuild from JSONL |
| `session_switch` | `reconstructState` -- rebuild from JSONL |
| `session_fork` | `reconstructState` -- rebuild from JSONL |
| `session_tree` | `reconstructState` -- rebuild from JSONL |
| `session_before_switch` | `clearOverlay` |
| `session_shutdown` | `clearSessionUi` + `runtimeStore.clear` |
| `agent_start` | Reset `experimentsThisSession` |
| `agent_end` | Clear `runningExperiment`, auto-resume logic (rate-limited to 5 min, max 20 turns) |
| `before_agent_start` | Inject system prompt with autoresearch mode instructions |

## Dashboard Rendering

**`renderDashboardLines(state, width, theme, maxRows)`** -- pure function generating colored TUI lines.

Displays:
- Runs summary
- Confidence score
- Baseline metric
- Progress: best kept vs baseline with delta percentage
- Secondary metrics with flow-wrap

**Table columns:**

| Column | Content |
|--------|---------|
| `#` | Run number |
| `commit` | Short commit hash |
| Primary metric (starred) | Primary metric value |
| Secondary metrics | One column per secondary metric |
| `status` | keep / discard / crash / checks_failed |
| `description` | What was tried |

**Color coding:**
- keep = green
- discard = yellow
- crash / checks_failed = red
- old segment = dim

**Column pruning:** drops secondary metric columns from right until the description column gets at least 25% of the available width.

## Auto-Resume Logic

On `agent_end`, if `autoresearchMode` is active and experiments ran this session:

1. **Rate limit:** once per 5 minutes
2. **Max turns:** 20 auto-resumes
3. Sends a user message to resume the loop, mentioning the ideas backlog if `autoresearch.ideas.md` exists

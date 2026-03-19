# Data Formats

## autoresearch.jsonl

Append-only JSONL file. Two types of lines:

### Config Header (written by init_experiment)

```json
{"type":"config","name":"Optimizing test speed","metricName":"total_us","metricUnit":"us","bestDirection":"lower"}
```

### Experiment Result (written by log_experiment)

```json
{"run":1,"commit":"abc1234","metric":15200,"metrics":{"compile_us":4200,"render_us":9800},"status":"keep","description":"baseline run","timestamp":1710847200000,"segment":0,"confidence":null}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| run | number | Sequential run number (1-indexed) |
| commit | string | Git commit hash (7 chars) |
| metric | number | Primary metric value |
| metrics | Record<string,number> | Secondary metrics |
| status | string | keep, discard, crash, or checks_failed |
| description | string | What was tried |
| timestamp | number | Unix timestamp (ms) |
| segment | number | Segment index (increments on re-init) |
| confidence | number \| null | Confidence score at time of logging |

## METRIC Line Format (in benchmark output)

```
METRIC name=value
```

- Regex: `^METRIC\s+([\w.]+)=(\S+)\s*$`
- Names: word chars (\w), dots
- Values: finite numbers only
- Rejected names: __proto__, constructor, prototype
- Duplicates: last occurrence wins (allows scripts to refine values)
- Parsed by run_experiment, suggested to agent for log_experiment

## autoresearch.md Template

```markdown
# Autoresearch: <goal>

## Objective
<What we're optimizing and the workload.>

## Metrics
- **Primary**: <name> (<unit>, lower/higher is better)
- **Secondary**: <name>, ...

## How to Run
`./autoresearch.sh` -- outputs `METRIC name=number` lines.

## Files in Scope
<Every file the agent may modify.>

## Off Limits
<What must NOT be touched.>

## Constraints
<Hard rules.>

## What's Been Tried
<Updated as experiments accumulate.>
```

## autoresearch.sh Template

```bash
#!/bin/bash
set -euo pipefail
# Pre-checks (fast, <1s)
# Run the benchmark
# Output METRIC lines
METRIC primary_name=value
METRIC secondary_name=value
```

## autoresearch.config.json

```json
{
  "workingDir": "/path/to/project",
  "maxIterations": 50
}
```

| Field | Type | Description |
|-------|------|-------------|
| workingDir | string | Override directory for all autoresearch operations. Absolute or relative (resolved against pi session cwd). Config file stays in session cwd. |
| maxIterations | number | Maximum experiments before auto-stopping. Agent is told to stop. |

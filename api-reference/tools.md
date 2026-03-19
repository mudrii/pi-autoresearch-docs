# Extension Tools

## init_experiment

Initializes the experiment session. Call once before the first run_experiment.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | string | yes | Human-readable session name (e.g., "Optimizing liquid for fastest execution and parsing") |
| metric_name | string | yes | Display name for primary metric (e.g., "total_us", "bundle_kb", "val_bpb") |
| metric_unit | string | no | Unit: "us", "ms", "s", "kb", "mb", or "" (unitless). Default: "" |
| direction | string | no | "lower" or "higher". Default: "lower" |

### Behavior

- Writes config header to autoresearch.jsonl
- If called again (re-init), starts a new segment (increments segment counter, resets baseline)
- Reads maxIterations from autoresearch.config.json
- Validates workingDir if configured
- Returns confirmation with metric info

## run_experiment

Runs a shell command as an experiment. Times wall-clock duration, captures output, detects pass/fail.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| command | string | yes | Shell command (e.g., "bash autoresearch.sh") |
| timeout_seconds | number | no | Kill after this many seconds. Default: 600 |
| checks_timeout_seconds | number | no | Kill autoresearch.checks.sh after this many seconds. Default: 300 |

### Behavior

- Validates workingDir, checks max experiments limit
- **Guard**: if autoresearch.sh exists, ONLY allows running it (prevents running custom commands that bypass the benchmark script)
- Spawns process via `bash -c {command}` in the working directory, detached with process group
- Streams output with 1-second timer updates (elapsed time + tail)
- Rolling buffer: keeps 2x DEFAULT_MAX_BYTES, evicts at line boundaries to avoid UTF-8 corruption
- Large output spills to temp file (lazy allocation)
- Parses METRIC lines from output (format: `METRIC name=value`)
- If benchmark passes and autoresearch.checks.sh exists, runs it automatically
- Output truncated to last 10 lines / 4KB for LLM context (wider truncation for TUI display)
- Handles: timeout, abort signal, process tree kill

### Guard logic (isAutoresearchShCommand)

- Strips env var assignments (FOO=bar)
- Strips harmless wrappers (env, time, nice, nohup with flags)
- Checks core command matches autoresearch.sh patterns (direct, ./, absolute path, bash/sh invocation)

## log_experiment

Records an experiment result. Call after every run_experiment.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| commit | string | yes | Git commit hash (short, 7 chars) |
| metric | number | yes | Primary metric value. 0 for crashes. |
| status | string | yes | "keep", "discard", "crash", or "checks_failed" |
| description | string | yes | Short description of what was tried |
| metrics | Record<string,number> | no | Secondary metrics as { name: value } pairs |
| force | boolean | no | Allow adding new secondary metrics not previously tracked |

### Behavior

- **Gate**: blocks "keep" if last run's checks failed
- Validates secondary metrics consistency (must provide all previously tracked metrics; new metrics require force=true)
- Appends result to state.results and autoresearch.jsonl
- Auto-detects secondary metric units from name suffixes (_us, _ms, _s, _sec, _kb, _mb)
- Computes confidence score after adding result
- **On keep**: runs `git add -A && git commit` with description + Result JSON trailer
- **On discard/crash/checks_failed**: reverts via `git checkout -- . && git clean -fd`, preserving autoresearch files (jsonl, md, sh, checks.sh, ideas.md)
- Checks max experiments limit and stops loop if reached
- Updates widget and fullscreen overlay

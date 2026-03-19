# The Experiment Loop

## How the Loop Works
1. **Setup**: Agent creates `autoresearch.md` (session doc) and `autoresearch.sh` (benchmark script)
2. **init_experiment**: Configures metric name, unit, direction. Writes config header to JSONL.
3. **Baseline**: First run establishes the baseline metric value
4. **Loop**: edit -> commit -> run_experiment -> log_experiment -> keep or revert -> repeat forever

## Loop Rules (from SKILL.md)
- **LOOP FOREVER** -- never ask "should I continue?". The user expects autonomous work.
- **Primary metric is king** -- improved -> keep, worse/equal -> discard
- **Watch confidence score** -- after 3+ runs, >=2.0x = likely real, <1.0x = within noise
- **Simpler is better** -- removing code for equal perf = keep
- **Don't thrash** -- repeatedly reverting same idea? Try something structurally different
- **Crashes**: fix if trivial, otherwise log and move on
- **Think longer when stuck** -- re-read source, study profiling data
- **Never stop** -- user may be away for hours

## Session Files
| File | Purpose |
|------|---------|
| `autoresearch.md` | Living session document -- objective, metrics, files in scope, what's been tried |
| `autoresearch.sh` | Benchmark script -- pre-checks, workload, outputs `METRIC name=value` lines |
| `autoresearch.checks.sh` | (optional) Correctness checks -- tests, types, lint |
| `autoresearch.jsonl` | Append-only experiment log -- one JSON line per run |
| `autoresearch.ideas.md` | (optional) Ideas backlog for deferred optimizations |
| `autoresearch.config.json` | (optional) Config: workingDir, maxIterations |

## METRIC Line Format
The benchmark script outputs structured lines that run_experiment parses automatically:
```
METRIC total_us=15200
METRIC compile_us=4200
METRIC render_us=9800
```

Rules:
- Format: `METRIC name=value` (one per line)
- Names: word chars, dots, or special chars (no `=` or specials)
- Values: must be finite numbers
- Duplicates: last occurrence wins
- The primary metric (matching init_experiment's metric_name) is extracted automatically

## Auto-Commit and Auto-Revert
- **keep**: log_experiment runs `git add -A && git commit` with description + metric result trailer
- **discard/crash/checks_failed**: log_experiment reverts all changes EXCEPT autoresearch session files (autoresearch.jsonl, autoresearch.md, autoresearch.sh, autoresearch.checks.sh, autoresearch.ideas.md)

## Segments
- Each init_experiment call starts a new "segment" (baseline reset)
- Old segment results remain in the dashboard (shown dimmed)
- Useful when the optimization target changes mid-session

## Auto-Resume
- When the agent ends (context limit, etc.), pi-autoresearch auto-resumes if:
  - autoresearchMode is active
  - At least 1 experiment ran this session
  - Rate limited: once per 5 minutes
  - Max 20 auto-resume turns
- The agent reads autoresearch.md on startup for full context

## Ideas Backlog
- Append promising but deferred optimizations to `autoresearch.ideas.md`
- On resume, check the file, prune stale entries, experiment with the rest
- When all paths exhausted, delete the file and write a summary

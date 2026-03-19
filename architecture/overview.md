# Architecture Overview

## What pi-autoresearch is

pi-autoresearch is a pi extension + skill package for autonomous experiment loops. pi is an AI coding agent (terminal-based, by Mario Zechner / @mariozechner).

It works for any optimization target: test speed, bundle size, LLM training, build times, Lighthouse scores, or anything else that can be measured with a number.

Inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch).

## Extension + Skill Separation

The system is split into two layers:

**Extension (global)** -- domain-agnostic infrastructure:
- Tools: `init_experiment`, `run_experiment`, `log_experiment`
- Widget and dashboard
- JSONL persistence
- Confidence scoring
- Auto-resume
- Auto-commit / revert

**Skill (per-domain)** -- domain-specific knowledge:
- What command to run
- What metric to optimize
- Files in scope

## Key Files

| File | Purpose |
|------|---------|
| `extensions/pi-autoresearch/index.ts` | Single 2,424-line TypeScript file containing the entire extension |
| `skills/autoresearch-create/SKILL.md` | Skill definition: setup instructions, loop rules, file templates |
| `package.json` | pi package manifest (name: pi-autoresearch, version: 1.0.0) |

## Dependencies (Peer)

| Package | Provides |
|---------|----------|
| `@mariozechner/pi-ai` | Core pi AI framework (`StringEnum`) |
| `@mariozechner/pi-coding-agent` | Coding agent infrastructure (`ExtensionAPI`, `ExtensionContext`, `Theme`, `truncateTail`, `formatSize`) |
| `@mariozechner/pi-tui` | Terminal UI primitives (`Text`, `truncateToWidth`, `matchesKey`, `visibleWidth`) |
| `@sinclair/typebox` | JSON Schema type builder (`Type.Object`, `Type.String`, `Type.Number`, etc.) |

## Session Files

These files are created in the working directory during a session:

| File | Description |
|------|-------------|
| `autoresearch.jsonl` | Append-only log of every experiment (JSONL format). Config headers + result entries. |
| `autoresearch.md` | Living session document: objective, metrics, files in scope, what's been tried. Enables session resumption by fresh agents. |
| `autoresearch.sh` | Benchmark script (bash, `set -euo pipefail`): pre-checks, runs workload, outputs `METRIC` lines. |
| `autoresearch.checks.sh` | (Optional) Backpressure checks: tests, types, lint. Runs after passing benchmarks. |
| `autoresearch.ideas.md` | (Optional) Ideas backlog for deferred optimizations. |
| `autoresearch.config.json` | (Optional) Config: `workingDir` override, `maxIterations`. |

## Experiment Lifecycle

1. **init_experiment** -- configure session (name, metric, unit, direction), writes config header to JSONL
2. Agent makes code changes, commits
3. **run_experiment** -- runs command (usually `autoresearch.sh`), times it, captures output, parses `METRIC` lines, optionally runs checks
4. **log_experiment** -- records result (keep/discard/crash/checks_failed), auto-commits on keep, auto-reverts on discard/crash, appends to JSONL, updates widget
5. Repeat forever until interrupted

## State Management

**ExperimentState** holds the core session state:
- `results[]` -- all experiment results
- `bestMetric` / `bestDirection` -- current best and optimization direction
- `metricName` / `metricUnit` -- what is being measured
- `secondaryMetrics[]` -- additional tracked metrics
- `name` -- session name
- `currentSegment` -- current experiment segment
- `maxExperiments` -- iteration cap
- `confidence` -- current confidence score

**AutoresearchRuntime** holds per-session runtime state:
- `autoresearchMode` -- whether the loop is active
- `dashboardExpanded` -- dashboard visibility
- `experimentsThisSession` -- counter
- `runningExperiment` -- currently executing experiment
- `state` -- the `ExperimentState`

**State reconstruction:**
- State is reconstructed from `autoresearch.jsonl` on session start, switch, or fork
- Fallback: reconstruct from pi session history (backward compatibility)
- Per-session isolation via `runtimeStore` keyed by `sessionId`

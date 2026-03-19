# Getting Started

## Prerequisites
- pi AI coding agent installed (by Mario Zechner / @mariozechner)
- A project with something to optimize (test speed, bundle size, ML training, etc.)

## Installation
```bash
pi install https://github.com/davebcn87/pi-autoresearch
```

Manual install:
```bash
cp -r extensions/pi-autoresearch ~/.pi/agent/extensions/
cp -r skills/autoresearch-create ~/.pi/agent/skills/
```
Then `/reload` in pi.

## Quick Start
1. Run `/skill:autoresearch-create` in pi
2. The agent asks about your goal, command, metric, and files in scope (or infers from context)
3. It creates a branch, writes `autoresearch.md` and `autoresearch.sh`, runs baseline, starts looping
4. Monitor via the status widget (always visible above editor)
5. Expand dashboard with Ctrl+X, fullscreen with Ctrl+Shift+X
6. Interrupt with Escape anytime

## Example Domains
| Domain | Metric | Command |
|--------|--------|---------|
| Test speed | seconds | `pnpm test` |
| Bundle size | KB | `pnpm build && du -sb dist` |
| LLM training | val_bpb | `uv run train.py` |
| Build speed | seconds | `pnpm build` |
| Lighthouse | perf score | `lighthouse http://localhost:3000 --output=json` |

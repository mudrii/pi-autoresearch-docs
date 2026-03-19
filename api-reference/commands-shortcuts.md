# Commands and Keyboard Shortcuts

## /autoresearch Command

| Usage | Description |
|-------|-------------|
| `/autoresearch <text>` | Enter autoresearch mode. If autoresearch.md exists, resumes loop with `<text>` as context. Otherwise sets up new session. |
| `/autoresearch off` | Leave autoresearch mode. Stops auto-resume, clears runtime state, keeps autoresearch.jsonl. |
| `/autoresearch clear` | Delete autoresearch.jsonl, reset all state, turn mode off. Clean start. |
| `/autoresearch` (no args) | Show help text |

## Keyboard Shortcuts

| Shortcut | Description |
|----------|-------------|
| `Ctrl+X` | Toggle dashboard expand/collapse (inline widget <-> full results table) |
| `Ctrl+Shift+X` | Open fullscreen scrollable dashboard overlay |

## Fullscreen Overlay Navigation

| Key | Action |
|-----|--------|
| `Up` / `k` | Scroll up one line |
| `Down` / `j` | Scroll down one line |
| `PageUp` / `u` | Scroll up one page |
| `PageDown` / `d` | Scroll down one page |
| `g` | Jump to top |
| `G` | Jump to bottom |
| `Escape` / `q` | Close overlay |

## UI Elements

### Status Widget (collapsed, always visible above editor)

```
12 runs 8 kept | * total_us: 15,200 #8 (-12.3%) | conf: 2.1x  compile_us: 4,200 (-5.2%)  | Session Name  (ctrl+x expand)
```

### Expanded Dashboard (Ctrl+X)

- Header with session name and keyboard hints
- Summary: runs count, kept/discarded/crashed/checks_failed counts, confidence score
- Baseline and progress metrics with delta percentages
- Results table: # | commit | primary | secondary... | status | description
- Shows last 6 runs, older runs collapsed with "... N earlier runs"

### Fullscreen Overlay (Ctrl+Shift+X)

- Same content as expanded dashboard but full terminal height
- Shows ALL rows (no maxRows limit)
- Live spinner with elapsed time for running experiments
- Scrollable with vim-like navigation

### Running State

When an experiment is in progress, widget shows "running... | {command} (waiting for first logged result)"

# Confidence Scoring

## Overview
After 3+ experiments in a session, pi-autoresearch computes a confidence score that measures how the best improvement compares to the session's noise floor. This helps distinguish real gains from benchmark jitter.

## How It Works
1. Collect all metric values from the current segment where metric > 0
2. Compute the **median** of all values
3. Compute **deviations**: |value - median| for each value
4. Compute **MAD** (Median Absolute Deviation): the median of the deviations
5. Find the **best kept metric** in the current segment
6. Compute **delta**: |best_kept - baseline|
7. **Confidence** = delta / MAD

## Interpretation
| Confidence | Color | Meaning |
|-----------|-------|---------|
| >= 2.0x | green | Improvement is likely real |
| 1.0-2.0x | yellow | Above noise but marginal |
| < 1.0x | red | Within noise -- consider re-running |

## Edge Cases
- Returns null if fewer than 3 data points (insufficient data)
- Returns null if MAD is 0 (all values identical -- no measurable noise)
- Returns null if no baseline or no best kept metric different from baseline
- Advisory only -- never auto-discards results

## Why MAD?
Median Absolute Deviation is a robust noise estimator. Unlike standard deviation, it's not skewed by outliers (like a single crashed run or an anomalously good result). This makes it more reliable for benchmark data which can be noisy and non-normal.

## Display
- Shown in: widget (collapsed), expanded dashboard, fullscreen overlay, log_experiment output
- Persisted to autoresearch.jsonl on each result for post-hoc analysis
- Format: `conf: X.Yx`

## Tips for Fast Benchmarks
For fast, noisy benchmarks (< 5s), run the workload multiple times inside autoresearch.sh and report the median. This produces stable data points and makes the confidence score reliable from the start.

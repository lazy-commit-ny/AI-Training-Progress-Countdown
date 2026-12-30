# AI Training ETA Timer

A lightweight, single-file web app that estimates the remaining time for AI/ML training runs. Paste your training logs as they appear to automatically calibrate the pace, count down in real time, and visualize progress.

No installation or backend required—just open it in a browser or host it on GitHub Pages.

## Live Demo

`[https://<username>.github.io/<repository-name>/](https://lazy-commit-ny.github.io/AI-Training-Progress-Countdown/)`

## Features

- **Real-time countdown:** Counts down every second based on the estimated finish time.
- **Adaptive pace calibration:** Calculates the interval speed (`sec/step`) between any two logs, regardless of how frequently your training prints updates.
- **Warm-up handling:** After the second log entry, it switches from a simple overall average to an exponential moving average (EMA) based on recent intervals, reducing the skew from initial setup/warm-up steps.
- **Dual-layer progress bar:**
  - **Solid bar:** Confirmed progress from pasted logs.
  - **Soft bar:** Estimated progress that advances smoothly alongside the countdown.
- **Instant paste support:** Automatically parses and updates the timer as soon as you paste a log line.
- **Update history:** Keeps a log of interval speeds so you can spot slowdowns or speedups during training.

## Supported Log Formats

The parser looks for `step X/Y` and an elapsed time label (`経過` or `elapsed`). Examples:

```text
step 1/250 (0.4%) | loss: 4.7747 | 経過: 16.1秒
step 10/250 | 経過: 120.5秒
Step 10/250 | elapsed: 2m 0s
step 50/250 | elapsed: 05:12

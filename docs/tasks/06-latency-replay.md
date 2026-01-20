# 06 — Latency & Replay Harness

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Measure tail latency and replay captured feeds deterministically.

## Checklist
- Build a replay tool that consumes recorded packets.
- Record latency histograms (P50/P95/P99/P99.9).
- Add a regression runner with baseline thresholds.
- Define the time source (steady clock vs hardware timestamp).
- Store raw measurements for offline analysis.

## Planned Files
- `include/tools/replay.hpp`
- `src/tools/replay.cpp`
- `include/metrics/latency.hpp`
- `src/metrics/latency.cpp`

## Acceptance
- Replay produces identical snapshots across runs.
- Latency report exports in a simple text or CSV format.
- Regression runner fails when thresholds are exceeded.

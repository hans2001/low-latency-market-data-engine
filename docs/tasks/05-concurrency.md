# 05 — Concurrency & Contention Strategy

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Pick a threading model and keep contention low.

## Checklist
- Choose model (single writer, sharded books, or staged pipeline).
- Define read access strategy (snapshots, RCU, or locks).
- Add counters for stalls, queue depth, and contention.
- Define thread pinning and affinity rules (if used).
- Document ownership of buffers and update objects.

## Planned Files
- `include/engine/concurrency.hpp`
- `src/engine/concurrency.cpp`

## Acceptance
- Threading model documented with a simple diagram.
- Metrics emitted for contention hot spots.
- No data races in basic stress tests.

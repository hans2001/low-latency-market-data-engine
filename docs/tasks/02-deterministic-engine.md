# 02 — Deterministic State Engine

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Apply updates in a deterministic order and support full reconstruction.

## Checklist
- Define event ordering rules (sequence, timestamp, or feed order).
- Specify conflict resolution when multiple events share a timestamp.
- Handle duplicates and out-of-order messages safely.
- Add snapshot + incremental reconstruction flow.
- Define idempotent behavior for repeat snapshots.

## Planned Files
- `include/engine/state_engine.hpp`
- `src/engine/state_engine.cpp`

## Acceptance
- Determinism rules written down and tested.
- Replay path yields identical snapshots across runs.
- Gaps and duplicates are surfaced with counters or logs.

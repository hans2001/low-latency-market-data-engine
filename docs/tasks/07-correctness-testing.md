# 07 — Correctness & Testing

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Prove book correctness under edge cases and concurrency.

## Checklist
- Unit tests for add/modify/delete, crosses, and resets.
- Concurrency tests for invariants under load.
- Historical replay tests vs. expected snapshots.
- Property-based tests for random update sequences.
- Negative tests for malformed packets and invalid sizes.

## Planned Files
- `tests/unit/order_book_tests.cpp`
- `tests/unit/state_engine_tests.cpp`
- `tests/benchmarks/replay_bench.cpp`

## Acceptance
- All edge cases have a reproducible test.
- Replay test matches known snapshots byte-for-byte.
- A failing test is easy to reproduce from fixtures.

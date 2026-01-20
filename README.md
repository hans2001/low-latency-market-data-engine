# Low-Latency Market Data Engine (C++20)

A C++20, in-memory L2 limit order book and market-data engine built for
deterministic replay and low-variance tail latency under bursty feeds.

## Impact (Plain English)
- Turns raw market data into a consistent, replayable order book state.
- Makes performance regressions visible with repeatable tail-latency tests.

## Motivation
Built from genuine interest in low-latency market-data systems and performance
engineering.

## System Overview
- Ingests UDP multicast feeds and parses binary updates.
- Maintains an in-memory L2 order book with deterministic updates.
- Supports snapshot + incremental replay for full-state reconstruction.
- Measures P50/P95/P99/P99.9 latency for regression tracking.

## Highlights
- Zero-copy oriented ingest path to reduce per-packet overhead.
- Contention-aware synchronization to minimize cache misses.
- Deterministic replay to validate correctness under load.

## Tech Stack
- C++20
- UDP multicast networking
- Lock-aware concurrency patterns
- In-memory data structures optimized for locality

## Repo Layout
- `src/` — core engine and networking components.
- `include/` — public headers.
- `tests/` — unit and benchmark tests.
- `docs/` — specs, design notes, and references.
- `scripts/` — developer tooling and run helpers.
- `config/` — configuration and example settings.
- `CMakeLists.txt` — build configuration (placeholder).

## Build & Run (Scaffold)
Build tooling is scaffolded with CMake but no targets are wired yet. Use this
section as the single source of truth once targets are added.

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build
```

## Status
Work in progress. See `spec.md` for the concrete implementation plan.

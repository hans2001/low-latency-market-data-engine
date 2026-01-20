# Architecture Overview

This document captures the intended system shape at a high level. It avoids
implementation details until core modules are introduced.

## Goals
- Deterministic replay from snapshots + incremental updates.
- Low-variance tail latency under bursty feeds.
- Clear separation between ingest, parsing, and book updates.

## Pipeline (Conceptual)
1. **UDP Multicast Ingest** — receives packets and validates sequence/gaps.
2. **Binary Parser** — converts packets into typed updates.
3. **State Engine** — applies updates to the in-memory L2 order book.
4. **Snapshot Writer** — emits periodic snapshots and metrics.
5. **Replay Harness** — replays recorded streams for correctness and latency.

## Concurrency Model (Intended)
- Single-writer update path for deterministic ordering.
- Read-only snapshots for downstream consumers.
- Contention-aware synchronization where readers must see consistent state.

## Data Layout
- Cache-friendly level arrays with fixed depth when possible.
- Compact representations for price/size fields.

## Observability
- Latency histogram tracking (P50/P95/P99/P99.9).
- Counters for packet drops, gaps, and parser errors.

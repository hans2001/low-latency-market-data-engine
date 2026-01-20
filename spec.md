# Project Specification — Low-Latency Market Data Engine

This document lists the concrete steps required to complete the project. Each
item should become a trackable task with a test or measurable outcome.

For friendly, checklist-style task guides, see `docs/tasks/README.md`.

## 1) Core Data Model
- Define L2 order book structures: levels, price/size, side, and update types.
- Specify invariants (e.g., sorted levels, no negative sizes, max depth).
- Create serialization format for snapshots.

## 2) Deterministic State Engine
- Implement deterministic apply/update pipeline.
- Support idempotent handling of duplicates and out-of-order updates.
- Add snapshot + incremental reconstruction flow.

## 3) UDP Multicast Ingest
- Build a UDP multicast receiver with configurable NIC and group.
- Implement zero-copy or minimal-copy packet parsing path.
- Add packet sequence validation and gap detection.

## 4) Binary Parser
- Define input message schema and versioning strategy.
- Implement parser with strict bounds checking.
- Add fuzz tests for parser robustness.

## 5) Concurrency & Contention Strategy
- Choose threading model (single writer, reader snapshots, or sharded books).
- Implement lock-free or contention-aware primitives where applicable.
- Add perf counters for queue depths, drops, and stalls.

## 6) Latency & Replay Harness
- Implement replay tool that can deterministically re-run captured feeds.
- Add tail-latency metrics (P50/P95/P99/P99.9) and export.
- Build a regression baseline runner with threshold alerts.

## 7) Correctness & Testing
- Unit tests for book updates and edge cases (crossing, deletes, gaps).
- Concurrency tests for races and invariants under load.
- Historical data replay tests for consistency vs. expected snapshots.

## 8) Configuration & CLI
- Add CLI to configure feeds, symbols, and output targets.
- Support config files in `config/` with examples.
- Provide run scripts in `scripts/` for common workflows.

## 9) Documentation & Examples
- Add architecture notes in `docs/architecture.md`.
- Provide example input fixtures in `data/sample/`.
- Document performance tuning tips.

## 10) Packaging & CI
- Add build system (e.g., CMake) and static analysis tooling.
- Configure CI for tests and formatting checks.
- Publish performance benchmarks and results.

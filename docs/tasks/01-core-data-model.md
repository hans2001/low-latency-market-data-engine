# 01 — Core Data Model

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Define the L2 order book data structures and invariants.

## Checklist
- Decide level depth (fixed vs dynamic) and price/size types.
- Define update types (add, modify, delete, trade, reset).
- Choose price/size representation (integer ticks vs fixed-point).
- Write invariants (sorted levels, non-negative sizes, max depth).
- Define behavior for empty levels and crossed books.
- Plan snapshot serialization format and version tag.

## Planned Files
- `include/engine/order_book.hpp`
- `src/engine/order_book.cpp`

## Acceptance
- Invariants documented in code comments or `docs/`.
- Snapshot format written down with an example payload.
- Example update sequence yields a deterministic final book.

# 04 — Binary Parser

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Parse raw packets into typed updates safely and fast.

## Checklist
- Define message schema and versioning.
- Implement bounds-checked parsing.
- Decide on endian handling and alignment rules.
- Add fuzz tests for malformed packets.
- Add golden fixtures for known-good packets.

## Planned Files
- `include/net/binary_parser.hpp`
- `src/net/binary_parser.cpp`

## Acceptance
- Parser rejects invalid packets without crashes.
- Sample fixtures parse into expected update structs.
- Version mismatch is detected and reported.

# 10 — Packaging & CI

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Add repeatable builds and automated checks.

## Checklist
- Flesh out CMake targets and build profiles.
- Add static analysis or formatting checks.
- Configure CI to run tests and report failures.
- Define build matrix (OS/compiler versions).
- Cache dependencies and build artifacts for speed.

## Planned Files
- `CMakeLists.txt`
- `.github/workflows/ci.yml`

## Acceptance
- CI passes on main with a clean build and test run.
- Formatting/lint checks fail fast with clear output.

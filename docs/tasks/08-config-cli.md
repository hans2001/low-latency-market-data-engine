# 08 — Configuration & CLI

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Make the system easy to run and reconfigure.

## Checklist
- Add CLI flags for feed, symbols, and output paths.
- Support config files with a clear schema.
- Provide example configs under `config/`.
- Define default values and config precedence (CLI > file > defaults).
- Add validation with clear error messages.

## Planned Files
- `include/app/cli.hpp`
- `src/app/cli.cpp`
- `config/example.toml`

## Acceptance
- `--help` output lists all options with defaults.
- Example config can boot the pipeline without edits.
- Invalid configs fail fast with actionable errors.

# Repository Guidelines

## Project Structure & Module Organization
This repository is currently minimal and only includes `README.md`. As code is added, keep a predictable layout so contributors can navigate quickly. Recommended defaults:
- `src/` for application and library code.
- `tests/` for automated tests.
- `config/` for environment-specific configuration and templates.
- `scripts/` for maintenance and developer tooling.

If you introduce a new top-level folder, document it here with a one-line purpose statement.

## Build, Test, and Development Commands
No build system or package manager is defined yet. When you add one, document it here with short, runnable examples. For example:
- `make build` — compile or package the service.
- `make test` — run the full test suite.
- `./scripts/dev.sh` — run local development dependencies.

Keep commands portable and avoid hidden environment assumptions.

## Coding Style & Naming Conventions
There is no enforced style guide at present. Until a formatter or linter is introduced:
- Use consistent indentation (2 or 4 spaces) across the project.
- Prefer clear, domain-specific names (e.g., `market_data_feed`, `order_book`).
- Keep modules small and cohesive; avoid long, multi-purpose files.

If you add tooling (e.g., `ruff`, `clang-format`, `prettier`), list the exact command and configuration file path.

## Testing Guidelines
No test framework is configured yet. When tests are introduced:
- Place tests in `tests/` or alongside code using a consistent suffix (e.g., `_test`, `.spec`).
- Document the test runner and how to execute a single test file.
- State any coverage expectations or CI gates.

## Commit & Pull Request Guidelines
Git history currently contains a single commit (`first commit`), so no convention is established. Until then:
- Use imperative, concise messages (e.g., "Add order book parser").
- Keep PRs focused and include a short description of intent and scope.
- Link issues or requirements when applicable.

## Configuration & Security Notes
Do not commit secrets or credentials. Store local configuration in ignored files (e.g., `.env.local`) and document required variables in `README.md` or a dedicated `config/README.md`.

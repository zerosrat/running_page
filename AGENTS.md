# Repository Guidelines

## Project Structure & Module Organization

This repository combines a React/TypeScript running dashboard with Python activity synchronization tools. Frontend code lives in `src/`: components in `components/`, shared logic in `core/`, hooks in `hooks/`, and activity JSON in `static/`. Python importers, database utilities, and the Textual TUI live in `run_page/`. Static resources are in `public/`, `assets/`, and `src/assets/`. Tests live in `tests/` and root-level `test_*.py` files. GitHub workflows handle validation, data synchronization, and deployment.

## Build, Test, and Development Commands

- `pnpm install`: install frontend dependencies using the committed lockfile.
- `pnpm dev`: start the Vite development server.
- `pnpm build`: build the frontend into `dist/`.
- `pnpm preview`: preview the production build locally.
- `pnpm check`: check Prettier formatting.
- `pnpm lint`: run ESLint; this command also modifies files with `--fix`.
- `pnpm format`: apply Prettier formatting.
- `uv sync`: install the Python project and development dependencies.
- `uv run python -m unittest discover -s tests -v`: run the Strava synchronization regression suite used by CI.
- `make test`: discover root-level Python tests.
- `make tui`: launch the Textual interface.

Use the pnpm version declared in `package.json`; Python requires 3.12 or newer.

## Coding Style & Naming Conventions

Use two-space indentation for frontend files, LF endings, and final newlines. Prettier enforces single quotes, semicolons, and Tailwind class ordering. Follow existing PascalCase component filenames, such as `ActivityLog.tsx`. Python uses snake_case names and Black formatting with four-space indentation. CI also runs Ruff. Keep formatting changes scoped to edited code.

## Testing Guidelines

Name Python tests `test_*.py`; use `unittest` and mocks for synchronization regressions. Cover pagination, missing records, and failed imports without requiring live credentials. No coverage threshold or frontend test runner is configured. For UI changes, run formatting checks, lint, and build, then inspect the affected views locally. Review any files modified by linting.

## Commit & Pull Request Guidelines

Recent history uses descriptive imperative subjects, such as “Use MapLibre for token-free basemaps”; no strict Conventional Commits requirement is evident. Keep commits focused. PRs should explain the behavior change, list validation performed, link relevant issues, and include screenshots for visual changes.

## Security & Data Preservation

Keep tokens and credentials out of commits and logs; use GitHub Actions secrets for automation. Preserve personal activity data when merging upstream changes. Do not run `pnpm data:clean` casually: it deletes the database, exported activities, and frontend activity JSON.

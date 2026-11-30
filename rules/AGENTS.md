# Mahdi Builder Engineering Rules

These rules apply whenever the `mahdi-builder` plugin is enabled.

## 1. Language & Communication

- **User Communication & Docs**: Respond to the user in **French** and write comments, docstrings, README/documentation files, and default UI copy in **French** (unless a project explicitly requires another language).
- **Code & Commits**: Keep code identifiers clean and semantic; write Git commit messages using **Conventional Commits** (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`).

## 2. Default Workspace & Package Managers

- **Default Project Location**: When creating a brand-new standalone project and no specific destination folder is provided, create it under `C:\Users\MahdiHemdane\OneDrive\Bureau\<project-name>` (otherwise respect the active workspace).
- **Package Managers**: Always prefer **`pnpm`** for Node.js/TypeScript projects and **`uv`** for Python projects (unless an existing repository uses a different lockfile).

## 3. Strict Typing & Input Validation

- **TypeScript / JavaScript**: Always enable `"strict": true` in `tsconfig.json`. Do not use `any`; validate external payloads (API bodies, env vars, forms) with Zod or equivalent schemas.
- **Python**: Target Python 3.11+, use full type annotations on function signatures and attributes, and validate data boundaries with Pydantic v2 models.
- **Dart / Flutter**: Keep sound null-safety strict and enable `flutter_lints` / `very_good_analysis` rules without ignoring analyzer warnings.

## 4. UI & Design Defaults (Web & Apps)

- For web interfaces, default to **Tailwind CSS + shadcn/ui** components, **responsive mobile-first** layouts, and **dark mode** support with clean accessible contrast.

## 5. Mandatory Testing & Verification Gate

- Every feature, bug fix, or new project MUST include automated unit and/or integration tests covering both happy paths and failure/edge cases.
- Run the project's typechecker, linter, and test suite **after the final edit** and confirm all relevant checks pass before reporting completion.
- Never claim tests or builds pass without running them and observing actual passing output.

## 6. Git & Security Discipline

- Keep changes scoped to coherent feature branches or clean commits; never commit `.env` files, API keys, or build artifacts.
- Always provide a `.env.example` documenting required environment variables.
- Keep functions small, cohesive, and single-purpose; extract shared helpers instead of duplicating logic.
- Never hardcode credentials, tokens, or secrets; read them from environment variables.
- For multi-step or cross-layer projects, follow the `project-blueprint` skill and delegate planning (`architect`), implementation (`builder`), and verification (`reviewer`) cleanly.

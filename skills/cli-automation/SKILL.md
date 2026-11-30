---
name: cli-automation
description: >-
  Builds reliable Node.js/TypeScript or Python CLI tools, scrapers, and automation pipelines with structured logging and tests.
  Use this skill when creating command-line utilities, batch processors, or developer automation scripts.
---

# CLI & Automation Workflow

## Stack & Conventions

- **Python CLI**: `typer` or `argparse` + `rich` for clean output + `pydantic` for config validation + `pytest` for tests.
- **Node/TS CLI**: TypeScript (`strict: true`) + `commander` or Node `util.parseArgs` + `zod` + `vitest`.
- **Reliability**:
  - Support `--dry-run`, `--verbose`, and non-interactive flags for automation.
  - Use explicit exit codes (`0` success, non-zero on validation/runtime failure).
  - Write logs/diagnostics to `stderr` when `stdout` emits machine-readable output (e.g. JSON).

## Steps

1. **Design CLI Contract**:
   - Define subcommands, options, defaults, environment variable fallbacks, and help descriptions.
2. **Isolate Side Effects**:
   - Keep filesystem, network, and subprocess calls behind small injectable adapters so core logic is 100% unit-testable with temporary directories (`tmp_path` / `fs.mkdtemp`).
3. **Verification**:
   - Run typecheck + linter.
   - Run unit tests covering valid runs, `--dry-run`, missing inputs, and failure exit codes.
   - Execute `--help` and a smoke run to verify CLI entrypoint packaging.

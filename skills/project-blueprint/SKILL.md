---
name: project-blueprint
description: >-
  Orchestrates end-to-end creation of a new software project from requirements to tested delivery.
  Use this skill when the user asks to build a new application, service, agent, or tool from scratch.
---

# Project Blueprint Workflow

Follow this structured pipeline whenever building a new project or major module.

## Steps

1. **Intake & Stack Selection**:
   - Confirm target platform, core features, persistence needs, and deployment target.
   - Activate the matching domain skill (`web-fullstack`, `python-adk-gemini`, `mobile-desktop`, or `cli-automation`).

2. **Architecture (`architect` subagent)**:
   - Delegate or draft the directory tree, data schemas, API contracts, `.env.example` variables, and test plan before writing application code.

3. **Scaffold & Git Setup**:
   - Initialize project files, `.gitignore`, linter/typechecker configs (`strict: true` / Ruff + mypy/pyright), and test runner.
   - If inside a Git repo (or initializing one), create a clean initial baseline using Conventional Commits (`chore: scaffold project structure`).

4. **Modular Implementation (`builder` subagent)**:
   - Build in layers: configuration & schemas -> core services -> API/UI -> unit & integration tests.
   - Write comments, docstrings, and documentation in French (unless specified otherwise), and report progress to the user in French.

5. **Verification Gate (`reviewer` subagent)**:
   - Run typecheck, linter, unit/integration tests, and production build after the final edit.
   - Fix any errors and re-run checks until everything passes cleanly.

6. **Delivery**:
   - Summarize implemented files, exact commands/tests verified, and how to run the project locally.

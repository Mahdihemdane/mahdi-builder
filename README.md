# Mahdi Builder (`mahdi-builder`)

Personal multi-agent software factory plugin for Antigravity, designed to architect, build, and verify projects across:

- **Web Full-stack**: Next.js / React, TypeScript (`strict: true`), Tailwind CSS
- **Backend & AI Agents**: Python, FastAPI, Pydantic, Google ADK & Gemini API (`google-genai`)
- **Mobile & Desktop**: Flutter, React Native (Expo), Electron, Tauri
- **CLI & Automation**: Node.js / TypeScript & Python automation tools

## Included Components

- **Rules** (`rules/AGENTS.md`): Enforces strict typing, mandatory automated tests, English code/comments, French user responses, and Conventional Commits.
- **Subagents** (`agents/`):
  - `architect`: Designs architecture, stack choices, contracts, and test plans.
  - `builder`: Implements modular, strictly typed code.
  - `reviewer`: Runs linters, typechecks, and tests, and audits security/quality.
- **Skills** (`skills/`):
  - `project-blueprint`
  - `web-fullstack`
  - `python-adk-gemini`
  - `mobile-desktop`
  - `cli-automation`
  - `docker-cicd`
  - `database-modeling`
  - `web-scraping`
  - `security-deploy`

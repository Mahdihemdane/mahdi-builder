---
name: python-adk-gemini
description: >-
  Builds Python backend APIs with FastAPI, Pydantic v2, Google ADK, and the official google-genai SDK.
  Use this skill when developing Python APIs, data/automation backends, or AI agents powered by Google Gemini or Google ADK.
---

# Python, FastAPI & Google ADK / Gemini API Workflow

## Stack & Conventions

- **Python**: 3.11+ with full type annotations. Always prefer **`uv`** and `pyproject.toml` (unless the repo already uses another tool).
- **API**: FastAPI + Pydantic v2 (`pydantic-settings` for environment config).
- **Gemini & ADK**:
  - Use the official `google-genai` SDK (`from google import genai`) for direct Gemini API calls (never legacy deprecated `google-generativeai`).
  - Use `google-adk` when building structured multi-agent workflows, tool registries, sessions, or ADK runners.
  - Keep `GEMINI_API_KEY` / Google Cloud credentials strictly in `.env` and document them in `.env.example`.
- **Quality & Tests**: `ruff` for linting/formatting, `mypy` or `pyright` for type checking, `pytest` (+ `httpx` `TestClient` / `AsyncClient`) for tests.

## Steps

1. **Structure**:
   ```text
   project/
   ├── pyproject.toml
   ├── .env.example
   ├── app/
   │   ├── config.py        # Pydantic BaseSettings
   │   ├── schemas.py       # Request/response Pydantic models
   │   ├── agents/          # Google ADK agents & tools or Gemini service wrappers
   │   ├── api/             # FastAPI routers
   │   └── main.py          # App factory & lifespan
   └── tests/
       └── test_*.py
   ```
2. **Agent & API Design**:
   - Define deterministic tool functions with clear docstrings and typed parameters so Gemini/ADK generates accurate tool calls.
   - Mock external LLM/API network calls in unit tests using dependency overrides or fakes, and keep optional live integration tests marked separately.
3. **Verification**:
   - Run `ruff check .`
   - Run `mypy app` (or `pyright`)
   - Run `pytest -v`

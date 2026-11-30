---
name: docker-cicd
description: >-
  Containerizes applications with multi-stage Dockerfiles, Docker Compose, and GitHub Actions CI/CD pipelines.
  Use this skill when adding Docker support, local service orchestration, or automated CI/CD workflows.
---

# Docker & CI/CD Workflow

## Docker Standards

- Always add a `.dockerignore` excluding `.git`, `.env`, `node_modules`, `.venv`, `__pycache__`, and build caches.
- Use **multi-stage builds** with pinned base image tags (e.g., `node:22-alpine`, `python:3.12-slim`) to keep final images minimal.
- Run containers as a **non-root user** and define a `HEALTHCHECK` when exposing HTTP services.
- Never bake secrets or `.env` files into image layers; pass runtime variables via environment or Compose `env_file`.

## Docker Compose (`docker-compose.yml`)

- Include `healthcheck` conditions (`depends_on: condition: service_healthy`) for databases and caches so app containers start cleanly.
- Use named volumes for persistent database state.

## GitHub Actions (`.github/workflows/ci.yml`)

1. Run on `push` to `main` and on `pull_request`.
2. Execute separate fast gates: **lint**, **typecheck**, **unit/integration tests**, and **production/container build**.
3. Enable dependency caching (`actions/setup-node` / `actions/setup-python` / `astral-sh/setup-uv`).

## Verification

- Validate Compose syntax with `docker compose config` (when Docker is available).
- Run `docker build` locally if Docker daemon is running, or verify workflow YAML syntax and test commands.

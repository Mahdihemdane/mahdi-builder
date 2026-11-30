---
name: security-deploy
description: >-
  Audits application security (OWASP, auth, secrets, headers) and prepares production deployments to Vercel, Cloud Run, or Docker hosts.
  Use this skill when hardening an application, adding authentication, or preparing a project for production deployment.
---

# Security & Deployment Workflow

## Security Hardening Checklist

1. **Secrets & Environment**:
   - Verify no API keys, tokens, or passwords appear in source files or Git history; document all variables in `.env.example`.
   - Validate all required production env vars on startup (fail fast if missing).
2. **Input & Output Safety**:
   - Validate and sanitize all request bodies, query params, path params, and file uploads (size + MIME/extension allowlist).
   - Protect against SQL injection (parameterized queries), XSS (framework escaping, safe CSP headers), and SSRF (validate/allowlist outbound URLs).
3. **Auth, CORS & Rate Limiting**:
   - Restrict CORS `Allow-Origin` to explicit domains in production (never `*` with credentials).
   - Enforce authentication and authorization checks server-side on every protected route/action (never rely on client-side checks alone).
   - Add rate limiting on auth, AI generation, and public write endpoints.

## Deployment Targets

- **Next.js / Web**: Vercel (or Docker standalone output `output: 'standalone'`).
- **FastAPI / Python / ADK**: Google Cloud Run (stateless container, `PORT` env var, health endpoint `/health`) or Docker host behind HTTPS reverse proxy.
- **Verification**: Run production build locally, verify `/health` endpoint, run security audit (`npm audit` / `pip-audit` when available), and verify all tests pass after hardening edits.

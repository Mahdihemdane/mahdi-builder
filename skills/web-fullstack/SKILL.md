---
name: web-fullstack
description: >-
  Builds strictly typed Next.js, React, TypeScript, and Tailwind CSS full-stack web applications.
  Use this skill when creating or extending a web frontend, Next.js App Router app, or TypeScript full-stack project.
---

# Web Full-Stack Workflow (Next.js / React + TypeScript + Tailwind)

## Stack & Conventions

- **Framework**: Next.js (App Router) or Vite + React when SPA-only.
- **Language**: TypeScript with `"strict": true` and `"noUncheckedIndexedAccess": true` in `tsconfig.json`. Never use `any`.
- **Styling & UI**: Tailwind CSS + **shadcn/ui** components by default, responsive mobile-first layouts, and dark mode support.
- **Validation**: Validate API inputs, form payloads, and environment variables with `zod`.
- **Tests**: Vitest + React Testing Library for unit/component tests; Playwright for critical end-to-end flows when needed.

## Steps

1. **Inspect / Bootstrap**:
   - Check `package.json`, `tsconfig.json`, and existing lockfiles (`pnpm-lock.yaml`, `package-lock.json`).
   - Prefer `pnpm` when available or match the repository's existing package manager.
2. **Core Layers**:
   - `src/lib/env.ts`: Zod-validated environment configuration.
   - `src/lib/` or `src/services/`: Pure business logic and data access, decoupled from UI components.
   - `src/app/api/` or Server Actions: Validate inputs with Zod, return structured JSON errors, and handle HTTP status codes cleanly.
   - `src/components/`: Small, single-purpose components with explicit TypeScript prop interfaces.
3. **Verification**:
   - Run `npx tsc --noEmit` (or `pnpm typecheck`).
   - Run ESLint (`pnpm lint`).
   - Run tests (`pnpm test`).
   - Run production build (`pnpm build`).

---
name: mobile-desktop
description: >-
  Scaffolds and develops cross-platform mobile and desktop applications using Flutter, React Native (Expo), Electron, or Tauri.
  Use this skill when building iOS/Android mobile apps or Windows/macOS/Linux desktop apps.
---

# Mobile & Desktop Application Workflow

## Framework Selection

- **Mobile (iOS / Android)**:
  - **Flutter** (Dart): Strong UI consistency, null-safety, single codebase for mobile + desktop.
  - **React Native + Expo** (TypeScript `strict: true`): Best when sharing TypeScript logic with a web stack.
- **Desktop (Windows / macOS / Linux)**:
  - **Tauri** (TypeScript frontend + Rust backend): Lightweight binary, strict IPC command boundaries.
  - **Electron** (TypeScript): Mature Node.js ecosystem integration with `contextIsolation: true` and `sandbox: true` security defaults.

## Steps

1. **Architecture**:
   - Separate UI views/screens from state management and platform/IPC services.
   - For Electron, keep `nodeIntegration: false`, `contextIsolation: true`, and expose a minimal typed `preload` bridge.
   - For Tauri, validate all IPC command inputs and return typed `Result<T, E>` errors.
2. **Offline, Permissions & Config**:
   - Handle loading, empty, offline, and permission-denied states explicitly.
   - Store local preferences safely; never embed API secrets inside client/mobile bundles (proxy sensitive AI calls through a backend).
3. **Verification**:
   - **Flutter**: `flutter analyze` and `flutter test`.
   - **Expo / React Native / Electron**: `npx tsc --noEmit`, linter, unit tests, and bundle/build check.
   - **Tauri**: frontend typecheck/tests + `cargo check` / `cargo test`.

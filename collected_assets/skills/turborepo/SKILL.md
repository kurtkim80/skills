---
name: turborepo
description: Configure, optimize, and troubleshoot Turborepo JavaScript/TypeScript monorepos, including turbo.json task pipelines, caching, internal packages, filtering, and CI workflows. Use when setting up or debugging a Turborepo monorepo, turbo.json, --filter, --affected, or remote caching; do not trigger for single-package projects.
---

# Turborepo

Configure reliable, fast JavaScript/TypeScript monorepo pipelines with package-level tasks, strict dependency graphs, and accurate cache keys.

## Inspect First

Before modifying monorepo configuration, inspect:

- Root `package.json`, `turbo.json`, and workspace manifest (`pnpm-workspace.yaml` or `workspaces` in `package.json`)
- Installed `turbo` version (v2 uses `"tasks"` in `turbo.json`; v1 used `"pipeline"`)
- Apps and internal packages (`apps/*`, `packages/*`), package manager (`pnpm`, `npm`, `yarn`, `bun`), and CI workflows (`.github/workflows/*`)

## Core Principles & Workflow

1. **Package Tasks Over Root Tasks:** Define scripts (`build`, `lint`, `typecheck`, `test`, `dev`) inside each workspace package's `package.json`, register them in root `turbo.json`, and let root `package.json` delegate via `turbo run <task>`. Avoid root-level tasks unless the task truly has no package boundary.
2. **Use `turbo run` in Scripts & CI:** Prefer `turbo run build lint` in `package.json` scripts and CI pipelines so flags never collide with reserved subcommands.
3. **Model Dependencies Explicitly:**
   - `"dependsOn": ["^build"]` waits for upstream workspace dependencies to build first.
   - `"dependsOn": ["transit"]` enables parallel typechecking across packages while still invalidating downstream caches when an upstream dependency changes.
   - Set `"persistent": true` and `"cache": false` on `dev` / watch tasks.
4. **Keep Cache Hits Accurate:** Always declare `"outputs"` (e.g., `[".next/**", "!.next/cache/**", "dist/**"]`) and explicit `"env"` / `"globalEnv"` / `"passThroughEnv"` variables. Missing `env` entries cause stale cross-environment cache hits; overly broad `"inputs"` bust the cache unnecessarily.
5. **Target Changes in CI:** Use `--affected` for PR checks against base branch and `--filter=<pkg>...` for scoped deployments.

See [pipeline-and-caching.md](references/pipeline-and-caching.md) for `turbo.json` patterns, internal package strategies, and cache debugging commands.

## Verification Checklist

- [ ] `turbo run build --dry=json` or `--summarize` confirms expected task graph, inputs, and env vars
- [ ] Re-running `turbo run build lint typecheck` yields `FULL TURBO` cache hits when no inputs changed
- [ ] All internal package imports resolve cleanly (`exports` or JIT TypeScript setup matches app bundler)
- [ ] CI runs `--affected` or scoped `--filter` targets cleanly

## Reference

Adapted for this repository's standards with reference to official Turborepo documentation (`vercel/turborepo`).

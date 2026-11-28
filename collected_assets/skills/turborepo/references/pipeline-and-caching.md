# Turborepo Pipeline, Caching & Package Patterns

## 1. Standard `turbo.json` (Turborepo v2+)

```json
{
  "$schema": "https://turborepo.dev/schema.json",
  "ui": "tui",
  "globalDependencies": ["**/.env.*local"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "transit": {
      "dependsOn": ["^transit"]
    },
    "typecheck": {
      "dependsOn": ["transit"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

## 2. Internal Package Strategies

| Strategy               | When to Use                                                           | Setup                                                                                                                  |
| ---------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **JIT (Just-in-Time)** | Internal apps with compatible bundlers (Next.js, Vite)                | Export `.ts`/`.tsx` directly in `exports`; configure bundler `transpilePackages` if needed. Fastest DX, no build step. |
| **Compiled**           | Shared libraries, strict package isolation, or Node runtime consumers | Build with `tsc` / `tsup` / `tsdown` into `dist/`; `"dependsOn": ["^build"]` required.                                 |

## 3. Filtering & Debugging

```bash
# Run only packages changed compared to origin/main
turbo run lint typecheck test --affected

# Build a specific app and its workspace dependencies
turbo run build --filter=@repo/web...

# Inspect why a cache missed
turbo run build --summarize
```

Common cache-miss culprits:

- Unbounded `outputs` accidentally overlapping with `inputs`
- Missing `!` exclusion for `.next/cache/**`
- Dynamic values (`Date.now()`, git SHA) written into files tracked as inputs without `env` isolation
- Environment variables read in code without being listed in `tasks.<task>.env` or `globalEnv`

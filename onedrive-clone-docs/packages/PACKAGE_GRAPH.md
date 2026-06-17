# Package Graph & Workspace Configuration

## Dependency Graph

```
                          ┌─────────────────┐
                          │ @clouddrive/types │  (zero deps)
                          └────────┬────────┘
                                   │ all packages depend on this
              ┌────────────────────┼────────────────────┐
              │                    │                     │
    ┌─────────▼────────┐  ┌───────▼──────┐   ┌────────▼────────┐
    │@clouddrive/tokens│  │@clouddrive/  │   │@clouddrive/     │
    │  (CSS + TS only) │  │validations   │   │realtime         │
    └─────────┬────────┘  │(Zod schemas) │   │(WS event types) │
              │            └───────┬──────┘   └────────┬────────┘
    ┌─────────▼────────┐          │                    │
    │  @clouddrive/ui  │          │                    │
    │(React components)│          │                    │
    └─────────┬────────┘          │                    │
              │              ┌────▼──────────┐         │
              │              │@clouddrive/db │         │
              │              │(Drizzle ORM)  │         │
              │              └────┬──────────┘         │
              │              ┌────▼──────────┐         │
              │              │@clouddrive/   │         │
              │              │auth           │         │
              │              └────┬──────────┘         │
              │              ┌────▼──────────┐         │
              │              │@clouddrive/   │         │
              │              │storage        │         │
              │              └────┬──────────┘         │
              │              ┌────▼──────────┐         │
              │              │@clouddrive/   │         │
              │              │search         │         │
              │              └────┬──────────┘         │
              │                   │                    │
    ┌─────────▼───────────────────▼────────────────────▼────┐
    │                     apps/web                           │
    │              (React Router v7 SSR)                     │
    └────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────┐
    │                    apps/server                          │
    │          (Bun HTTP + WebSocket server)                  │
    │  deps: db, auth, storage, search, realtime, validations │
    └─────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────┐
    │                    apps/admin                           │
    │              (Admin React Router v7 app)                │
    │  deps: ui, tokens, validations, types                   │
    └─────────────────────────────────────────────────────────┘
```

---

## Root `package.json`

```json
{
  "name": "clouddrive",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "dev":          "turbo run dev --parallel",
    "build":        "turbo run build",
    "test":         "turbo run test",
    "lint":         "turbo run lint",
    "format":       "biome format --write .",
    "check":        "biome check --write .",
    "db:migrate":   "bun run --cwd packages/db migrate",
    "db:studio":    "bun run --cwd packages/db studio",
    "db:seed":      "bun run --cwd packages/db seed",
    "typecheck":    "turbo run typecheck",
    "clean":        "turbo run clean && rimraf node_modules"
  },
  "devDependencies": {
    "turbo":         "^2.5.0",
    "@biomejs/biome": "^2.0.0",
    "typescript":    "^5.7.0",
    "rimraf":        "^6.0.0"
  }
}
```

---

## `turbo.json`

```json
{
  "$schema": "https://turbo.build/schema.json",
  "ui": "tui",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs":    ["src/**", "package.json", "tsconfig.json", "vite.config.ts"],
      "outputs":   ["dist/**", ".react-router/**", "build/**"]
    },
    "dev": {
      "dependsOn": ["^build"],
      "persistent": true,
      "cache":      false
    },
    "test": {
      "dependsOn": ["^build"],
      "inputs":    ["src/**", "tests/**", "package.json"],
      "outputs":   ["coverage/**"]
    },
    "lint": {
      "inputs":  ["src/**", "package.json", "biome.json"],
      "outputs": []
    },
    "typecheck": {
      "dependsOn": ["^build"],
      "inputs":    ["src/**", "tsconfig.json"],
      "outputs":   []
    },
    "clean": {
      "cache": false
    },
    "migrate": {
      "cache": false
    }
  },
  "globalEnv": [
    "NODE_ENV",
    "PORT",
    "DATABASE_URL",
    "JWT_SECRET",
    "CACHE_DRIVER",
    "REDIS_URL",
    "STORAGE_ROOT",
    "GITHUB_CLIENT_ID",
    "GITHUB_CLIENT_SECRET",
    "GOOGLE_CLIENT_ID",
    "GOOGLE_CLIENT_SECRET"
  ]
}
```

---

## `bunfig.toml`

```toml
[install]
production = false
optional = true

[install.cache]
dir = ".bun-cache"
disable = false
disableManifest = false

[run]
bun = true

[test]
smol = false
```

---

## Root `biome.json`

```json
{
  "$schema": "https://biomejs.dev/schemas/2.0.0/schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "ignoreUnknown": false,
    "ignore": ["**/dist/**", "**/build/**", "**/.react-router/**", "**/node_modules/**"]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "warn",
        "noUnusedImports": "warn",
        "useExhaustiveDependencies": "warn"
      },
      "suspicious": {
        "noExplicitAny": "warn",
        "noConsole": "off"
      },
      "style": {
        "useConst": "error",
        "noParameterAssign": "error"
      }
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "trailingCommas": "all",
      "semicolons": "always"
    }
  },
  "overrides": [
    {
      "include": ["**/*.tsx"],
      "linter": {
        "rules": {
          "a11y": { "recommended": true }
        }
      }
    }
  ]
}
```

---

## Root `tsconfig.base.json`

```json
{
  "compilerOptions": {
    "target":              "ES2022",
    "module":              "ESNext",
    "moduleResolution":    "bundler",
    "lib":                 ["ES2022", "DOM", "DOM.Iterable"],
    "jsx":                 "react-jsx",
    "strict":              true,
    "exactOptionalPropertyTypes": true,
    "noUncheckedIndexedAccess":   true,
    "noImplicitOverride":         true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "resolveJsonModule":    true,
    "skipLibCheck":         true,
    "declaration":          true,
    "declarationMap":       true,
    "sourceMap":            true,
    "esModuleInterop":      true
  }
}
```

---

## Individual Package Configurations

### `packages/@clouddrive/types/package.json`

```json
{
  "name": "@clouddrive/types",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "exports": {
    ".": {
      "import": "./src/index.ts",
      "types":  "./src/index.ts"
    }
  },
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint":      "biome check src/"
  }
}
```

### `packages/@clouddrive/db/package.json`

```json
{
  "name": "@clouddrive/db",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "exports": {
    ".":          { "import": "./src/index.ts", "types": "./src/index.ts" },
    "./schema":   { "import": "./src/schema.ts", "types": "./src/schema.ts" },
    "./migrate":  { "import": "./src/migrate.ts", "types": "./src/migrate.ts" }
  },
  "dependencies": {
    "drizzle-orm":    "^0.40.0",
    "@clouddrive/types": "workspace:*"
  },
  "devDependencies": {
    "drizzle-kit": "^0.30.0",
    "better-sqlite3": "^11.0.0",
    "@types/better-sqlite3": "^7.6.0"
  },
  "scripts": {
    "migrate":   "drizzle-kit migrate",
    "generate":  "drizzle-kit generate",
    "studio":    "drizzle-kit studio",
    "seed":      "bun run src/seed.ts",
    "typecheck": "tsc --noEmit"
  }
}
```

### `packages/@clouddrive/ui/package.json`

```json
{
  "name": "@clouddrive/ui",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "exports": {
    ".":           { "import": "./src/index.ts", "types": "./src/index.ts" },
    "./button":    { "import": "./src/primitives/Button.tsx" },
    "./file-grid": { "import": "./src/file-grid/index.ts" },
    "./shell":     { "import": "./src/shell/index.ts" },
    "./modals":    { "import": "./src/modals/index.ts" }
  },
  "peerDependencies": {
    "react":     "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "dependencies": {
    "@clouddrive/tokens": "workspace:*",
    "@clouddrive/types":  "workspace:*",
    "clsx":               "^2.1.0",
    "tailwind-merge":     "^2.5.0",
    "@floating-ui/react": "^0.26.0",
    "focus-trap-react":   "^10.3.0",
    "framer-motion":      "^11.0.0"
  },
  "devDependencies": {
    "typescript": "^5.7.0",
    "react":      "^19.0.0",
    "react-dom":  "^19.0.0",
    "vite":       "^8.0.0",
    "vitest":     "^3.0.0"
  },
  "scripts": {
    "build":     "vite build",
    "dev":       "vite build --watch",
    "test":      "vitest run",
    "typecheck": "tsc --noEmit",
    "lint":      "biome check src/"
  }
}
```

### `apps/web/package.json`

```json
{
  "name": "@clouddrive/web",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev":       "react-router dev",
    "build":     "react-router build",
    "start":     "react-router-serve ./build/server/index.js",
    "typecheck": "react-router typegen && tsc --noEmit",
    "lint":      "biome check app/"
  },
  "dependencies": {
    "react":                   "^19.0.0",
    "react-dom":               "^19.0.0",
    "react-router":            "^7.0.0",
    "@react-router/node":      "^7.0.0",
    "@tanstack/react-query":   "^5.0.0",
    "zustand":                 "^5.0.0",
    "zod":                     "^4.0.0",
    "tus-js-client":           "^4.0.0",
    "@clouddrive/ui":          "workspace:*",
    "@clouddrive/tokens":      "workspace:*",
    "@clouddrive/validations": "workspace:*",
    "@clouddrive/realtime":    "workspace:*",
    "@clouddrive/types":       "workspace:*"
  },
  "devDependencies": {
    "@react-router/dev":    "^7.0.0",
    "vite":                 "^8.0.0",
    "@vitejs/plugin-react": "^4.0.0",
    "tailwindcss":          "^4.0.0",
    "@tailwindcss/vite":    "^4.0.0",
    "vitest":               "^3.0.0",
    "@playwright/test":     "^1.50.0",
    "typescript":           "^5.7.0"
  }
}
```

### `apps/server/package.json`

```json
{
  "name": "@clouddrive/server",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev":       "bun run --watch src/index.ts",
    "build":     "bun build src/index.ts --outdir dist --target bun --minify",
    "start":     "bun run dist/index.js",
    "typecheck": "tsc --noEmit",
    "lint":      "biome check src/"
  },
  "dependencies": {
    "oslo":                    "^2.0.0",
    "arctic":                  "^2.0.0",
    "sharp":                   "^0.33.0",
    "@orama/orama":            "^3.0.0",
    "@orama/plugin-data-persistence": "^3.0.0",
    "@clouddrive/db":          "workspace:*",
    "@clouddrive/auth":        "workspace:*",
    "@clouddrive/storage":     "workspace:*",
    "@clouddrive/search":      "workspace:*",
    "@clouddrive/realtime":    "workspace:*",
    "@clouddrive/validations": "workspace:*",
    "@clouddrive/types":       "workspace:*"
  },
  "devDependencies": {
    "bun-types":  "^1.0.0",
    "typescript": "^5.7.0",
    "vitest":     "^3.0.0"
  }
}
```

---

## `.env.example`

```env
# Server
NODE_ENV=development
PORT=3001
BASE_URL=http://localhost:5173

# Database
DATABASE_URL=C:\CloudDrive\data\db\clouddrive.db

# Storage
STORAGE_ROOT=C:\CloudDrive\data\storage
TEMP_DIR=C:\CloudDrive\data\temp

# Auth
JWT_SECRET=change-me-to-a-random-256-bit-secret
JWT_EXPIRES_IN=900
REFRESH_TOKEN_EXPIRES_IN=604800

# Cache
CACHE_DRIVER=memory
# CACHE_DRIVER=redis
# REDIS_URL=redis://localhost:6379

# OAuth (optional)
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Feature flags
ENABLE_THUMBNAILS=true
ENABLE_SEARCH_PERSISTENCE=true
MAX_UPLOAD_SIZE_MB=5120
DEFAULT_QUOTA_GB=5
MAX_VERSIONS_PER_FILE=10
TRASH_RETENTION_DAYS=30
```

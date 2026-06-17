# Phase 01 — Monorepo Foundation

**Duration:** 3–4 days  
**Goal:** Working Turborepo monorepo with all packages scaffolded, dev server running, hot reload confirmed.

---

## Checklist

### 1.1 — Bootstrap Turborepo + Bun Workspaces

```bash
# Create repo root
mkdir clouddrive && cd clouddrive
git init
bun init -y

# Create workspace directories
mkdir -p apps/{web,server,admin}
mkdir -p packages/{types,tokens,db,auth,storage,search,realtime,validations,ui,config}
```

Create `package.json` at root (see PACKAGE_GRAPH.md for full content).

Create `turbo.json` (see PACKAGE_GRAPH.md).

Create `bunfig.toml` (see PACKAGE_GRAPH.md).

Create `biome.json` (see PACKAGE_GRAPH.md).

Create `tsconfig.base.json` (see PACKAGE_GRAPH.md).

```bash
# Install root devDependencies
bun add -d turbo @biomejs/biome typescript rimraf
```

### 1.2 — Scaffold `@clouddrive/types`

```
packages/types/
├── src/
│   ├── dto.ts          # All DTOs (see API_SPEC.md)
│   ├── models.ts       # Domain types (Permission, FileType, etc.)
│   └── index.ts        # Re-exports
├── package.json
└── tsconfig.json
```

```json
// packages/types/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

Key types to define immediately:
```typescript
// src/models.ts
export type FileType = 'file' | 'folder'
export type Permission = 'owner' | 'edit' | 'view'
export type UploadStatus = 'pending' | 'uploading' | 'complete' | 'failed' | 'expired'
export type NotificationType = 'share.received' | 'file.commented' | 'quota.warning' | 'version.created'
export type ActivityAction =
  | 'file.created' | 'file.renamed' | 'file.moved' | 'file.deleted'
  | 'file.restored' | 'file.downloaded' | 'file.viewed'
  | 'share.created' | 'share.revoked'
  | 'version.created' | 'comment.added'

export type SortField = 'name' | 'updatedAt' | 'createdAt' | 'size' | 'type'
export type SortOrder = 'asc' | 'desc'
export type ViewMode = 'grid' | 'list' | 'tiles'
export type ThemeMode = 'light' | 'dark' | 'system'
```

### 1.3 — Scaffold `@clouddrive/tokens`

```
packages/tokens/
├── src/
│   ├── tokens.css          # Full @theme block (see DESIGN_TOKENS.md)
│   ├── mantine-compat.css  # Mantine variable aliases
│   └── index.ts            # TS token exports
├── package.json
└── tsconfig.json
```

### 1.4 — Scaffold `@clouddrive/validations`

```
packages/validations/
├── src/
│   ├── auth.ts        # login, register schemas
│   ├── files.ts       # create, rename, move, bulk schemas
│   ├── shares.ts      # share creation schemas
│   ├── search.ts      # search query schema
│   └── index.ts
├── package.json
└── tsconfig.json
```

```bash
cd packages/validations && bun add zod
```

### 1.5 — Scaffold `@clouddrive/realtime`

```
packages/realtime/
├── src/
│   ├── events.ts      # WsEvent + WsClientMessage union types
│   └── index.ts
├── package.json
└── tsconfig.json
```

### 1.6 — Scaffold `@clouddrive/db`

```
packages/db/
├── src/
│   ├── schema.ts      # Full Drizzle schema (see DATA_MODEL.md)
│   ├── client.ts      # Database connection singleton
│   ├── migrate.ts     # Migration runner
│   ├── seed.ts        # Dev seed data
│   └── index.ts
├── drizzle.config.ts
├── migrations/        # Generated migration files
├── package.json
└── tsconfig.json
```

```bash
cd packages/db
bun add drizzle-orm better-sqlite3
bun add -d drizzle-kit @types/better-sqlite3
```

```typescript
// packages/db/src/client.ts
import Database from 'better-sqlite3'
import { drizzle } from 'drizzle-orm/better-sqlite3'
import * as schema from './schema'

const DB_PATH = process.env.DATABASE_URL ?? 'clouddrive.db'

const sqlite = new Database(DB_PATH)

// Apply performance pragmas
sqlite.pragma('journal_mode = WAL')
sqlite.pragma('synchronous = NORMAL')
sqlite.pragma('temp_store = MEMORY')
sqlite.pragma('mmap_size = 268435456')
sqlite.pragma('cache_size = -64000')
sqlite.pragma('foreign_keys = ON')
sqlite.pragma('busy_timeout = 5000')

export const db = drizzle(sqlite, { schema })
export type DB = typeof db
```

```typescript
// packages/db/drizzle.config.ts
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  schema:    './src/schema.ts',
  out:       './migrations',
  dialect:   'sqlite',
  dbCredentials: {
    url: process.env.DATABASE_URL ?? 'clouddrive.db',
  },
  verbose: true,
  strict:  true,
})
```

Initial migration:
```bash
cd packages/db && bun run generate && bun run migrate
```

### 1.7 — Scaffold `@clouddrive/auth`

```
packages/auth/
├── src/
│   ├── jwt.ts         # sign/verify access + refresh tokens (oslo)
│   ├── password.ts    # hash/verify (oslo Argon2id)
│   ├── session.ts     # session CRUD
│   ├── permissions.ts # resolvePermission, assertPermission
│   └── index.ts
├── package.json
└── tsconfig.json
```

```bash
cd packages/auth && bun add oslo arctic
```

### 1.8 — Scaffold `@clouddrive/storage`

```
packages/storage/
├── src/
│   ├── interface.ts   # IStorageAdapter
│   ├── local.ts       # LocalStorageAdapter (Windows filesystem)
│   ├── paths.ts       # Path helpers + Windows safety
│   └── index.ts
├── package.json
└── tsconfig.json
```

```typescript
// src/interface.ts
export interface IStorageAdapter {
  write(key: string, data: ReadableStream | Uint8Array): Promise<void>
  read(key: string): Promise<ReadableStream>
  delete(key: string): Promise<void>
  exists(key: string): Promise<boolean>
  size(key: string): Promise<number>
}
```

```typescript
// src/paths.ts
const WINDOWS_RESERVED = /^(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(\..*)?$/i
const INVALID_CHARS = /[\\/:*?"<>|]/g

export function sanitizeFileName(name: string): string {
  const sanitized = name.replace(INVALID_CHARS, '_').trim()
  if (WINDOWS_RESERVED.test(sanitized)) return `_${sanitized}`
  if (sanitized.length > 255) return sanitized.slice(0, 255)
  return sanitized || 'unnamed'
}

export function assertSafePath(virtualPath: string): void {
  if (virtualPath.includes('..')) throw new Error('Path traversal detected')
  if (virtualPath.length > 32767) throw new Error('Path too long')
}
```

### 1.9 — Scaffold `@clouddrive/search`

```
packages/search/
├── src/
│   ├── index-manager.ts  # Orama index lifecycle
│   ├── indexer.ts        # insert/update/remove operations
│   ├── searcher.ts       # search() with filters
│   └── index.ts
├── package.json
└── tsconfig.json
```

```bash
cd packages/search && bun add @orama/orama @orama/plugin-data-persistence
```

### 1.10 — Scaffold `@clouddrive/ui`

Minimal stub for now — just the package structure:

```
packages/ui/
├── src/
│   ├── primitives/        # Button, Input, Badge, etc. (stubs)
│   ├── shell/             # AppShell stubs
│   └── index.ts
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### 1.11 — Bootstrap `apps/server`

```bash
cd apps/server
# package.json already defined in PACKAGE_GRAPH.md
bun install

# src/index.ts — minimal Bun.serve
```

```typescript
// apps/server/src/index.ts
import { router } from './router'

console.log(`CloudDrive Server starting on port ${process.env.PORT ?? 3001}`)

Bun.serve({
  port: Number(process.env.PORT ?? 3001),

  async fetch(req) {
    return router.handle(req)
  },

  error(err) {
    console.error('Server error:', err)
    return new Response('Internal Server Error', { status: 500 })
  },
})
```

### 1.12 — Bootstrap `apps/web`

```bash
cd apps/web
bun add react react-dom react-router @react-router/node
bun add -d @react-router/dev vite @vitejs/plugin-react tailwindcss @tailwindcss/vite typescript
```

```typescript
// apps/web/vite.config.ts
import { defineConfig } from 'vite'
import { reactRouter } from '@react-router/dev/vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tailwindcss(),
    reactRouter(),
  ],
  resolve: {
    alias: {
      '~': '/app',
    },
  },
})
```

```typescript
// apps/web/react-router.config.ts
import type { Config } from '@react-router/dev/config'

export default {
  ssr: true,
  appDirectory: 'app',
  buildDirectory: 'build',
  serverBuildFile: 'index.js',
} satisfies Config
```

```css
/* apps/web/app/styles/globals.css */
@import "@clouddrive/tokens/src/tokens.css";
@import "@clouddrive/tokens/src/mantine-compat.css";
@import "tailwindcss";
```

```tsx
// apps/web/app/root.tsx
import { Links, Meta, Outlet, Scripts, ScrollRestoration } from 'react-router'
import './styles/globals.css'

export default function Root() {
  return (
    <html lang="en" data-theme="light">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        <Outlet />
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  )
}
```

### 1.13 — Verify Dev Pipeline

```bash
# From repo root
bun install          # installs all workspaces
bun run dev          # starts all apps in parallel via turbo

# Expected:
# apps/web    → http://localhost:5173  (React Router dev server)
# apps/server → http://localhost:3001  (Bun HTTP server)
```

Confirm:
- [ ] `http://localhost:5173` renders a blank React page
- [ ] `http://localhost:3001/api/health` returns `200 { ok: true }`
- [ ] Editing any `src/` file triggers HMR without full restart
- [ ] `bun run typecheck` passes for all packages
- [ ] `bun run lint` passes for all packages

---

## Deliverables

- Fully structured monorepo with all packages + apps present
- All TypeScript configs set up and compiling
- Dev server running (web + server)
- Database schema generated and first migration applied
- `.env.example` documented and `.env.local` created
- `README.md` at repo root pointing to all docs

---

## Gotchas

**Bun + better-sqlite3:** Use `bun add better-sqlite3` — Bun bundles a compatible native binding. Alternatively use `bun:sqlite` (Bun's built-in) for slightly better performance:
```typescript
import { Database } from 'bun:sqlite'
import { drizzle } from 'drizzle-orm/bun-sqlite'
```

**Turbo + Bun workspaces:** Turborepo v2 detects Bun workspaces automatically. No extra config needed.

**React 19 + React Router v7:** Ensure `@react-router/dev` version matches `react-router` version exactly. Check release notes for the latest compatible pair.

**Windows path separators:** Set `STORAGE_ROOT` with forward slashes in `.env` — Node/Bun handles the conversion. Avoid hardcoded backslashes in source.

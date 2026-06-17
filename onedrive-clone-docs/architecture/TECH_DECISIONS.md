# Technology Decisions

## Stack Matrix

| Layer | Choice | Version | Rationale |
|-------|--------|---------|-----------|
| Runtime | Bun | 1.x | Native Windows support, fast SQLite, built-in HTTP server, compatible with most Node.js ecosystem |
| Monorepo | Turborepo | 2.x | Best-in-class caching, incremental builds, Bun workspace support |
| Frontend framework | React Router v7 | 7.x | SSR + SPA hybrid, file-based routing, server actions, Vite-native |
| UI runtime | React | 19 | Server Components (partial), concurrent features, use() hook |
| Build tool | Vite | 8.x | Native ESM, fast HMR, first-class RR7 integration |
| Validation | Zod | v4 | Full-stack type inference, v4 performance improvements, tree-shakable |
| State (server) | TanStack Query | 5.x | Loader hydration bridge, optimistic updates, stale-while-revalidate |
| State (client) | Zustand | 5.x | Minimal, no-boilerplate for UI-only state (selection, view mode) |
| UI components | Custom on Tailwind v4 | 4.x | Full control, aligned with Mantine's design language |
| CSS | Tailwind v4 | 4.x | CSS-first @theme tokens, OKLCH colors, 5× faster builds |
| ORM | Drizzle | 0.40+ | Type-safe, Bun SQLite compatible, schema-as-code |
| Database | SQLite (better-sqlite3 / Bun) | - | Windows-friendly, zero-config, sufficient for single-server scale |
| Auth | oslo + Arctic | - | Modern, framework-agnostic, good OAuth2 support |
| File upload | tus-js-client + server | 2.x | Resumable uploads, widely compatible |
| Thumbnails | sharp | - | Best-in-class image processing for Node/Bun |
| Search | Orama | 3.x | In-process full-text, no external service needed |
| Realtime | Bun WebSocket | native | No library needed; Bun's WS is production-grade |
| Lint/Format | Biome | 2.x | Single tool for lint + format, fast, no Prettier/ESLint split |
| Testing | Vitest + Playwright | - | Vitest for unit/integration, Playwright for E2E |

---

## Detailed Rationale

### Why React Router v7 over Next.js or TanStack Start?

- **RR7 framework mode** gives full SSR + file-based routing without Next.js vendor lock-in
- **Loader/action pattern** maps cleanly to OneDrive's data fetching model (folder listing is a server loader, file operations are actions)
- **Vite-native**: no custom webpack, faster dev loop
- **No app router complexity**: RSC support is opt-in, not forced
- TanStack Start was considered but is still maturing; RR7 has a stable 1.0 release

### Why Tailwind v4 over Mantine v9?

Mantine v9 is an excellent choice but brings trade-offs at scale:
- Mantine uses Emotion/CSS-in-JS internally (hydration cost, SSR quirks)
- Mantine components are opinionated — overriding deep styles requires CSS variable overrides or `__root` hacks
- Tailwind v4's `@theme` directive + CSS variables produces a system **architecturally equivalent** to Mantine's token system but with full ownership
- Bundle: Mantine core ~150KB gzipped; custom Tailwind components compile to exactly what's used

**Mantine compatibility layer:** The design system in `@clouddrive/tokens` mirrors Mantine's token naming (`--mantine-color-*`, `--mantine-spacing-*`, `--mantine-radius-*`) so components feel familiar and can be pattern-matched to Mantine docs.

### Why SQLite over PostgreSQL?

- Windows-only target: SQLite requires zero external service
- Bun has native `bun:sqlite` bindings (fastest possible)
- OneDrive clone at local/team scale: SQLite handles millions of file records easily with WAL mode
- Drizzle + SQLite supports the full schema needed (JSONB via TEXT, proper indexes)
- **Migration path**: Drizzle schema is PostgreSQL-compatible; switching requires only driver swap + dialect change

### Why Orama over PostgreSQL FTS / Meilisearch?

- In-process: no separate service, no network hop
- Excellent TypeScript types
- Supports fuzzy search, facets, filters — covers all OneDrive search UI requirements
- Persistent index via `@orama/plugin-data-persistence`
- For large deployments: Meilisearch is the drop-in upgrade path

### Why not Docker?

Per requirement: Windows-only, no Docker. All services run as Bun processes:
- `bun run dev` starts all apps via Turborepo
- SQLite is a file, not a service
- Orama is in-process
- Optional Redis: launched as a Windows service or with `wsl redis-server`

### Cache Switchability Design

```typescript
// Feature flag via environment
const driver = process.env.CACHE_DRIVER ?? 'memory'

export const cache: ICacheStore =
  driver === 'redis'
    ? new RedisCacheStore(process.env.REDIS_URL!)
    : new MemoryCacheStore()
```

The `ICacheStore` interface is intentionally minimal (get/set/del/invalidate). No Redis-specific features (pub/sub, sorted sets) are used in the critical path, so the swap is transparent.

---

## Rejected Alternatives

| Alternative | Reason Rejected |
|-------------|----------------|
| Next.js App Router | RSC complexity, heavy vendor lock-in, worse Turborepo DX |
| Remix | Essentially merged into RR7; prefer RR7 directly |
| TanStack Start | Still in beta, fewer community resources |
| Prisma | Slower than Drizzle, worse Bun compat, more magic |
| MikroORM | Overkill for this scale, complex setup |
| Mantine v9 | See above; design system ownership preferred |
| shadcn/ui | Good but Tailwind v4 compat still catching up at time of design |
| pnpm workspaces | Bun workspaces are faster and equivalent |
| esbuild-only | Vite 8 already uses Rolldown; no reason to bypass |
| Socket.io | Overkill; Bun native WS is sufficient |
| Fastify / Hono | Good choices but Bun's native HTTP is fast enough + simpler |
| Better-auth | Considered; oslo is lower-level, more flexible for custom flows |

---

## Windows-Specific Concerns

### Path Handling
```typescript
import { join, normalize } from 'node:path'

// Always normalize to OS path separator at storage layer
// But expose forward-slash paths in API (POSIX-style virtual paths)
export function toStoragePath(virtualPath: string): string {
  return join(STORAGE_ROOT, ...virtualPath.split('/').filter(Boolean))
}

export function toVirtualPath(storagePath: string): string {
  return storagePath.replace(STORAGE_ROOT, '').replace(/\\/g, '/')
}
```

### Long Path Support
Enable via registry or manifest: `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled = 1`

### File Watcher
Use `chokidar` or Bun's built-in `Bun.watch()` for sync-folder watching (future feature).

### Process Management (Production)
Use **WinSW** or **NSSM** to run Bun server as a Windows Service. No Docker, no WSL required for the main server.

---

## Dependency Graph (Simplified)

```
apps/web          → @clouddrive/ui, @clouddrive/tokens, @clouddrive/validations, @clouddrive/types, @clouddrive/realtime
apps/server       → @clouddrive/db, @clouddrive/auth, @clouddrive/storage, @clouddrive/search, @clouddrive/realtime, @clouddrive/validations, @clouddrive/types
apps/admin        → @clouddrive/ui, @clouddrive/tokens, @clouddrive/validations, @clouddrive/types

@clouddrive/ui         → @clouddrive/tokens
@clouddrive/db         → @clouddrive/types
@clouddrive/auth       → @clouddrive/db, @clouddrive/types
@clouddrive/storage    → @clouddrive/types
@clouddrive/search     → @clouddrive/types
@clouddrive/realtime   → @clouddrive/types
@clouddrive/validations → @clouddrive/types  (Zod schemas only — no DB deps!)
```

No circular dependencies. `@clouddrive/types` is the only zero-dependency leaf.

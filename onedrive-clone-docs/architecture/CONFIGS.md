# Configuration Files Reference

## apps/web — Full Vite + React Router v7 Config

### `apps/web/vite.config.ts`

```typescript
import { defineConfig, loadEnv } from 'vite'
import { reactRouter } from '@react-router/dev/vite'
import tailwindcss from '@tailwindcss/vite'
import { resolve } from 'node:path'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    plugins: [
      tailwindcss(),
      reactRouter(),
    ],

    resolve: {
      alias: {
        '~': resolve(__dirname, './app'),
      },
    },

    server: {
      port: 5173,
      proxy: {
        '/api': {
          target: `http://localhost:${env.SERVER_PORT ?? 3001}`,
          changeOrigin: true,
          ws: true,  // proxy WebSocket upgrades too
        },
        '/api/ws': {
          target: `ws://localhost:${env.SERVER_PORT ?? 3001}`,
          ws: true,
        },
      },
    },

    build: {
      rollupOptions: {
        output: {
          manualChunks: {
            'react-vendor':  ['react', 'react-dom'],
            'router-vendor': ['react-router'],
            'query-vendor':  ['@tanstack/react-query', 'zustand'],
            'motion-vendor': ['framer-motion'],
            'float-vendor':  ['@floating-ui/react'],
            'pdf-viewer':    ['react-pdf'],
            'tus-client':    ['tus-js-client'],
          },
        },
      },
      sourcemap: mode === 'development',
      minify: 'esbuild',
      target: 'es2022',
    },

    optimizeDeps: {
      include: [
        'react',
        'react-dom',
        'react-router',
        '@tanstack/react-query',
        'zustand',
        'framer-motion',
        '@floating-ui/react',
        'clsx',
        'tailwind-merge',
      ],
    },

    define: {
      __APP_VERSION__: JSON.stringify(process.env.npm_package_version),
    },
  }
})
```

### `apps/web/react-router.config.ts`

```typescript
import type { Config } from '@react-router/dev/config'

export default {
  ssr: true,
  appDirectory: 'app',
  buildDirectory: 'build',
  serverBuildFile: 'index.js',

  // Pre-render static routes (login, register, public share landing)
  async prerender() {
    return ['/auth/login', '/auth/register']
  },

  // Future flags (enable all for React Router v7)
  future: {
    unstable_optimizeDeps: true,
  },
} satisfies Config
```

### `apps/web/app/root.tsx` (Full)

```typescript
import {
  Links, Meta, Outlet, Scripts, ScrollRestoration,
  isRouteErrorResponse, useRouteError,
} from 'react-router'
import type { Route } from './+types/root'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { ToastStack } from '@clouddrive/ui'
import './styles/globals.css'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime:    30_000,
      gcTime:       5 * 60_000,
      retry:        (failureCount, error: any) => {
        if (error?.status === 401 || error?.status === 403) return false
        return failureCount < 2
      },
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: false,
    },
  },
})

export function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" data-theme="light">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <meta name="description" content="CloudDrive — Your files, everywhere" />
        <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
        <Meta />
        <Links />
      </head>
      <body className="antialiased bg-[--color-bg] text-[--color-text] font-[--font-sans]">
        {children}
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  )
}

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Outlet />
      <ToastStack />
      {import.meta.env.DEV && <ReactQueryDevtools position="bottom-right" />}
    </QueryClientProvider>
  )
}

export function ErrorBoundary() {
  const error = useRouteError()

  if (isRouteErrorResponse(error)) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="text-center">
          <h1 className="text-[--text-4xl] font-[--weight-bold] text-[--color-text]">
            {error.status}
          </h1>
          <p className="text-[--text-lg] text-[--color-text-2] mt-2">
            {error.statusText}
          </p>
        </div>
      </div>
    )
  }

  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="text-center">
        <h1 className="text-[--text-2xl] font-[--weight-semibold]">
          Something went wrong
        </h1>
        <p className="text-[--color-text-2] mt-2">
          {error instanceof Error ? error.message : 'Unknown error'}
        </p>
      </div>
    </div>
  )
}
```

---

## apps/web — Route File Structure (Complete)

```typescript
// app/routes/_layout.tsx  ← authenticated shell
// app/routes/_layout._index.tsx  ← Home page (/)

// app/routes/_layout.files.tsx         ← /files (root)
// app/routes/_layout.files.$path.tsx   ← /files/folderA/folderB (virtual path)

// app/routes/_layout.shared.tsx        ← /shared
// app/routes/_layout.shared-by-me.tsx  ← /shared/by-me

// app/routes/_layout.photos.tsx        ← /photos
// app/routes/_layout.favorites.tsx     ← /favorites
// app/routes/_layout.people.tsx        ← /people
// app/routes/_layout.trash.tsx         ← /trash
// app/routes/_layout.search.tsx        ← /search

// app/routes/_layout.settings.tsx           ← /settings
// app/routes/_layout.settings.profile.tsx   ← /settings/profile
// app/routes/_layout.settings.storage.tsx   ← /settings/storage
// app/routes/_layout.settings.sessions.tsx  ← /settings/sessions

// app/routes/preview.$fileId.tsx        ← /preview/:fileId (modal route)
// app/routes/share.$token.tsx           ← /share/:token (public)

// app/routes/auth.login.tsx             ← /auth/login
// app/routes/auth.register.tsx          ← /auth/register
// app/routes/auth.logout.tsx            ← /auth/logout
// app/routes/auth.callback.tsx          ← /auth/callback/:provider
```

---

## apps/server — Full Entry + Router

### `apps/server/src/index.ts`

```typescript
import { config } from './config'
import { initDb } from '@clouddrive/db'
import { initSearchIndex } from '@clouddrive/search'
import { hub } from './ws/hub'
import { wsDispatch } from './ws/handlers'
import { createRouter } from './router'
import { startJobs } from './jobs'
import { verifyAccessToken } from '@clouddrive/auth'

console.log(`[CloudDrive] Starting in ${config.NODE_ENV} mode...`)

// Initialize subsystems
await initDb(config.DATABASE_URL)
await initSearchIndex()
startJobs()

const router = createRouter()

const server = Bun.serve({
  port: config.PORT,
  hostname: '0.0.0.0',

  async fetch(req, server) {
    const url = new URL(req.url)

    // WebSocket upgrade
    if (url.pathname === '/api/ws') {
      const token = url.searchParams.get('token')
      if (!token) return new Response('Missing token', { status: 401 })

      try {
        const payload = await verifyAccessToken(token)
        const upgraded = server.upgrade(req, {
          data: {
            userId: payload.subject,
            connId: crypto.randomUUID(),
          },
        })
        return upgraded ? undefined : new Response('Upgrade failed', { status: 500 })
      } catch {
        return new Response('Invalid token', { status: 401 })
      }
    }

    // CORS preflight
    if (req.method === 'OPTIONS') {
      return new Response(null, {
        status: 204,
        headers: corsHeaders(req),
      })
    }

    try {
      const res = await router.handle(req)
      // Attach CORS headers to every response
      const headers = new Headers(res.headers)
      Object.entries(corsHeaders(req)).forEach(([k, v]) => headers.set(k, v))
      return new Response(res.body, { status: res.status, headers })
    } catch (err) {
      console.error('[CloudDrive] Unhandled error:', err)
      return new Response(
        JSON.stringify({ code: 'INTERNAL_ERROR', message: 'Internal server error' }),
        { status: 500, headers: { 'Content-Type': 'application/json' } },
      )
    }
  },

  websocket: {
    open(ws) {
      hub.register(ws.data.connId, ws, ws.data.userId)
      ws.send(JSON.stringify({ type: 'CONNECTED', userId: ws.data.userId }))
    },

    message(ws, raw) {
      try {
        const msg = JSON.parse(String(raw))
        wsDispatch(ws.data.connId, ws.data.userId, msg)
      } catch {
        ws.send(JSON.stringify({
          type: 'ERROR',
          code: 'INVALID_JSON',
          message: 'Could not parse message',
        }))
      }
    },

    close(ws, code, reason) {
      const rooms = hub.getConnectionRooms(ws.data.connId)
      for (const room of rooms) {
        if (room.startsWith('file:')) {
          hub.broadcast(room, {
            type: 'COLLABORATOR_LEAVE',
            fileId: room.slice(5),
            userId: ws.data.userId,
          }, ws.data.connId)
        }
      }
      hub.disconnect(ws.data.connId)
    },

    perMessageDeflate: true,
    idleTimeout: 120,
    maxPayloadLength: 64 * 1024, // 64KB max message
  },

  error(err) {
    console.error('[CloudDrive] Server error:', err)
    return new Response('Internal Server Error', { status: 500 })
  },
})

console.log(`[CloudDrive] Server running on http://localhost:${config.PORT}`)
console.log(`[CloudDrive] WebSocket available at ws://localhost:${config.PORT}/api/ws`)

function corsHeaders(req: Request) {
  const origin = req.headers.get('Origin') ?? ''
  const allowed = config.NODE_ENV === 'development'
    ? origin
    : config.ALLOWED_ORIGIN ?? origin

  return {
    'Access-Control-Allow-Origin':      allowed,
    'Access-Control-Allow-Methods':     'GET, POST, PUT, PATCH, DELETE, OPTIONS',
    'Access-Control-Allow-Headers':     'Content-Type, Authorization, Upload-Length, Upload-Offset, Upload-Metadata, Tus-Resumable',
    'Access-Control-Allow-Credentials': 'true',
    'Access-Control-Expose-Headers':    'Upload-Offset, Location, Tus-Resumable',
  }
}
```

### `apps/server/src/router.ts`

```typescript
import type { Handler, AppContext } from './types'
import { authMiddleware } from './middleware/auth'
import { rateLimitMiddleware } from './middleware/rateLimit'

// Route definitions imported from route files
import * as authRoutes from './routes/auth'
import * as fileRoutes from './routes/files'
import * as uploadRoutes from './routes/upload'
import * as shareRoutes from './routes/share'
import * as searchRoutes from './routes/search'
import * as thumbnailRoutes from './routes/thumbnails'
import * as notificationRoutes from './routes/notifications'
import * as userRoutes from './routes/users'

interface RouteDefinition {
  method:      string
  pattern:     string
  handler:     Handler
  requireAuth: boolean
}

const routes: RouteDefinition[] = [
  // Health
  { method: 'GET',    pattern: '/api/health',                   handler: healthHandler,                             requireAuth: false },

  // Auth
  { method: 'POST',   pattern: '/api/auth/register',            handler: authRoutes.register,                      requireAuth: false },
  { method: 'POST',   pattern: '/api/auth/login',               handler: authRoutes.login,                         requireAuth: false },
  { method: 'POST',   pattern: '/api/auth/logout',              handler: authRoutes.logout,                        requireAuth: true  },
  { method: 'POST',   pattern: '/api/auth/refresh',             handler: authRoutes.refresh,                       requireAuth: false },
  { method: 'GET',    pattern: '/api/auth/me',                  handler: authRoutes.me,                            requireAuth: true  },
  { method: 'GET',    pattern: '/api/auth/login/:provider',     handler: authRoutes.oauthLogin,                    requireAuth: false },
  { method: 'GET',    pattern: '/api/auth/callback/:provider',  handler: authRoutes.oauthCallback,                 requireAuth: false },

  // Files
  { method: 'GET',    pattern: '/api/files/recent',             handler: fileRoutes.listRecent,                    requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/favorites',          handler: fileRoutes.listFavorites,                 requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/trash',              handler: fileRoutes.listTrash,                     requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/:id/breadcrumbs',    handler: fileRoutes.getBreadcrumbs,                requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/:id/activity',       handler: fileRoutes.getActivity,                   requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/:id/versions',       handler: fileRoutes.getVersions,                   requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/:id/download',       handler: fileRoutes.download,                      requireAuth: true  },
  { method: 'GET',    pattern: '/api/files/:id',                handler: fileRoutes.getOne,                        requireAuth: true  },
  { method: 'GET',    pattern: '/api/files',                    handler: fileRoutes.list,                          requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/bulk/download',      handler: fileRoutes.bulkDownload,                  requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/bulk/delete',        handler: fileRoutes.bulkDelete,                    requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/bulk/move',          handler: fileRoutes.bulkMove,                      requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/bulk/restore',       handler: fileRoutes.bulkRestore,                   requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/:id/restore',        handler: fileRoutes.restore,                       requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/:id/move',           handler: fileRoutes.move,                          requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/:id/copy',           handler: fileRoutes.copy,                          requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/:id/favorite',       handler: fileRoutes.favorite,                      requireAuth: true  },
  { method: 'DELETE', pattern: '/api/files/:id/favorite',       handler: fileRoutes.unfavorite,                    requireAuth: true  },
  { method: 'POST',   pattern: '/api/files',                    handler: fileRoutes.create,                        requireAuth: true  },
  { method: 'PATCH',  pattern: '/api/files/:id',                handler: fileRoutes.update,                        requireAuth: true  },
  { method: 'DELETE', pattern: '/api/files/:id/permanent',      handler: fileRoutes.deletePermanent,               requireAuth: true  },
  { method: 'DELETE', pattern: '/api/files/:id',                handler: fileRoutes.trash,                         requireAuth: true  },

  // Upload (tus)
  { method: 'POST',   pattern: '/api/upload',                   handler: uploadRoutes.create,                      requireAuth: true  },
  { method: 'PATCH',  pattern: '/api/upload/:id',               handler: uploadRoutes.patch,                       requireAuth: true  },
  { method: 'HEAD',   pattern: '/api/upload/:id',               handler: uploadRoutes.head,                        requireAuth: true  },
  { method: 'DELETE', pattern: '/api/upload/:id',               handler: uploadRoutes.cancel,                      requireAuth: true  },

  // Shares
  { method: 'GET',    pattern: '/api/share/:token',             handler: shareRoutes.resolvePublic,                requireAuth: false },
  { method: 'POST',   pattern: '/api/share/:token/verify',      handler: shareRoutes.verifyPassword,               requireAuth: false },
  { method: 'GET',    pattern: '/api/files/:id/shares',         handler: shareRoutes.list,                         requireAuth: true  },
  { method: 'POST',   pattern: '/api/files/:id/shares',         handler: shareRoutes.create,                       requireAuth: true  },
  { method: 'PATCH',  pattern: '/api/files/:id/shares/:grantId', handler: shareRoutes.update,                      requireAuth: true  },
  { method: 'DELETE', pattern: '/api/files/:id/shares/:grantId', handler: shareRoutes.remove,                      requireAuth: true  },

  // Search
  { method: 'GET',    pattern: '/api/search',                   handler: searchRoutes.search,                      requireAuth: true  },
  { method: 'GET',    pattern: '/api/search/recent',            handler: searchRoutes.recent,                      requireAuth: true  },
  { method: 'DELETE', pattern: '/api/search/recent',            handler: searchRoutes.clearRecent,                 requireAuth: true  },

  // Thumbnails
  { method: 'GET',    pattern: '/api/thumbnails/:fileId',       handler: thumbnailRoutes.serve,                    requireAuth: true  },

  // Notifications
  { method: 'GET',    pattern: '/api/notifications',            handler: notificationRoutes.list,                  requireAuth: true  },
  { method: 'POST',   pattern: '/api/notifications/read-all',   handler: notificationRoutes.readAll,               requireAuth: true  },
  { method: 'PATCH',  pattern: '/api/notifications/:id/read',   handler: notificationRoutes.markRead,              requireAuth: true  },
  { method: 'DELETE', pattern: '/api/notifications/:id',        handler: notificationRoutes.remove,                requireAuth: true  },

  // Users
  { method: 'GET',    pattern: '/api/users/me',                 handler: userRoutes.getMe,                         requireAuth: true  },
  { method: 'PATCH',  pattern: '/api/users/me',                 handler: userRoutes.updateMe,                      requireAuth: true  },
  { method: 'GET',    pattern: '/api/users/me/quota',           handler: userRoutes.getQuota,                      requireAuth: true  },
  { method: 'GET',    pattern: '/api/users/me/sessions',        handler: userRoutes.listSessions,                  requireAuth: true  },
  { method: 'DELETE', pattern: '/api/users/me/sessions/:id',    handler: userRoutes.revokeSession,                 requireAuth: true  },
]

export function createRouter() {
  return {
    async handle(req: Request): Promise<Response> {
      const url = new URL(req.url)
      const ctx: AppContext = { params: {}, user: null as any }

      for (const route of routes) {
        if (route.method !== req.method) continue
        const params = matchPattern(route.pattern, url.pathname)
        if (params === null) continue

        ctx.params = params

        if (route.requireAuth) {
          const authResult = await authMiddleware(req, ctx)
          if (authResult) return authResult  // returns 401 if failed
        }

        const rlResult = await rateLimitMiddleware(req, ctx)
        if (rlResult) return rlResult

        return route.handler(req, ctx)
      }

      return new Response(
        JSON.stringify({ code: 'NOT_FOUND', message: 'Route not found' }),
        { status: 404, headers: { 'Content-Type': 'application/json' } },
      )
    },
  }
}

function matchPattern(
  pattern: string,
  pathname: string,
): Record<string, string> | null {
  const patternParts = pattern.split('/')
  const pathParts = pathname.split('/')

  if (patternParts.length !== pathParts.length) return null

  const params: Record<string, string> = {}
  for (let i = 0; i < patternParts.length; i++) {
    const pp = patternParts[i]!
    const cp = pathParts[i]!
    if (pp.startsWith(':')) {
      params[pp.slice(1)] = decodeURIComponent(cp)
    } else if (pp !== cp) {
      return null
    }
  }
  return params
}

async function healthHandler(_req: Request, _ctx: AppContext): Promise<Response> {
  return new Response(
    JSON.stringify({ ok: true, ts: Date.now(), version: process.env.npm_package_version }),
    { headers: { 'Content-Type': 'application/json' } },
  )
}
```

---

## packages/@clouddrive/ui — Vite Config

### `packages/ui/vite.config.ts`

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { resolve } from 'node:path'

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      name: 'CloudDriveUI',
      formats: ['es'],
      fileName: 'index',
    },
    rollupOptions: {
      external: ['react', 'react-dom', 'react/jsx-runtime'],
      output: {
        preserveModules: true,
        preserveModulesRoot: 'src',
        entryFileNames: '[name].js',
      },
    },
    sourcemap: true,
    minify: false,  // consumers handle minification
  },
})
```

---

## packages/@clouddrive/db — Drizzle Config

### `packages/db/drizzle.config.ts`

```typescript
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  schema:  './src/schema.ts',
  out:     './migrations',
  dialect: 'sqlite',
  dbCredentials: {
    url: process.env.DATABASE_URL ?? './dev.db',
  },
  verbose: true,
  strict:  true,
  breakpoints: true,
})
```

---

## Shared tsconfig per app

### `apps/web/tsconfig.json`

```json
{
  "extends": "../../tsconfig.base.json",
  "include": ["app", "vite.config.ts", "react-router.config.ts"],
  "compilerOptions": {
    "lib":         ["ES2022", "DOM", "DOM.Iterable"],
    "types":       ["vite/client"],
    "jsx":         "react-jsx",
    "baseUrl":     ".",
    "paths": {
      "~/*":       ["./app/*"],
      "@clouddrive/ui":          ["../../packages/ui/src"],
      "@clouddrive/tokens":      ["../../packages/tokens/src"],
      "@clouddrive/types":       ["../../packages/types/src"],
      "@clouddrive/validations": ["../../packages/validations/src"],
      "@clouddrive/realtime":    ["../../packages/realtime/src"]
    }
  }
}
```

### `apps/server/tsconfig.json`

```json
{
  "extends": "../../tsconfig.base.json",
  "include": ["src"],
  "compilerOptions": {
    "lib":    ["ES2022"],
    "types":  ["bun-types"],
    "target": "ES2022",
    "paths": {
      "@clouddrive/db":          ["../../packages/db/src"],
      "@clouddrive/auth":        ["../../packages/auth/src"],
      "@clouddrive/storage":     ["../../packages/storage/src"],
      "@clouddrive/search":      ["../../packages/search/src"],
      "@clouddrive/realtime":    ["../../packages/realtime/src"],
      "@clouddrive/validations": ["../../packages/validations/src"],
      "@clouddrive/types":       ["../../packages/types/src"]
    }
  }
}
```

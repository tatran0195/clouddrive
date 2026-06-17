# Testing Strategy & Background Jobs

## Testing Stack

| Layer | Tool | Scope |
|-------|------|-------|
| Unit | Vitest | Utilities, stores, service logic, Zod schemas |
| Integration | Vitest + Bun SQLite | Service layer against real in-memory DB |
| Component | Vitest + @testing-library/react | UI components |
| E2E | Playwright | Full user flows in browser |

---

## Vitest Configuration

### `vitest.workspace.ts` (root)

```typescript
import { defineWorkspace } from 'vitest/config'

export default defineWorkspace([
  // Server-side (Node/Bun environment)
  {
    extends: './apps/server/vitest.config.ts',
    test: {
      name:        'server',
      environment: 'node',
      include:     ['apps/server/src/**/*.test.ts'],
    },
  },
  // UI packages (jsdom environment)
  {
    extends: './packages/ui/vitest.config.ts',
    test: {
      name:        'ui',
      environment: 'jsdom',
      include:     ['packages/ui/src/**/*.test.tsx'],
      setupFiles:  ['packages/ui/src/__tests__/setup.ts'],
    },
  },
  // Web app
  {
    test: {
      name:        'web',
      environment: 'jsdom',
      include:     ['apps/web/app/**/*.test.{ts,tsx}'],
      setupFiles:  ['apps/web/app/__tests__/setup.ts'],
    },
  },
  // Package unit tests
  {
    test: {
      name:    'packages',
      include: ['packages/*/src/**/*.test.ts'],
    },
  },
])
```

### `apps/server/vitest.config.ts`

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals:     true,
    environment: 'node',
    coverage: {
      provider:   'v8',
      reporter:   ['text', 'lcov'],
      include:    ['src/**/*.ts'],
      exclude:    ['src/**/*.test.ts', 'src/index.ts'],
      thresholds: { lines: 70, functions: 70, branches: 60 },
    },
  },
})
```

---

## Test Patterns

### Service Unit Test (with in-memory SQLite)

```typescript
// apps/server/src/services/__tests__/FileService.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest'
import Database from 'better-sqlite3'
import { drizzle } from 'drizzle-orm/better-sqlite3'
import { migrate } from 'drizzle-orm/better-sqlite3/migrator'
import { FileService } from '../FileService'
import { users, fileNodes } from '@clouddrive/db/schema'
import { generateULID } from '../../lib/ulid'

describe('FileService', () => {
  let db: ReturnType<typeof drizzle>
  let service: FileService

  const TEST_USER_ID = generateULID()

  beforeEach(async () => {
    // In-memory SQLite for each test
    const sqlite = new Database(':memory:')
    db = drizzle(sqlite)
    await migrate(db, { migrationsFolder: '../../../packages/db/migrations' })

    // Insert test user
    await db.insert(users).values({
      id:           TEST_USER_ID,
      email:        'test@example.com',
      displayName:  'Test User',
      storageQuota: 5 * 1024 * 1024 * 1024,
      storageUsed:  0,
    })

    service = new FileService(db)
  })

  describe('createFolder', () => {
    it('creates a root folder', async () => {
      const folder = await service.createFolder({
        parentId: null,
        name:     'Documents',
        ownerId:  TEST_USER_ID,
      })
      expect(folder.name).toBe('Documents')
      expect(folder.type).toBe('folder')
      expect(folder.parentId).toBeNull()
    })

    it('rejects folders with invalid characters', async () => {
      await expect(service.createFolder({
        parentId: null,
        name:     'Bad/Name',
        ownerId:  TEST_USER_ID,
      })).rejects.toThrow()
    })

    it('rejects Windows reserved names', async () => {
      await expect(service.createFolder({
        parentId: null,
        name:     'CON',
        ownerId:  TEST_USER_ID,
      })).rejects.toThrow()
    })

    it('creates nested folders', async () => {
      const parent = await service.createFolder({ parentId: null, name: 'Parent', ownerId: TEST_USER_ID })
      const child  = await service.createFolder({ parentId: parent.id, name: 'Child', ownerId: TEST_USER_ID })

      expect(child.parentId).toBe(parent.id)

      // Parent's childCount should be updated
      const updated = await db.select().from(fileNodes)
        .where(eq(fileNodes.id, parent.id)).get()
      expect(updated?.childCount).toBe(1)
    })
  })

  describe('moveNode', () => {
    it('moves a file between folders', async () => {
      const src  = await service.createFolder({ parentId: null, name: 'Source', ownerId: TEST_USER_ID })
      const dest = await service.createFolder({ parentId: null, name: 'Dest', ownerId: TEST_USER_ID })

      // Insert a file directly
      await db.insert(fileNodes).values({
        id: generateULID(), ownerId: TEST_USER_ID,
        parentId: src.id, name: 'file.txt', type: 'file', size: 100,
      })

      const file = (await service.listChildren({ parentId: src.id, ownerId: TEST_USER_ID })).items[0]!

      await service.moveNode(file.id, dest.id, TEST_USER_ID)

      const srcAfter  = await db.select().from(fileNodes).where(eq(fileNodes.id, src.id)).get()
      const destAfter = await db.select().from(fileNodes).where(eq(fileNodes.id, dest.id)).get()

      expect(srcAfter?.childCount).toBe(0)
      expect(destAfter?.childCount).toBe(1)
    })
  })

  describe('trashNode / restoreNode', () => {
    it('trashes and restores a file', async () => {
      await db.insert(fileNodes).values({
        id: 'file-1', ownerId: TEST_USER_ID,
        parentId: null, name: 'test.pdf', type: 'file', size: 500,
      })

      await service.trashNode('file-1', TEST_USER_ID)
      const trashed = await db.select().from(fileNodes).where(eq(fileNodes.id, 'file-1')).get()
      expect(trashed?.isTrashed).toBe(true)
      expect(trashed?.trashedAt).toBeDefined()

      await service.restoreNode('file-1', TEST_USER_ID)
      const restored = await db.select().from(fileNodes).where(eq(fileNodes.id, 'file-1')).get()
      expect(restored?.isTrashed).toBe(false)
      expect(restored?.trashedAt).toBeNull()
    })
  })

  describe('getBreadcrumbs', () => {
    it('returns correct path for nested folder', async () => {
      const a = await service.createFolder({ parentId: null, name: 'A', ownerId: TEST_USER_ID })
      const b = await service.createFolder({ parentId: a.id, name: 'B', ownerId: TEST_USER_ID })
      const c = await service.createFolder({ parentId: b.id, name: 'C', ownerId: TEST_USER_ID })

      const crumbs = await service.getBreadcrumbs(c.id, TEST_USER_ID)
      expect(crumbs.map(x => x.name)).toEqual(['A', 'B', 'C'])
    })
  })
})
```

### Zod Schema Tests

```typescript
// packages/validations/src/__tests__/files.test.ts
import { describe, it, expect } from 'vitest'
import { createFolderSchema, renameSchema } from '../files'

describe('createFolderSchema', () => {
  it('accepts valid folder name', () => {
    const result = createFolderSchema.safeParse({ parentId: null, name: 'My Folder' })
    expect(result.success).toBe(true)
  })

  it('rejects empty name', () => {
    const result = createFolderSchema.safeParse({ parentId: null, name: '' })
    expect(result.success).toBe(false)
  })

  it('rejects Windows forbidden characters', () => {
    for (const char of ['\\', '/', ':', '*', '?', '"', '<', '>', '|']) {
      const result = createFolderSchema.safeParse({ parentId: null, name: `bad${char}name` })
      expect(result.success).toBe(false)
    }
  })

  it('rejects name longer than 255 chars', () => {
    const result = createFolderSchema.safeParse({ parentId: null, name: 'a'.repeat(256) })
    expect(result.success).toBe(false)
  })
})
```

### Component Test

```typescript
// packages/ui/src/__tests__/FileCard.test.tsx
import { describe, it, expect, vi } from 'vitest'
import { render, screen, fireEvent } from '@testing-library/react'
import { FileCard } from '../file-grid/FileCard'
import type { FileNodeDto } from '@clouddrive/types'

const mockFile: FileNodeDto = {
  id: 'file-1',
  name: 'report.pdf',
  type: 'file',
  mimeType: 'application/pdf',
  size: 2_400_000,
  extension: 'pdf',
  parentId: 'folder-1',
  color: null,
  childCount: 0,
  isFavorited: false,
  isTrashed: false,
  isOffline: false,
  versionCount: 1,
  currentVersionId: null,
  thumbnailUrl: null,
  sharedWith: [],
  isShared: false,
  permission: 'owner',
  createdAt: new Date().toISOString(),
  updatedAt: new Date().toISOString(),
  lastOpenedAt: null,
}

describe('FileCard', () => {
  it('renders filename', () => {
    render(<FileCard file={mockFile} isSelected={false} onSelect={vi.fn()} onClick={vi.fn()} onContextMenu={vi.fn()} />)
    expect(screen.getByText('report.pdf')).toBeDefined()
  })

  it('shows file size', () => {
    render(<FileCard file={mockFile} isSelected={false} onSelect={vi.fn()} onClick={vi.fn()} onContextMenu={vi.fn()} />)
    expect(screen.getByText(/2\.3 MB/i)).toBeDefined()
  })

  it('calls onSelect when checkbox clicked', () => {
    const onSelect = vi.fn()
    render(<FileCard file={mockFile} isSelected={false} onSelect={onSelect} onClick={vi.fn()} onContextMenu={vi.fn()} />)
    // Checkbox is hidden by default, visible on hover — simulate hover + click
    fireEvent.mouseEnter(screen.getByRole('article'))
    fireEvent.click(screen.getByRole('checkbox'))
    expect(onSelect).toHaveBeenCalledWith('file-1')
  })
})
```

---

## Playwright E2E Config

### `playwright.config.ts` (root)

```typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir:     './tests/e2e',
  fullyParallel: true,
  forbidOnly:  !!process.env.CI,
  retries:     process.env.CI ? 2 : 0,
  workers:     process.env.CI ? 1 : undefined,
  reporter:    'html',

  use: {
    baseURL:    'http://localhost:5173',
    trace:      'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],

  webServer: [
    {
      command:  'bun run --cwd apps/server dev',
      url:      'http://localhost:3001/api/health',
      timeout:  15_000,
      reuseExistingServer: !process.env.CI,
    },
    {
      command:  'bun run --cwd apps/web dev',
      url:      'http://localhost:5173',
      timeout:  30_000,
      reuseExistingServer: !process.env.CI,
    },
  ],
})
```

### E2E Test Helpers

```typescript
// tests/e2e/helpers.ts
import type { Page } from '@playwright/test'

export async function loginAs(page: Page, email: string, password = 'password123') {
  await page.goto('/auth/login')
  await page.fill('[name=email]', email)
  await page.fill('[name=password]', password)
  await page.click('button[type=submit]')
  await page.waitForURL('/')
}

export async function createFolder(page: Page, name: string) {
  await page.click('[data-testid=new-button]')
  await page.click('[data-testid=new-folder-option]')
  await page.fill('[data-testid=folder-name-input]', name)
  await page.click('[data-testid=confirm-create]')
  await page.waitForSelector(`[data-testid=file-card][data-name="${name}"]`)
}

export async function uploadFile(page: Page, filePath: string) {
  const [fileChooser] = await Promise.all([
    page.waitForEvent('filechooser'),
    page.click('[data-testid=upload-button]'),
  ])
  await fileChooser.setFiles(filePath)
  // Wait for upload complete in queue
  await page.waitForSelector('[data-testid=upload-complete]', { timeout: 30_000 })
}
```

---

## Background Jobs

```typescript
// apps/server/src/jobs/index.ts

export function startJobs() {
  // Cleanup expired upload sessions — every hour
  setInterval(cleanupExpiredUploads, 60 * 60 * 1000)

  // Auto-purge trash items older than TRASH_RETENTION_DAYS — daily at midnight
  scheduleDaily(purgeOldTrash)

  // Persist Orama search index to disk — every 5 minutes
  setInterval(persistSearchIndex, 5 * 60 * 1000)

  // Cleanup orphaned storage files (files in storage with no DB record) — weekly
  scheduleWeekly(cleanupOrphanedStorage)

  console.log('[Jobs] Background jobs started')
}

function scheduleDaily(fn: () => Promise<void>) {
  const runAtMidnight = () => {
    const now = new Date()
    const midnight = new Date(now)
    midnight.setDate(midnight.getDate() + 1)
    midnight.setHours(0, 0, 0, 0)
    const delay = midnight.getTime() - now.getTime()
    setTimeout(async () => {
      await fn().catch(console.error)
      runAtMidnight()  // reschedule
    }, delay)
  }
  runAtMidnight()
}

function scheduleWeekly(fn: () => Promise<void>) {
  setInterval(() => fn().catch(console.error), 7 * 24 * 60 * 60 * 1000)
}

async function cleanupExpiredUploads() {
  const expired = await db.select().from(uploadSessions)
    .where(and(
      lt(uploadSessions.expiresAt, new Date()),
      eq(uploadSessions.status, 'uploading'),
    )).all()

  let cleaned = 0
  for (const session of expired) {
    try {
      await fs.rm(session.tempPath, { recursive: true, force: true })
      await db.update(uploadSessions)
        .set({ status: 'expired' })
        .where(eq(uploadSessions.id, session.id))
      cleaned++
    } catch (err) {
      console.error(`[Jobs] Failed to cleanup upload ${session.id}:`, err)
    }
  }
  if (cleaned > 0) console.log(`[Jobs] Cleaned up ${cleaned} expired upload sessions`)
}

async function purgeOldTrash() {
  const retentionDays = Number(process.env.TRASH_RETENTION_DAYS ?? 30)
  const cutoff = new Date(Date.now() - retentionDays * 24 * 60 * 60 * 1000)

  const stale = await db.select().from(fileNodes)
    .where(and(
      eq(fileNodes.isTrashed, true),
      lt(fileNodes.trashedAt, cutoff),
    )).all()

  let purged = 0
  for (const node of stale) {
    try {
      if (node.type === 'file' && node.storageKey) {
        await storageAdapter.delete(node.storageKey)
      }
      await db.delete(fileNodes).where(eq(fileNodes.id, node.id))
      purged++
    } catch (err) {
      console.error(`[Jobs] Failed to purge node ${node.id}:`, err)
    }
  }
  if (purged > 0) console.log(`[Jobs] Auto-purged ${purged} items from trash`)
}

async function persistSearchIndex() {
  try {
    await searchService.persist()
  } catch (err) {
    console.error('[Jobs] Failed to persist search index:', err)
  }
}

async function cleanupOrphanedStorage() {
  // List all files in storage root
  // Compare against DB storageKey values
  // Delete any storage files not referenced in DB
  const storageDir = path.join(config.STORAGE_ROOT)

  const walk = async (dir: string): Promise<string[]> => {
    const entries = await fs.readdir(dir, { withFileTypes: true })
    const files: string[] = []
    for (const entry of entries) {
      const full = path.join(dir, entry.name)
      if (entry.isDirectory()) files.push(...await walk(full))
      else files.push(full)
    }
    return files
  }

  const storageFiles = (await walk(storageDir))
    .filter(f => !f.includes('thumbs'))  // skip thumbnails folder
    .map(f => path.relative(storageDir, f).replace(/\\/g, '/'))

  // Batch check DB
  const BATCH = 500
  let orphaned = 0
  for (let i = 0; i < storageFiles.length; i += BATCH) {
    const batch = storageFiles.slice(i, i + BATCH)
    const dbKeys = new Set(
      (await db.select({ key: fileNodes.storageKey }).from(fileNodes)
        .where(inArray(fileNodes.storageKey, batch)).all())
      .map(r => r.key)
    )
    for (const key of batch) {
      if (!dbKeys.has(key)) {
        await fs.rm(path.join(storageDir, key), { force: true }).catch(() => {})
        orphaned++
      }
    }
  }
  if (orphaned > 0) console.log(`[Jobs] Cleaned up ${orphaned} orphaned storage files`)
}
```

---

## Rate Limiter (Memory-based, Redis-switchable)

```typescript
// apps/server/src/middleware/rateLimit.ts
import type { AppContext } from '../types'

interface RateLimitEntry {
  count:     number
  resetAt:   number
}

// In-memory store — swap out for Redis INCR + EXPIRE in production
const store = new Map<string, RateLimitEntry>()

const LIMITS: Record<string, { max: number; windowMs: number }> = {
  '/api/auth/login':    { max: 10,   windowMs: 60_000 },    // 10/min per IP
  '/api/auth/register': { max: 5,    windowMs: 60_000 },    // 5/min per IP
  '/api/upload':        { max: 100,  windowMs: 60_000 },    // 100/min per user
  'default':            { max: 1000, windowMs: 60_000 },    // 1000/min per user
}

export async function rateLimitMiddleware(
  req: Request,
  ctx: AppContext,
): Promise<Response | null> {
  const url     = new URL(req.url)
  const limit   = LIMITS[url.pathname] ?? LIMITS['default']!
  const key     = `rl:${ctx.user?.id ?? getClientIP(req)}:${url.pathname}`
  const now     = Date.now()

  let entry = store.get(key)
  if (!entry || entry.resetAt < now) {
    entry = { count: 0, resetAt: now + limit.windowMs }
  }
  entry.count++
  store.set(key, entry)

  if (entry.count > limit.max) {
    return new Response(
      JSON.stringify({ code: 'RATE_LIMITED', message: 'Too many requests' }),
      {
        status: 429,
        headers: {
          'Content-Type':    'application/json',
          'Retry-After':     String(Math.ceil((entry.resetAt - now) / 1000)),
          'X-RateLimit-Limit': String(limit.max),
          'X-RateLimit-Remaining': '0',
          'X-RateLimit-Reset': String(Math.ceil(entry.resetAt / 1000)),
        },
      },
    )
  }

  return null  // allow request
}

function getClientIP(req: Request): string {
  return req.headers.get('X-Forwarded-For')?.split(',')[0]?.trim()
    ?? req.headers.get('X-Real-IP')
    ?? 'unknown'
}
```

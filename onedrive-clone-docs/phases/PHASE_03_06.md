# Phase 03 — Auth System

**Duration:** 3–4 days  
**Goal:** Working email/password auth + JWT sessions. OAuth2 stubs for GitHub/Google.

---

## Checklist

### 3.1 — Password Auth (Server)

```bash
cd packages/auth && bun add oslo arctic
```

```typescript
// packages/auth/src/password.ts
import { hash, verify } from 'oslo/password'
import { Argon2id } from 'oslo/password'

const argon2id = new Argon2id({ memorySize: 19456, iterations: 2, parallelism: 1 })

export async function hashPassword(password: string): Promise<string> {
  return argon2id.hash(password)
}

export async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return argon2id.verify(hash, password)
}
```

### 3.2 — JWT Tokens (Server)

```typescript
// packages/auth/src/jwt.ts
import { createJWT, validateJWT } from 'oslo/jwt'
import { TimeSpan } from 'oslo'

const SECRET = new TextEncoder().encode(process.env.JWT_SECRET!)

export async function signAccessToken(payload: {
  sub: string; email: string; role: string
}): Promise<string> {
  return createJWT('HS256', SECRET, payload, {
    expiresIn: new TimeSpan(15, 'm'),
    issuer: 'clouddrive',
    audiences: ['clouddrive-web'],
  })
}

export async function verifyAccessToken(token: string) {
  return validateJWT('HS256', SECRET, token)
}

export function generateRefreshToken(): string {
  return Buffer.from(crypto.getRandomValues(new Uint8Array(32))).toString('hex')
}
```

### 3.3 — Auth Route Handlers

```
apps/server/src/routes/auth/
├── login.ts
├── register.ts
├── logout.ts
├── refresh.ts
├── me.ts
└── oauth/
    ├── github.ts
    └── google.ts
```

Register validation (Zod v4):
```typescript
// packages/validations/src/auth.ts
import { z } from 'zod/v4'

export const registerSchema = z.object({
  email:       z.email(),
  password:    z.string().min(8).max(128),
  displayName: z.string().min(1).max(100).trim(),
})

export const loginSchema = z.object({
  email:    z.email(),
  password: z.string().min(1),
})
```

### 3.4 — Session Middleware

See AUTH_FLOW.md for full middleware implementation.

### 3.5 — React Router Auth Loaders

```typescript
// apps/web/app/lib/auth.server.ts
import { redirect } from 'react-router'

export async function requireUser(request: Request) {
  const cookie = request.headers.get('Cookie') ?? ''
  const accessToken = extractAccessToken(cookie)
  if (!accessToken) throw redirect('/auth/login')
  try {
    const payload = await verifyAccessToken(accessToken)
    return payload
  } catch {
    // Try refresh
    const refreshed = await attemptRefresh(cookie)
    if (!refreshed) throw redirect('/auth/login')
    return refreshed
  }
}
```

### 3.6 — Login / Register Pages

```typescript
// apps/web/app/routes/auth.login.tsx
// Clean centered form, CloudDrive logo, email/password fields
// "Sign in with GitHub" button (links to /api/auth/login/github)
// Forgot password link (Phase 12 stretch)
// Link to register
```

### 3.7 — Auth State on Client

```typescript
// apps/web/app/stores/auth.store.ts
import { create } from 'zustand'
import type { UserDto } from '@clouddrive/types'

interface AuthStore {
  user: UserDto | null
  accessToken: string | null
  setAuth: (user: UserDto, token: string) => void
  clearAuth: () => void
}

export const useAuthStore = create<AuthStore>(set => ({
  user: null,
  accessToken: null,
  setAuth: (user, accessToken) => set({ user, accessToken }),
  clearAuth: () => set({ user: null, accessToken: null }),
}))
```

---

## Deliverables

- [ ] `POST /api/auth/register` — creates user, returns tokens
- [ ] `POST /api/auth/login` — verifies password, returns tokens + refresh cookie
- [ ] `POST /api/auth/logout` — clears session
- [ ] `POST /api/auth/refresh` — rotates tokens
- [ ] `GET /api/auth/me` — returns current user
- [ ] Auth middleware protecting all `/api/*` except auth routes
- [ ] Login + Register pages in web app
- [ ] Authenticated root layout redirects to login if no session
- [ ] OAuth redirect handlers (full callback in Phase 12)

---

---

# Phase 04 — Database & Core API

**Duration:** 4–5 days  
**Goal:** All file/folder CRUD endpoints working. SQLite schema fully migrated. Drizzle queries optimized.

---

## Checklist

### 4.1 — Run Initial Migration

```bash
cd packages/db
bun run generate   # generates SQL from schema.ts
bun run migrate    # applies to SQLite file
bun run seed       # insert test user + sample files
```

Seed data:
```typescript
// packages/db/src/seed.ts
// Creates:
// - 1 test user (test@example.com / password: password123)
// - Root folder structure: Documents/, Photos/, Work/
// - 5 sample files in each folder
// - 1 shared folder with another user
```

### 4.2 — FileService

```typescript
// apps/server/src/services/FileService.ts

export class FileService {
  // List children of a folder (paginated)
  async listChildren(params: {
    parentId: string | null
    ownerId: string
    cursor?: string
    limit?: number
    sort?: SortField
    order?: SortOrder
    type?: 'file' | 'folder'
  }): Promise<PagedResult<FileNodeDto>>

  // Get single node with permission context
  async getNode(nodeId: string, requesterId: string): Promise<FileNodeDto>

  // Create folder
  async createFolder(params: {
    parentId: string | null
    name: string
    ownerId: string
    color?: string
  }): Promise<FileNodeDto>

  // Rename
  async renameNode(nodeId: string, name: string, requesterId: string): Promise<FileNodeDto>

  // Move (updates parent_id only — no filesystem operation needed)
  async moveNode(nodeId: string, targetParentId: string | null, requesterId: string): Promise<FileNodeDto>

  // Copy (deep copy: recursively copies folder tree)
  async copyNode(nodeId: string, targetParentId: string | null, requesterId: string): Promise<FileNodeDto>

  // Soft delete (move to trash)
  async trashNode(nodeId: string, requesterId: string): Promise<void>

  // Hard delete (remove from DB + storage)
  async deleteNode(nodeId: string, requesterId: string): Promise<void>

  // Restore from trash
  async restoreNode(nodeId: string, requesterId: string): Promise<FileNodeDto>

  // Toggle favorite
  async toggleFavorite(nodeId: string, ownerId: string): Promise<FileNodeDto>

  // Bulk operations (wrap individual ops in transaction)
  async bulkTrash(nodeIds: string[], requesterId: string): Promise<number>
  async bulkMove(nodeIds: string[], targetParentId: string, requesterId: string): Promise<number>
  async bulkRestore(nodeIds: string[], requesterId: string): Promise<number>

  // Get breadcrumb path
  async getBreadcrumbs(nodeId: string, requesterId: string): Promise<BreadcrumbDto[]>

  // Get recent files
  async getRecent(ownerId: string, limit: number): Promise<FileNodeDto[]>

  // Get favorites
  async getFavorites(ownerId: string, cursor?: string, limit?: number): Promise<PagedResult<FileNodeDto>>

  // Get trash
  async getTrash(ownerId: string, cursor?: string, limit?: number): Promise<PagedResult<FileNodeDto>>

  // Update last opened timestamp
  async touchLastOpened(nodeId: string, requesterId: string): Promise<void>
}
```

Key implementation details:

**Move is O(1):** No filesystem operation. Just:
```typescript
await db.update(fileNodes)
  .set({ parentId: targetParentId, updatedAt: new Date() })
  .where(eq(fileNodes.id, nodeId))
```
And update `childCount` + `totalSize` on old parent and new parent.

**Folder size tracking:** Maintain denormalized `totalSize` and `childCount` on each folder. Update via transaction on every add/remove/move.

**Deep copy of folder:**
```typescript
async function deepCopyNode(
  nodeId: string,
  targetParentId: string,
  ownerId: string,
): Promise<FileNodeDto> {
  const node = await db.select().from(fileNodes).where(eq(fileNodes.id, nodeId)).get()
  if (!node) throw new NotFoundError()

  const newId = generateULID()

  if (node.type === 'folder') {
    await db.insert(fileNodes).values({ ...node, id: newId, parentId: targetParentId })
    // Recurse for all children
    const children = await db.select().from(fileNodes)
      .where(eq(fileNodes.parentId, nodeId)).all()
    for (const child of children) {
      await deepCopyNode(child.id, newId, ownerId)
    }
  } else {
    // Copy file: create storage hard link or copy bytes
    const newStorageKey = generateULID()
    await storageAdapter.copy(node.storageKey!, newStorageKey)
    await db.insert(fileNodes).values({
      ...node, id: newId, storageKey: newStorageKey, parentId: targetParentId,
    })
  }
  return toDto(await db.select().from(fileNodes).where(eq(fileNodes.id, newId)).get()!)
}
```

### 4.3 — Route Registration

```typescript
// apps/server/src/router.ts

type Handler = (req: Request, ctx: AppContext) => Promise<Response>

const routes: [string, string, Handler, boolean][] = [
  // [method, pattern, handler, requiresAuth]
  ['GET',    '/api/health',                  healthHandler,          false],
  ['POST',   '/api/auth/register',           registerHandler,        false],
  ['POST',   '/api/auth/login',              loginHandler,           false],
  ['POST',   '/api/auth/logout',             logoutHandler,          true],
  ['POST',   '/api/auth/refresh',            refreshHandler,         false],
  ['GET',    '/api/auth/me',                 meHandler,              true],

  ['GET',    '/api/files',                   listFilesHandler,       true],
  ['GET',    '/api/files/recent',            recentFilesHandler,     true],
  ['GET',    '/api/files/favorites',         favoritesHandler,       true],
  ['GET',    '/api/files/trash',             trashHandler,           true],
  ['GET',    '/api/files/:id',               getFileHandler,         true],
  ['GET',    '/api/files/:id/breadcrumbs',   breadcrumbsHandler,     true],
  ['POST',   '/api/files',                   createFileHandler,      true],
  ['PATCH',  '/api/files/:id',               updateFileHandler,      true],
  ['DELETE', '/api/files/:id',               trashFileHandler,       true],
  ['DELETE', '/api/files/:id/permanent',     deleteFileHandler,      true],
  ['POST',   '/api/files/:id/restore',       restoreFileHandler,     true],
  ['POST',   '/api/files/:id/move',          moveFileHandler,        true],
  ['POST',   '/api/files/:id/copy',          copyFileHandler,        true],
  ['POST',   '/api/files/bulk/delete',       bulkDeleteHandler,      true],
  ['POST',   '/api/files/bulk/move',         bulkMoveHandler,        true],
  ['POST',   '/api/files/bulk/restore',      bulkRestoreHandler,     true],

  ['GET',    '/api/files/:id/download',      downloadHandler,        true],
  ['POST',   '/api/files/bulk/download',     bulkDownloadHandler,    true],
]
```

Simple pattern matcher:
```typescript
function matchRoute(method: string, pathname: string): [Handler, Record<string, string>] | null {
  for (const [m, pattern, handler, _] of routes) {
    if (m !== method) continue
    const match = matchPattern(pattern, pathname)
    if (match) return [handler, match.params]
  }
  return null
}
```

Or use a lightweight router like `hono/router` extracted (no Hono dependency, just the trie router).

### 4.4 — Response Helpers

```typescript
// apps/server/src/lib/response.ts

export function json<T>(data: T, status = 200): Response {
  return new Response(JSON.stringify(data), {
    status,
    headers: { 'Content-Type': 'application/json' },
  })
}

export function apiError(code: string, message: string, status: number, details?: unknown): Response {
  return json({ code, message, details }, status)
}

// Common errors:
export const notFound    = () => apiError('NOT_FOUND', 'Resource not found', 404)
export const forbidden   = () => apiError('FORBIDDEN', 'Insufficient permissions', 403)
export const badRequest  = (msg: string, details?: unknown) =>
  apiError('BAD_REQUEST', msg, 400, details)
export const conflict    = (msg: string) => apiError('CONFLICT', msg, 409)
```

### 4.5 — Validate Middleware

```typescript
// Wraps Zod v4 parse, returns 422 on failure
export function validate<T>(schema: z.ZodType<T>, data: unknown): T {
  const result = schema.safeParse(data)
  if (!result.success) {
    throw new ValidationError(result.error.issues)
  }
  return result.data
}
```

### 4.6 — Download Handler

```typescript
export async function downloadHandler(req: Request, ctx: AppContext): Promise<Response> {
  const { id } = ctx.params
  const node = await fileService.getNode(id, ctx.user.id)
  if (node.type !== 'file') return badRequest('Cannot download a folder directly')

  const stream = await storageAdapter.read(node.storageKey!)

  await fileService.touchLastOpened(id, ctx.user.id)
  await activityService.log(id, ctx.user.id, 'file.downloaded')

  return new Response(stream, {
    headers: {
      'Content-Type': node.mimeType ?? 'application/octet-stream',
      'Content-Length': String(node.size),
      'Content-Disposition': `attachment; filename="${encodeURIComponent(node.name)}"`,
      'Cache-Control': 'private, max-age=3600',
    },
  })
}
```

---

## Deliverables

- [ ] All `/api/files/*` endpoints working and returning correct DTOs
- [ ] Zod v4 validation on all mutation endpoints
- [ ] Permission checks on every handler (owner / shared access)
- [ ] Folder `childCount` + `totalSize` stay consistent across all operations
- [ ] Download streams files correctly
- [ ] Bulk operations wrapped in SQLite transactions
- [ ] Unit tests for FileService (mock DB)

---

---

# Phase 05 — File Upload Pipeline

**Duration:** 4–5 days  
**Goal:** Complete tus resumable upload flow — DropZone UI, chunk upload, completion pipeline, upload queue panel.

---

## Checklist

### 5.1 — tus Server Handlers

See FILE_PIPELINE.md for full implementation.

Endpoints to implement:
- `POST /api/upload` — create session
- `PATCH /api/upload/:id` — upload chunk
- `HEAD /api/upload/:id` — query offset for resume
- `DELETE /api/upload/:id` — cancel

### 5.2 — Upload Store (Zustand)

```typescript
// apps/web/app/stores/upload.store.ts
import { create } from 'zustand'

type UploadItemStatus = 'pending' | 'uploading' | 'complete' | 'error' | 'conflict'

interface UploadItem {
  id: string           // tus upload ID
  localId: string      // local UUID before tus ID known
  file: File
  parentId: string | null
  status: UploadItemStatus
  progress: number     // 0–100
  error?: string
  uploadedFile?: FileNodeDto  // set on complete
}

interface UploadStore {
  queue: UploadItem[]
  addFiles: (files: File[], parentId: string | null) => void
  updateProgress: (localId: string, progress: number) => void
  setComplete: (localId: string, file: FileNodeDto) => void
  setError: (localId: string, error: string) => void
  remove: (localId: string) => void
  clearCompleted: () => void
  isQueueOpen: boolean
  toggleQueue: () => void
}
```

### 5.3 — useUpload Hook

```typescript
// apps/web/app/hooks/useUpload.ts
import * as tus from 'tus-js-client'

export function useUpload() {
  const { addFiles, updateProgress, setComplete, setError } = useUploadStore()
  const { user } = useAuthStore()

  const uploadFile = useCallback(async (file: File, parentId: string | null) => {
    const localId = crypto.randomUUID()
    addFiles([file], parentId)  // adds with status: pending

    const upload = new tus.Upload(file, {
      endpoint: '/api/upload',
      retryDelays: [0, 3000, 5000, 10000, 20000],
      chunkSize: 1 * 1024 * 1024,  // 1MB
      metadata: {
        filename: file.name,
        mimeType: file.type || 'application/octet-stream',
        parentId: parentId ?? '',
      },
      headers: {
        Authorization: `Bearer ${getAccessToken()}`,
      },
      onProgress(bytesUploaded, bytesTotal) {
        updateProgress(localId, Math.round(bytesUploaded / bytesTotal * 100))
      },
      onSuccess() {
        // Server broadcasts WS FILE_CREATED event, which triggers query invalidation
        // We just mark local item complete
        setComplete(localId, /* will be set via WS */ {} as FileNodeDto)
      },
      onError(error) {
        setError(localId, error.message)
      },
    })

    upload.start()
    return localId
  }, [])

  const uploadFiles = useCallback(async (files: File[], parentId: string | null) => {
    // Concurrency limit: 3 parallel uploads
    const queue = [...files]
    const inFlight = new Set<Promise<void>>()

    const processNext = async () => {
      if (queue.length === 0) return
      const file = queue.shift()!
      const promise = uploadFile(file, parentId).then(() => {
        inFlight.delete(promise)
        processNext()
      })
      inFlight.add(promise)
    }

    for (let i = 0; i < Math.min(3, files.length); i++) {
      processNext()
    }

    await Promise.all(inFlight)
  }, [uploadFile])

  return { uploadFiles }
}
```

### 5.4 — DropZone Component

```typescript
// packages/ui/src/upload/DropZone.tsx

interface DropZoneProps {
  onDrop: (files: File[]) => void
  accept?: string[]    // MIME types
  maxSize?: number     // bytes
  disabled?: boolean
  children: ReactNode  // The content it wraps (usually FileGrid)
  className?: string
}

// Implementation:
// - Listen to dragenter/dragleave/dragover/drop on the wrapper div
// - Track isDragging state (handle dragleave quirk with counter)
// - Show overlay with animated dashed border when isDragging
// - Also render hidden <input type="file" multiple> for click-to-upload
// - Validate file count + size before calling onDrop
```

Overlay design:
```tsx
{isDragging && (
  <div className="absolute inset-0 z-[--z-overlay] bg-[--color-primary-subtle]/80
                  border-2 border-dashed border-[--color-primary] rounded-[--radius-lg]
                  flex items-center justify-center">
    <div className="text-center">
      <CloudUploadIcon className="size-12 text-[--color-primary] mx-auto mb-2" />
      <p className="text-[--text-lg] font-[--weight-semibold] text-[--color-primary]">
        Drop files here
      </p>
    </div>
  </div>
)}
```

### 5.5 — UploadQueue Panel

```typescript
// apps/web/app/components/upload/UploadQueue.tsx
// Fixed panel, bottom-right corner
// Collapses to "Uploading (3)" badge when minimized
// AnimatePresence for item enter/exit
// Each item shows: filename, progress bar, status icon
// "Clear completed" button when items are done
```

### 5.6 — Conflict Detection

Before starting upload, check if file with same name exists in target folder:
```typescript
// In useUpload before starting tus:
const existing = await api.files.list({ parentId, name: file.name })
if (existing.items.length > 0) {
  const action = await showConflictModal(file.name, existing.items[0])
  if (action === 'skip') return
  if (action === 'replace') {
    // Pass replaceId metadata to tus
    // Server will overwrite + create new version
  }
  if (action === 'keepboth') {
    // Rename: "file (1).pdf", "file (2).pdf" etc.
    file = renameWithSuffix(file)
  }
}
```

### 5.7 — Cleanup Job

Expired upload sessions (>24h) need cleanup:
```typescript
// apps/server/src/jobs/cleanupUploads.ts
// Runs every hour via setInterval
// Deletes temp files + marks sessions as expired
setInterval(async () => {
  const expired = await db.select().from(uploadSessions)
    .where(and(
      lt(uploadSessions.expiresAt, new Date()),
      eq(uploadSessions.status, 'uploading'),
    )).all()

  for (const session of expired) {
    await fs.rm(session.tempPath, { recursive: true, force: true })
    await db.update(uploadSessions)
      .set({ status: 'expired' })
      .where(eq(uploadSessions.id, session.id))
  }
}, 60 * 60 * 1000)
```

---

## Deliverables

- [ ] tus server handles chunked upload, resume, cancel
- [ ] DropZone accepts drag-drop + file picker
- [ ] Upload queue panel shows real-time progress
- [ ] Conflict modal with replace/keepboth/skip
- [ ] Upload completes → file appears in folder (via WS event invalidating query)
- [ ] Quota check rejects uploads over limit with `413`
- [ ] Cleanup job removes expired temp files
- [ ] Large file test: 500MB file uploads correctly in chunks

---

---

# Phase 06 — File Explorer UI

**Duration:** 5–6 days  
**Goal:** Full OneDrive-like file explorer shell with sidebar, topbar, file grid (3 modes), context menu, toolbar, and breadcrumbs.

---

## Checklist

### 6.1 — AppShell Layout

```typescript
// apps/web/app/components/shell/AppShell.tsx

interface AppShellProps {
  user: UserDto
  children: ReactNode
}

export function AppShell({ user, children }: AppShellProps) {
  const { sidebarCollapsed, toggleSidebar } = useLayoutStore()

  return (
    <div className="flex h-screen bg-[--color-bg] overflow-hidden">
      <Sidebar user={user} collapsed={sidebarCollapsed} />
      <div className="flex flex-col flex-1 min-w-0">
        <Topbar user={user} onToggleSidebar={toggleSidebar} />
        <main className="flex-1 overflow-auto">
          {children}
        </main>
      </div>
    </div>
  )
}
```

### 6.2 — Sidebar

```typescript
// apps/web/app/components/shell/Sidebar.tsx
// NavLinks with React Router's <NavLink> (active state via isActive)
// Collapsible: at 240px shows labels, at 56px shows icons only
// Transition: CSS width transition 200ms
// StorageMeter at bottom
// "New" button triggers DropDown: "New folder", "Upload files", "Upload folder"
```

Nav items:
```typescript
const navItems = [
  { to: '/',              icon: HomeIcon,      label: 'Home' },
  { to: '/files',         icon: FolderIcon,    label: 'My Files' },
  { to: '/shared',        icon: ShareIcon,     label: 'Shared' },
  { to: '/photos',        icon: ImageIcon,     label: 'Photos' },
  { to: '/favorites',     icon: StarIcon,      label: 'Favorites' },
  { to: '/people',        icon: UsersIcon,     label: 'People' },
  { to: '/trash',         icon: TrashIcon,     label: 'Recycle Bin' },
]
```

### 6.3 — Topbar

```typescript
// apps/web/app/components/shell/Topbar.tsx
// Left: hamburger (sidebar toggle) + Breadcrumb
// Center: SearchBar (global search)
// Right: NotificationBell + UserMenu (avatar dropdown)

// UserMenu dropdown:
// [Avatar] Name / email
// ─────────────────
// Settings
// Keyboard shortcuts
// ─────────────────
// Sign out
```

### 6.4 — Breadcrumb

```typescript
// apps/web/app/components/shell/Breadcrumb.tsx
// Loads breadcrumbs from loader data or TanStack Query
// Truncates: Home > ... > Parent > Current (if > 3 levels deep)
// Each segment is a link except the last (current, bold)
// Separator: /
```

### 6.5 — Layout Store

```typescript
// apps/web/app/stores/layout.store.ts
interface LayoutStore {
  viewMode: ViewMode       // 'grid' | 'list' | 'tiles'
  sortField: SortField
  sortOrder: SortOrder
  sidebarCollapsed: boolean
  detailsPanelOpen: boolean
  setViewMode: (mode: ViewMode) => void
  setSortField: (field: SortField) => void
  toggleSortOrder: () => void
  toggleSidebar: () => void
  toggleDetailsPanel: () => void
}
// Persisted to localStorage (hydrated on mount)
```

### 6.6 — FileGrid

```typescript
// apps/web/app/components/file-grid/FileGrid.tsx

interface FileGridProps {
  items: FileNodeDto[]
  isLoading: boolean
  viewMode: ViewMode
  onItemClick: (item: FileNodeDto) => void
  onItemDoubleClick: (item: FileNodeDto) => void
  onContextMenu: (item: FileNodeDto, e: MouseEvent) => void
  hasNextPage: boolean
  fetchNextPage: () => void
}

// Grid mode: CSS grid, auto-fill, minmax(160px, 1fr)
// Tiles mode: 2 columns, larger cards
// List mode: Table layout with sortable column headers
// Infinite scroll: IntersectionObserver on last item sentinel
```

### 6.7 — FileCard (Grid mode)

```tsx
// 160×180px card
// Top: thumbnail (if available) or file type icon (centered, large)
// Bottom: filename (truncated, 2 lines max), size + date
// Hover: checkbox appears top-left, "···" menu top-right
// Selected: blue border + checkbox checked
// Folder: amber folder icon, badge with childCount

<div className={cn(
  'group relative rounded-[--radius-lg] border border-transparent',
  'bg-[--color-surface] hover:bg-[--color-surface-3]',
  'cursor-pointer select-none transition-colors duration-[--duration-fast]',
  isSelected && 'border-[--color-primary] bg-[--color-primary-subtle]',
  isDragging && 'opacity-50',
)}>
  {/* Selection checkbox */}
  <div className="absolute top-2 left-2 opacity-0 group-hover:opacity-100 data-[checked]:opacity-100">
    <Checkbox checked={isSelected} />
  </div>
  {/* Thumbnail / Icon */}
  {/* Name */}
  {/* Meta */}
</div>
```

### 6.8 — FileRow (List mode)

```tsx
// Columns: [checkbox] [icon] [name] [modified] [size] [shared] [actions]
// Sortable header: click column name to sort, click again to reverse
// Hover: actions column reveals "···" icon button
// Selected: light blue row background
```

### 6.9 — Selection Store

```typescript
// apps/web/app/stores/selection.store.ts
interface SelectionStore {
  selectedIds: Set<string>
  lastSelectedId: string | null  // for shift-click range

  select: (id: string) => void
  deselect: (id: string) => void
  toggle: (id: string) => void
  selectAll: (ids: string[]) => void
  clearSelection: () => void
  selectRange: (fromId: string, toId: string, allIds: string[]) => void
  isSelected: (id: string) => boolean
}
```

Keyboard shortcuts:
- `Ctrl+A` → select all
- `Escape` → clear selection
- `Shift+Click` → range select
- `Ctrl+Click` → toggle individual

### 6.10 — BulkActionBar

```typescript
// apps/web/app/components/toolbar/BulkActionBar.tsx
// Appears (animates in from bottom) when selection.selectedIds.size > 0

// Actions depend on selection:
// - All owned → Download, Share, Move, Copy, Delete
// - Mix of owned + shared → Download only, limited ops
// - Single file → also Version History, Details
```

### 6.11 — ContextMenu

```typescript
// apps/web/app/components/toolbar/FileContextMenu.tsx
// Rendered via Portal, positioned with @floating-ui/react
// Closes on: Escape, click outside, scroll

// Full menu (single file, owned):
const ownedFileMenu = [
  { label: 'Open', action: 'open' },
  { label: 'Preview', action: 'preview' },
  'separator',
  { label: 'Download', action: 'download', icon: DownloadIcon },
  { label: 'Share', action: 'share', icon: ShareIcon },
  { label: 'Copy link', action: 'copylink', icon: LinkIcon },
  'separator',
  { label: 'Rename', action: 'rename', shortcut: 'F2', icon: PencilIcon },
  { label: 'Move to...', action: 'move', icon: MoveIcon },
  { label: 'Copy to...', action: 'copy', icon: CopyIcon },
  { label: 'Add to Favorites', action: 'favorite', icon: StarIcon },
  'separator',
  { label: 'Version history', action: 'versions', icon: ClockIcon },
  { label: 'Details', action: 'details', icon: InfoIcon },
  'separator',
  { label: 'Delete', action: 'delete', icon: TrashIcon, danger: true, shortcut: 'Del' },
]
```

### 6.12 — Keyboard Navigation

Global keyboard handler on `_layout.tsx`:
```typescript
useEffect(() => {
  const handler = (e: KeyboardEvent) => {
    if (e.key === 'F2' && selection.selectedIds.size === 1) openRenameModal()
    if (e.key === 'Delete' && selection.selectedIds.size > 0) openDeleteConfirm()
    if (e.ctrlKey && e.key === 'a') { e.preventDefault(); selectAll() }
    if (e.key === 'Escape') clearSelection()
    if (e.ctrlKey && e.key === 'f') { e.preventDefault(); focusSearch() }
  }
  window.addEventListener('keydown', handler)
  return () => window.removeEventListener('keydown', handler)
}, [selection])
```

### 6.13 — Route Loader for Files Page

```typescript
// apps/web/app/routes/_layout.files.tsx
export async function loader({ request }: Route.LoaderArgs) {
  const user = await requireUser(request)
  const url = new URL(request.url)
  const parentId = url.searchParams.get('parentId') ?? null

  const [items, breadcrumbs] = await Promise.all([
    apiClient.files.list({ parentId }),
    parentId ? apiClient.files.breadcrumbs(parentId) : Promise.resolve([]),
  ])

  return { user, items, breadcrumbs, parentId }
}
```

### 6.14 — TanStack Query Integration

Hydrate from loader, then enable client-side refetch:
```typescript
// apps/web/app/routes/_layout.files.tsx
export default function FilesPage({ loaderData }: Route.ComponentProps) {
  const queryClient = useQueryClient()

  // Prefill cache from SSR loader data
  useEffect(() => {
    queryClient.setQueryData(['folder', loaderData.parentId], loaderData.items)
  }, [loaderData])

  const { data: items } = useQuery({
    queryKey: ['folder', loaderData.parentId],
    queryFn: () => apiClient.files.list({ parentId: loaderData.parentId }),
    initialData: loaderData.items,
    staleTime: 30_000,
  })

  // ...
}
```

---

## Deliverables

- [ ] AppShell renders with sidebar + topbar
- [ ] Sidebar navigation works (all routes accessible)
- [ ] Sidebar collapses/expands smoothly
- [ ] FileGrid renders in grid / list / tiles mode (toggle in topbar)
- [ ] Sort by name / date / size works
- [ ] Infinite scroll loads next page
- [ ] Single-click → selects, double-click → opens folder/preview
- [ ] Right-click → ContextMenu with all operations
- [ ] `F2` → rename modal, `Delete` → confirm delete, `Ctrl+A` → select all
- [ ] BulkActionBar animates in with correct operation set
- [ ] New folder modal creates folder instantly (optimistic update)
- [ ] Move modal lets user pick target folder
- [ ] Breadcrumb updates as you drill into folders

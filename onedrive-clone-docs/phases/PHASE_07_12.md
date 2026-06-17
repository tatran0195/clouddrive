# Phase 07 — Search & Navigation

**Duration:** 3–4 days  
**Goal:** Full-text search with Orama, filters, recent searches, Photos tab, Favorites, and deep-link navigation.

---

## Checklist

### 7.1 — Search Index Population

On server start, populate Orama index from all existing files:
```typescript
// apps/server/src/startup.ts
async function populateSearchIndex() {
  const BATCH = 1000
  let offset = 0
  while (true) {
    const batch = await db.select().from(fileNodes)
      .where(eq(fileNodes.isTrashed, false))
      .limit(BATCH).offset(offset).all()
    if (batch.length === 0) break
    for (const node of batch) await searchService.indexNode(node)
    offset += BATCH
  }
  console.log(`Search index populated with ${offset} entries`)
}
```

### 7.2 — Search API Handler

```typescript
// apps/server/src/routes/search/handler.ts
export async function searchHandler(req: Request, ctx: AppContext): Promise<Response> {
  const url = new URL(req.url)
  const params = validate(searchQuerySchema, Object.fromEntries(url.searchParams))

  const results = await searchService.search(params.q, {
    ownerId: ctx.user.id,
    type: params.type,
    after: params.after ? new Date(params.after) : undefined,
    before: params.before ? new Date(params.before) : undefined,
    minSize: params.minSize,
    maxSize: params.maxSize,
    limit: params.limit,
  })

  // Save to recent searches
  await cache.set(
    `search:recent:${ctx.user.id}`,
    [...new Set([params.q, ...(await getRecentSearches(ctx.user.id))])].slice(0, 10),
    3600,
  )

  return json(results)
}
```

### 7.3 — SearchBar Component

```typescript
// apps/web/app/components/search/SearchBar.tsx

// Features:
// - Debounced input (300ms)
// - Shows dropdown of recent searches on focus (no query)
// - Shows live results dropdown as user types (max 8 results)
// - Press Enter → navigates to /search?q=...
// - Click result → opens file/folder directly
// - Esc clears and unfocuses
// - Ctrl+F → focuses from anywhere

interface SearchResultPreview {
  id: string
  name: string
  type: 'file' | 'folder'
  icon: ReactNode
  path: string    // breadcrumb path
}
```

### 7.4 — Search Results Page

```typescript
// apps/web/app/routes/_layout.search.tsx

export async function loader({ request }: Route.LoaderArgs) {
  const url = new URL(request.url)
  const q = url.searchParams.get('q') ?? ''
  if (!q) return { results: null, q: '' }
  const results = await apiClient.search({ q, ...otherFilters })
  return { results, q }
}

// Page layout:
// - Filter sidebar (left): type, date, size, location
// - Results grid (main): same FileGrid component
// - "Results for 'query'" header with count
// - Sort options: Relevance | Name | Date | Size
```

### 7.5 — Photos Tab

```typescript
// apps/web/app/routes/_layout.photos.tsx

// Fetches all files with mimeType starting with 'image/' or 'video/'
// Groups by month: "January 2025", "December 2024", etc.
// Masonry grid layout (CSS columns: 4 at xl, 3 at lg, 2 at md)
// Clicking image → opens full-screen ImageViewer with prev/next navigation
// "Moments" grouping (by date taken from EXIF metadata if available)

export async function loader({ request }: Route.LoaderArgs) {
  const user = await requireUser(request)
  const media = await apiClient.files.list({
    type: 'file',
    mimeGroup: 'media',  // special filter: image/* + video/*
    sort: 'updatedAt',
    order: 'desc',
    limit: 100,
  })
  return { media: groupByMonth(media.items) }
}

function groupByMonth(items: FileNodeDto[]): Record<string, FileNodeDto[]> {
  return items.reduce((acc, item) => {
    const key = new Date(item.updatedAt).toLocaleDateString('en-US', {
      year: 'numeric', month: 'long'
    })
    ;(acc[key] ??= []).push(item)
    return acc
  }, {} as Record<string, FileNodeDto[]>)
}
```

### 7.6 — Favorites Page

```typescript
// apps/web/app/routes/_layout.favorites.tsx
// Lists all items with isFavorited=true
// Same FileGrid as My Files
// "Unfavorite" context menu item prominently shown
```

### 7.7 — Deep Link Navigation

All folder drills preserve URL:
```
/files?parentId=01HXYZ123         ← folder drill-in
/files?parentId=01HXYZ123&view=grid
/search?q=report&type=file&after=2025-01-01
```

Browser back/forward works correctly because parentId is in URL.

---

## Deliverables

- [ ] Search returns results within 100ms for typical queries
- [ ] Recent searches shown on SearchBar focus
- [ ] Live preview dropdown in SearchBar
- [ ] Search results page with type/date/size filters
- [ ] Photos tab groups by month with masonry layout
- [ ] Favorites tab shows starred files
- [ ] All navigation is deep-linkable (URL reflects state)
- [ ] Search index updates on file create/rename/delete (event-driven)

---

---

# Phase 08 — Sharing & Permissions

**Duration:** 4–5 days  
**Goal:** Complete sharing UI and backend — link generation, email invites, permission inheritance, People tab.

---

## Checklist

### 8.1 — ShareService

```typescript
// apps/server/src/services/ShareService.ts

export class ShareService {
  // Create a share grant (either user invite or link)
  async createGrant(params: {
    nodeId: string
    grantedBy: string
    email?: string                  // if inviting a user
    linkScope?: 'anyone' | 'organization' | 'specific'
    permission: 'view' | 'edit'
    expiresAt?: Date
    password?: string
  }): Promise<ShareGrantDto>

  // Resolve a share link token → grant info
  async resolveShareToken(token: string, password?: string): Promise<{
    grant: ShareGrantDto
    node: FileNodeDto
  }>

  // Revoke a grant
  async revokeGrant(grantId: string, revokedBy: string): Promise<void>

  // Update grant (change permission, extend expiry)
  async updateGrant(grantId: string, updates: {
    permission?: 'view' | 'edit'
    expiresAt?: Date | null
    isActive?: boolean
  }, updatedBy: string): Promise<ShareGrantDto>

  // List all grants on a node
  async listGrants(nodeId: string, requesterId: string): Promise<ShareGrantDto[]>

  // People view: all unique grantees for this user's files
  async getPeopleForUser(userId: string): Promise<Array<{
    user: UserDto
    sharedCount: number
    files: FileNodeDto[]
  }>>

  // Verify access via link token
  async verifyLinkAccess(token: string, password?: string): Promise<'granted' | 'needs-password' | 'denied'>
}
```

### 8.2 — ShareModal

```typescript
// packages/ui/src/modals/ShareModal.tsx

// Tab 1: Share with people
// - EmailInput with tag-style multi-select
// - Permission dropdown: "Can view" | "Can edit"
// - Send button
// - "People with access" list below

// Tab 2: Get a link
// - "Link type" selector: Anyone / Specific people
// - Permission: View / Edit
// - Optional: Expiration date picker
// - Optional: Password input (toggle)
// - "Copy link" button → copies to clipboard, shows success

// State: tracks local changes before committing
// "Save changes" button applies all changes in one request batch
```

### 8.3 — Share Link Landing Page

```typescript
// apps/web/app/routes/share.$token.tsx
// Public route (no auth required for view)

export async function loader({ params }: Route.LoaderArgs) {
  const { token } = params
  const shareInfo = await apiClient.share.resolve(token)

  if (!shareInfo) return { status: 'not-found' }
  if (shareInfo.status === 'expired') return { status: 'expired' }
  if (shareInfo.status === 'needs-password') return { status: 'needs-password', token }

  return { status: 'granted', share: shareInfo }
}

// Renders:
// - Not found: "This link doesn't exist or has been removed"
// - Expired: "This link has expired"
// - Needs password: Password input form → POST /api/share/:token/verify
// - Granted: File preview + download button (for view) or Open button
```

### 8.4 — Permission Inheritance

See DATA_MODEL.md for `resolvePermission()` recursive CTE implementation.

Rules:
1. Owner always wins
2. Explicit grant on node beats inherited grant
3. Most permissive inherited grant wins (if folder shared as edit, files inside are also edit)
4. Trash items: inaccessible to non-owners even if shared

### 8.5 — People Tab

```typescript
// apps/web/app/routes/_layout.people.tsx

// Groups files by who you've shared with
// Each "person" shows their avatar, name, count of shared files
// Click person → see all files shared with them
// "Stop sharing all" option per person

export async function loader({ request }: Route.LoaderArgs) {
  const user = await requireUser(request)
  const people = await apiClient.share.getPeople()
  return { people }
}

// UI:
// ┌──────────────────────────────────────────┐
// │  alice@example.com             3 files ▼ │
// │  [Document.pdf] [Report.xlsx] [Photo.jpg]│
// ├──────────────────────────────────────────┤
// │  bob@example.com               1 file  ▼ │
// │  [Presentation.pptx]                     │
// └──────────────────────────────────────────┘
```

### 8.6 — Shared With Me Page

```typescript
// apps/web/app/routes/_layout.shared.tsx
// Lists all files/folders shared with current user
// Groups: "Shared by Alice", "Shared by Bob"
// Clicking opens the file (using share permission context)
```

---

## Deliverables

- [ ] Create share grants (user invite + link)
- [ ] Copy link copies share URL to clipboard
- [ ] Password-protected links require password on landing page
- [ ] Expiring links show "Expired" message after expiry
- [ ] Permission changes take effect immediately (no cache lag)
- [ ] Permission inheritance correct for nested folders
- [ ] People tab lists all collaborators
- [ ] Shared with me page shows all items shared to current user
- [ ] Revoke access removes grant and blocks further access

---

---

# Phase 09 — File Preview

**Duration:** 3–4 days  
**Goal:** In-browser preview for images, PDF, video, audio, text/code. Slide-out details panel.

---

## Checklist

### 9.1 — PreviewPanel (Slide-out)

```typescript
// apps/web/app/components/preview/PreviewPanel.tsx
// Right-side panel, 360px width
// Opens when single file selected (or "Details" clicked)
// Slides in from right: translateX(100%) → translateX(0)

// Contents:
// - Thumbnail / preview (top, fixed height 200px)
// - File name (editable on click)
// - Metadata table: Type, Size, Created, Modified, Owner
// - Shared with: avatar stack + "Manage access" link
// - Activity feed (last 5 events + "See all")
// - Tags (future)
```

### 9.2 — Full Preview Route (Modal Route)

```typescript
// apps/web/app/routes/preview.$fileId.tsx
// Uses React Router's modal route pattern (renders on top of current page)
// URL: /preview/01HXYZ123 pushed onto history stack

// Dispatcher based on MIME type:
function getPreviewComponent(mimeType: string | null) {
  if (!mimeType) return GenericPreview
  if (mimeType.startsWith('image/')) return ImageViewer
  if (mimeType === 'application/pdf') return PDFViewer
  if (mimeType.startsWith('video/')) return VideoPlayer
  if (mimeType.startsWith('audio/')) return AudioPlayer
  if (mimeType.startsWith('text/') || isCodeMime(mimeType)) return TextViewer
  return GenericPreview
}
```

### 9.3 — ImageViewer

```typescript
// Full-screen image viewer
// Features:
// - Zoom in/out (wheel scroll, pinch gesture, +/- buttons)
// - Pan (mouse drag when zoomed)
// - Rotate (90° increments)
// - Fit to screen / actual size toggle
// - Prev / Next navigation (through folder's images)
// - Download button
// - Share button

// Implementation: CSS transform scale + translate
// Zoom range: 10% → 1000%
// Fit to screen: scale = min(containerW/imgW, containerH/imgH)
```

### 9.4 — PDFViewer

```typescript
// Uses react-pdf (pdfjs-dist)
// Features:
// - Page navigation (prev/next, jump to page)
// - Zoom (50%–300%)
// - Thumbnail sidebar (toggleable)
// - Text selection + copy
// - Download original

import { Document, Page } from 'react-pdf'
// pdfjs worker loaded from CDN
```

### 9.5 — VideoPlayer

```typescript
// Native <video> element with custom controls overlay
// Features:
// - Play/pause, volume, mute
// - Progress bar (seekable)
// - Fullscreen (Fullscreen API)
// - Playback speed: 0.5x, 1x, 1.25x, 1.5x, 2x
// - Picture-in-picture (PiP API where supported)
// - Keyboard: Space=play/pause, arrows=±10s, m=mute
```

### 9.6 — AudioPlayer

```typescript
// Visual: waveform bars (animated CSS, not real waveform analysis)
// Controls: play/pause, progress, volume, time display
// Shows: filename, file size
```

### 9.7 — TextViewer / CodeViewer

```typescript
// Uses a lightweight syntax highlighter (shiki or highlight.js)
// Language detected from file extension
// Line numbers
// Copy all button
// Max 1MB displayed; "File too large to preview" message beyond that
// Character encoding: UTF-8 assumed, fallback to binary indicator
```

### 9.8 — GenericPreview

```typescript
// For unsupported formats
// Shows: large file type icon, metadata
// "Download to open this file" message
// "Open with..." dropdown (future: registered apps)
```

---

## Deliverables

- [ ] PreviewPanel slides in for selected file
- [ ] ImageViewer: zoom, pan, rotate, prev/next
- [ ] PDFViewer: page navigation, zoom, text select
- [ ] VideoPlayer: custom controls, fullscreen, PiP
- [ ] AudioPlayer: playback controls
- [ ] TextViewer: syntax highlighting for common languages
- [ ] GenericPreview for unsupported types
- [ ] Preview route URL-addressable (shareable link opens preview directly)
- [ ] Download button in all viewers
- [ ] Keyboard navigation (Esc to close, arrows for prev/next images)

---

---

# Phase 10 — Realtime & Collaboration

**Duration:** 3–4 days  
**Goal:** WebSocket hub, live folder sync, collaborator presence, notification delivery.

---

## Checklist

### 10.1 — WebSocket Server

See REALTIME.md for full implementation: ConnectionHub, event types, Bun WS setup.

### 10.2 — Client Hook

```typescript
// apps/web/app/hooks/useRealtime.ts
// See REALTIME.md for full implementation
// Integrates with TanStack Query: invalidates on FILE_CREATED, FILE_DELETED, etc.
// Shows toast for NOTIFICATION events
// Updates quota cache on QUOTA_UPDATE
```

### 10.3 — Room Subscriptions

Route-level subscriptions:
```typescript
// _layout.files.tsx — subscribe to folder room on mount
useRealtime([`folder:${parentId}`, `user:${user.id}`])

// preview.$fileId.tsx — subscribe to file room
useRealtime([`file:${fileId}`])
// Announce presence on join:
wsSend({ type: 'SUBSCRIBE', rooms: [`file:${fileId}`] })
// Server broadcasts COLLABORATOR_JOIN to room
```

### 10.4 — Optimistic Updates

```typescript
// File rename: optimistic update in TanStack Query
const queryClient = useQueryClient()

const renameMutation = useMutation({
  mutationFn: ({ id, name }: { id: string; name: string }) =>
    apiClient.files.rename(id, name),
  onMutate: async ({ id, name }) => {
    // Cancel outgoing refetches
    await queryClient.cancelQueries({ queryKey: ['folder', parentId] })
    // Snapshot previous value
    const prev = queryClient.getQueryData(['folder', parentId])
    // Optimistically update
    queryClient.setQueryData(['folder', parentId], (old: PagedResult<FileNodeDto>) => ({
      ...old,
      items: old.items.map(item => item.id === id ? { ...item, name } : item),
    }))
    return { prev }
  },
  onError: (_err, _vars, ctx) => {
    // Roll back
    queryClient.setQueryData(['folder', parentId], ctx?.prev)
    toast.error('Rename failed')
  },
  // Don't need to invalidate — WS event will do it
})
```

### 10.5 — Collaborator Presence UI

```typescript
// apps/web/app/components/activity/CollaboratorBadge.tsx
// Shown in PreviewPanel and file details

// List of avatars currently viewing/editing the file
// Tooltip: "Alice is viewing this"
// Max 3 shown, "+N more" overflow badge

// State managed in useRealtime:
// COLLABORATOR_JOIN → add to presence list
// COLLABORATOR_LEAVE → remove from list
```

### 10.6 — Notification Delivery

```typescript
// Server sends WS NOTIFICATION event to user:{userId} room
// Client useRealtime shows toast + invalidates notifications query

// NotificationBell badge count:
const { data: notifications } = useQuery({
  queryKey: ['notifications'],
  queryFn: () => apiClient.notifications.list(),
  refetchInterval: 60_000,  // poll as fallback
})
const unreadCount = notifications?.filter(n => !n.isRead).length ?? 0
```

---

## Deliverables

- [ ] WebSocket connections established on page load
- [ ] File created by another user → appears in folder for all viewers within 100ms
- [ ] File deleted → disappears from all viewers' folders
- [ ] Collaborator presence shown when multiple users view same file
- [ ] Notification bell shows count, center shows list
- [ ] Quota bar updates in real-time as files are uploaded
- [ ] WS reconnects automatically on disconnect

---

---

# Phase 11 — Versioning & Trash

**Duration:** 2–3 days  
**Goal:** File version history (create, restore, delete), full Recycle Bin with 30-day retention + auto-purge.

---

## Checklist

### 11.1 — Version Creation on Upload

When a new file is uploaded to a path where a file already exists (replace action):
```typescript
// FileService.createVersion()
async function createVersion(existingNodeId: string, newStorageKey: string, userId: string) {
  const existing = await db.select().from(fileNodes)
    .where(eq(fileNodes.id, existingNodeId)).get()

  // Archive current version
  await db.insert(fileVersions).values({
    id: generateULID(),
    fileId: existingNodeId,
    versionNumber: existing!.versionCount,
    storageKey: existing!.storageKey!,
    size: existing!.size!,
    checksum: existing!.checksum!,
    uploadedBy: userId,
  })

  // Update file with new content
  await db.update(fileNodes).set({
    storageKey: newStorageKey,
    versionCount: sql`${fileNodes.versionCount} + 1`,
    currentVersionId: null,  // points to latest by convention
    updatedAt: new Date(),
  }).where(eq(fileNodes.id, existingNodeId))

  // Enforce max versions limit
  await pruneVersions(existingNodeId)
}

async function pruneVersions(fileId: string) {
  const MAX = Number(process.env.MAX_VERSIONS_PER_FILE ?? 10)
  const versions = await db.select().from(fileVersions)
    .where(eq(fileVersions.fileId, fileId))
    .orderBy(desc(fileVersions.versionNumber))
    .all()

  const toDelete = versions.slice(MAX)
  for (const v of toDelete) {
    await storageAdapter.delete(v.storageKey)
    await db.delete(fileVersions).where(eq(fileVersions.id, v.id))
  }
}
```

### 11.2 — Version Restore

```typescript
// POST /api/files/:id/versions/:versionId/restore
async function restoreVersion(fileId: string, versionId: string, requesterId: string) {
  const permission = await resolvePermission(fileId, requesterId)
  assertPermission(permission, 'edit')

  const version = await db.select().from(fileVersions)
    .where(and(eq(fileVersions.id, versionId), eq(fileVersions.fileId, fileId))).get()
  if (!version) throw new NotFoundError()

  // Save current as a new version first
  await createVersion(fileId, version.storageKey, requesterId)
  // (The restore itself creates a new version with the restored content)
}
```

### 11.3 — VersionHistoryModal

```typescript
// packages/ui/src/modals/VersionHistoryModal.tsx
// List of versions with: number, date, uploader, size, actions
// Actions per version: Download, Restore, [Delete if owner]
// "Current" badge on latest
// Confirm modal before restore: "Restoring version 2 will save version 3 as a new version"
```

### 11.4 — Recycle Bin

```typescript
// apps/web/app/routes/_layout.trash.tsx

// Shows all trashed items (isTrashed=true)
// Columns: Name | Original location | Date deleted | Size
// Actions: Restore | Delete Permanently
// Bulk: Restore all | Empty recycle bin

// Retention display:
// "This item will be permanently deleted in 23 days"
// (30 - daysSinceTrashedAt)
```

### 11.5 — Auto-Purge Job

```typescript
// apps/server/src/jobs/purgeTrash.ts
// Runs daily at midnight (setInterval 24h or node-cron)

setInterval(async () => {
  const cutoff = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000)
  const stale = await db.select().from(fileNodes)
    .where(and(
      eq(fileNodes.isTrashed, true),
      lt(fileNodes.trashedAt, cutoff),
    )).all()

  for (const node of stale) {
    await fileService.deleteNode(node.id, node.ownerId)  // hard delete
  }

  if (stale.length > 0) {
    console.log(`Auto-purged ${stale.length} items from trash`)
  }
}, 24 * 60 * 60 * 1000)
```

---

## Deliverables

- [ ] Uploading file with same name creates new version automatically
- [ ] Version history modal lists all versions
- [ ] Restore from version creates a new version with restored content
- [ ] Download specific version works
- [ ] Trash shows all deleted items with days-remaining countdown
- [ ] Restore from trash puts item back in original folder
- [ ] Permanently delete removes from DB + storage
- [ ] "Empty Recycle Bin" deletes all trashed items
- [ ] Auto-purge job runs and deletes >30-day items
- [ ] Version pruning enforces MAX_VERSIONS_PER_FILE limit

---

---

# Phase 12 — Polish & Production

**Duration:** 4–5 days  
**Goal:** Thumbnails, notification system, storage quota UI, E2E tests, performance, Windows service setup.

---

## Checklist

### 12.1 — Thumbnail Generation

```bash
bun add sharp
```

See FILE_PIPELINE.md for `ThumbnailService` implementation.

Thumbnail endpoint serves from disk with caching headers:
```typescript
// GET /api/thumbnails/:fileId?size=sm|md|lg
// Cache-Control: public, max-age=86400, immutable
// ETag: based on fileId + size + updatedAt
```

FileCard / FileRow shows thumbnail when available:
```typescript
const thumbnailUrl = file.meta?.hasThumb
  ? `/api/thumbnails/${file.id}?size=md`
  : null

// Lazy loaded: loading="lazy" on <img>
// Fallback: FileTypeIcon while loading or if no thumb
```

### 12.2 — NotificationCenter

```typescript
// apps/web/app/components/notifications/NotificationCenter.tsx
// Popover from NotificationBell
// "Mark all as read" button
// Infinite scroll within popover
// Click notification → navigate to relevant file

// Notification rendering per type:
// share.received: "Alice shared 'Report.pdf' with you"  → click → open file
// file.commented: "Bob commented on 'Design.fig'"       → click → open file + focus comments
// quota.warning:  "You're using 90% of your storage"    → click → settings
// version.created: "New version of 'Doc.docx' uploaded" → click → open version history
```

### 12.3 — Storage Quota UI

```typescript
// Sidebar bottom StorageMeter:
// Real-time update via WS QUOTA_UPDATE events
// Colors: green → yellow (70%) → red (90%)
// Tooltip: "2.34 GB of 5 GB used (46%)"

// Settings page: full quota breakdown
// ┌───────────────────────────────────────────┐
// │  Storage                                  │
// │  ████████████░░░░░░░░  2.34 GB / 5 GB     │
// │                                           │
// │  Documents    1.2 GB   ████               │
// │  Photos       0.9 GB   ███                │
// │  Videos       0.2 GB   █                  │
// │  Other        0.04 GB  ░                  │
// └───────────────────────────────────────────┘
```

### 12.4 — Admin Panel (apps/admin)

Minimal admin for user management and system health:
```
Routes:
  /admin                → Dashboard (user count, total files, storage used)
  /admin/users          → User list, search, quota adjustment, ban
  /admin/files          → All files cross-user search (admin only)
  /admin/jobs           → Thumbnail queue status, cleanup job last run
  /admin/settings       → Default quota, max versions, trash retention
```

### 12.5 — E2E Tests (Playwright)

```typescript
// tests/e2e/auth.spec.ts
test('user can register and login', async ({ page }) => {
  await page.goto('/auth/register')
  await page.fill('[name=email]', 'e2e@test.com')
  await page.fill('[name=password]', 'testpassword123')
  await page.fill('[name=displayName]', 'E2E User')
  await page.click('button[type=submit]')
  await expect(page).toHaveURL('/')
})

// tests/e2e/upload.spec.ts
test('user can upload a file', async ({ page }) => {
  await loginAs(page, 'test@example.com')
  const filePath = path.join(__dirname, 'fixtures/test.pdf')
  await page.setInputFiles('input[type=file]', filePath)
  await expect(page.getByText('test.pdf')).toBeVisible({ timeout: 10000 })
})

// tests/e2e/share.spec.ts
test('shared link is accessible without login', async ({ page, context }) => {
  const shareUrl = await createShareLink('test-file-id', 'anyone', 'view')
  const incognito = await context.newPage()
  await incognito.goto(shareUrl)
  await expect(incognito.getByRole('button', { name: 'Download' })).toBeVisible()
})
```

Test scenarios to cover:
- Auth: register, login, logout, refresh
- File ops: upload, rename, move, copy, delete, restore
- Folders: create, color, nest, breadcrumb
- Sharing: create link, test access, revoke
- Search: find by name, filter by type
- Preview: open image, PDF, video
- Versions: upload new version, restore old
- Trash: delete → restore → permanent delete

### 12.6 — Performance Optimizations

**Bundle splitting:**
```typescript
// vite.config.ts
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        'react-vendor':  ['react', 'react-dom', 'react-router'],
        'query-vendor':  ['@tanstack/react-query'],
        'ui-vendor':     ['framer-motion', '@floating-ui/react'],
        'pdf-viewer':    ['react-pdf'],
        'code-viewer':   ['shiki'],
      }
    }
  }
}
```

**Query optimization:**
- `staleTime: 30_000` on folder listings (avoid refetch on focus)
- `gcTime: 5 * 60 * 1000` — keep unused queries in cache 5 min
- `placeholderData: keepPreviousData` on pagination

**Image optimization:**
- `loading="lazy"` on all thumbnails
- Thumbnail sizes matched to display size (sm for list rows, md for cards)
- WebP format

**SQLite indexes:** All defined in schema.ts (see DATA_MODEL.md).

**DB connection pool:** For concurrent requests, use `better-sqlite3`'s synchronous API carefully — Bun runs handlers concurrently but SQLite writes serialize. Use WAL mode for read concurrency.

### 12.7 — Windows Service Setup

Using **NSSM** (Non-Sucking Service Manager):

```bat
REM install-service.bat
nssm install CloudDrive "C:\Program Files\Bun\bun.exe"
nssm set CloudDrive AppParameters "run C:\CloudDrive\apps\server\dist\index.js"
nssm set CloudDrive AppDirectory "C:\CloudDrive"
nssm set CloudDrive AppEnvironmentExtra "NODE_ENV=production" "PORT=3001"
nssm set CloudDrive DisplayName "CloudDrive File Service"
nssm set CloudDrive Description "CloudDrive HTTP + WebSocket server"
nssm set CloudDrive Start SERVICE_AUTO_START
nssm start CloudDrive
```

### 12.8 — Environment / Config Validation

Validate required env vars on server startup:
```typescript
// apps/server/src/config.ts
import { z } from 'zod/v4'

const configSchema = z.object({
  PORT:           z.coerce.number().default(3001),
  DATABASE_URL:   z.string().min(1),
  JWT_SECRET:     z.string().min(32),
  STORAGE_ROOT:   z.string().min(1),
  TEMP_DIR:       z.string().min(1),
  CACHE_DRIVER:   z.enum(['memory', 'redis']).default('memory'),
  REDIS_URL:      z.string().optional(),
  NODE_ENV:       z.enum(['development', 'production', 'test']).default('development'),
})

export const config = configSchema.parse(process.env)
```

### 12.9 — Error Monitoring

```typescript
// Global error handler (Bun.serve error hook)
// Log to structured JSON: timestamp, level, message, stack, requestId

// Client: React ErrorBoundary for each major section
// Logs errors to /api/errors (internal endpoint, not user-visible)
```

### 12.10 — Keyboard Shortcuts Help Modal

```
?  →  Open this modal

Navigation:
  G then H   →  Go to Home
  G then F   →  Go to My Files
  G then S   →  Go to Shared
  G then T   →  Go to Trash
  Ctrl+F     →  Focus search

File operations (with selection):
  F2         →  Rename selected
  Delete     →  Move to trash
  Ctrl+A     →  Select all
  Ctrl+C     →  Copy (to clipboard buffer)
  Ctrl+X     →  Cut
  Ctrl+V     →  Paste
  Escape     →  Clear selection / Close modal

Views:
  Ctrl+1     →  Grid view
  Ctrl+2     →  List view
  Ctrl+3     →  Tiles view
  ?          →  Toggle this help
```

---

## Final Deliverables

- [ ] Thumbnails generated for images, PDFs, videos
- [ ] NotificationCenter with all notification types
- [ ] Storage quota breakdown on settings page
- [ ] All 40+ E2E test scenarios passing
- [ ] Lighthouse score > 85 on Files page
- [ ] Bundle size < 300KB initial JS (gzipped)
- [ ] Windows Service setup documented + install script
- [ ] Environment validation prevents misconfigured startup
- [ ] Keyboard shortcuts modal
- [ ] Admin panel with user management
- [ ] Production build creates a single distributable artifact

---

## Production Checklist

Before marking v1.0 complete:

- [ ] All E2E tests pass on clean Windows install
- [ ] SQLite file survives server restart (WAL checkpoint)
- [ ] Upload resume works after simulated network drop
- [ ] Share links work from incognito window
- [ ] Auth tokens expire and refresh correctly (test with short expiry)
- [ ] Trash auto-purge verified (set to 1 minute for test, check job runs)
- [ ] Storage quota correctly blocks uploads over limit
- [ ] WebSocket reconnects after server restart
- [ ] All Windows-reserved filename inputs are rejected
- [ ] No memory leaks in a 24-hour soak test (upload 1000 files, monitor heap)

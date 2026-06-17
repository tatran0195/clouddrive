# System Architecture Overview

## Monorepo Structure

```
clouddrive/                          # Turborepo root
├── apps/
│   ├── web/                         # Main React Router v7 SSR app (user-facing)
│   ├── admin/                       # Admin dashboard (separate RR7 app)
│   └── server/                      # Bun HTTP server (API + WebSocket + file handling)
│
├── packages/
│   ├── @clouddrive/ui/              # Design system — all shared components
│   ├── @clouddrive/tokens/          # Design tokens (CSS + TS constants)
│   ├── @clouddrive/db/              # Drizzle schema + migrations + query helpers
│   ├── @clouddrive/auth/            # Auth primitives (session, JWT, OAuth)
│   ├── @clouddrive/storage/         # File storage abstraction layer
│   ├── @clouddrive/search/          # Orama search index wrapper
│   ├── @clouddrive/realtime/        # WebSocket client/server shared types
│   ├── @clouddrive/validations/     # Zod v4 schemas (shared across apps + server)
│   ├── @clouddrive/config/          # Shared tsconfig, biome, vite configs
│   └── @clouddrive/types/           # Shared TypeScript types (no runtime deps)
│
├── turbo.json                       # Pipeline definition
├── biome.json                       # Root Biome config
├── package.json                     # Bun workspaces root
└── bunfig.toml                      # Bun config
```

---

## Application Architecture

### `apps/web` — React Router v7 SSR App

```
apps/web/
├── app/
│   ├── root.tsx                     # Root layout, global providers
│   ├── entry.client.tsx
│   ├── entry.server.tsx
│   │
│   ├── routes/
│   │   ├── _layout.tsx              # Authenticated shell (sidebar + topbar)
│   │   ├── _layout._index.tsx       # Home (recent files, recommendations)
│   │   ├── _layout.files.tsx        # My Files root
│   │   ├── _layout.files.$path.tsx  # Folder drill-down (dynamic segment)
│   │   ├── _layout.shared.tsx       # Shared with me
│   │   ├── _layout.shared-by-me.tsx # Items I've shared
│   │   ├── _layout.photos.tsx       # Photos/Media gallery
│   │   ├── _layout.favorites.tsx    # Starred items
│   │   ├── _layout.people.tsx       # People tab
│   │   ├── _layout.trash.tsx        # Recycle Bin
│   │   ├── _layout.search.tsx       # Search results page
│   │   │
│   │   ├── preview.$fileId.tsx      # Full-screen file preview (modal route)
│   │   ├── share.$token.tsx         # Public share link landing
│   │   │
│   │   ├── auth.login.tsx
│   │   ├── auth.logout.tsx
│   │   └── auth.callback.tsx
│   │
│   ├── components/
│   │   ├── shell/                   # AppShell, Sidebar, Topbar, Breadcrumb
│   │   ├── file-grid/               # FileGrid, FileCard, FileTile, FileRow
│   │   ├── file-tree/               # FolderTree (recursive), TreeNode
│   │   ├── toolbar/                 # ContextualToolbar, BulkActionBar
│   │   ├── modals/                  # ShareModal, RenameModal, MoveModal, etc.
│   │   ├── upload/                  # DropZone, UploadQueue, ProgressBar
│   │   ├── preview/                 # PreviewPanel, ImageViewer, PDFViewer
│   │   ├── search/                  # SearchBar, SearchResults, FilterPanel
│   │   ├── activity/                # ActivityFeed, CollaboratorBadge
│   │   └── notifications/           # NotificationCenter, ToastStack
│   │
│   ├── stores/                      # Zustand stores
│   │   ├── selection.store.ts       # Multi-select state
│   │   ├── upload.store.ts          # Upload queue + progress
│   │   ├── layout.store.ts          # View mode (grid/list/tiles), sidebar state
│   │   ├── clipboard.store.ts       # Cut/copy state
│   │   └── notification.store.ts
│   │
│   ├── hooks/
│   │   ├── useFileOps.ts            # File operation mutations (rename, move, etc.)
│   │   ├── useSelection.ts          # Selection helpers
│   │   ├── useDnd.ts                # Drag-and-drop (file tree + upload)
│   │   ├── useUpload.ts             # tus resumable upload
│   │   ├── useRealtime.ts           # WebSocket subscription
│   │   └── useSearch.ts
│   │
│   ├── lib/
│   │   ├── api.ts                   # Typed fetch client (wraps server API)
│   │   ├── format.ts                # Date, size, mime formatters
│   │   └── icons.ts                 # File-type → icon mapping
│   │
│   └── styles/
│       ├── globals.css              # @theme tokens + base reset
│       └── animations.css           # Motion tokens
│
├── vite.config.ts
├── react-router.config.ts
└── package.json
```

### `apps/server` — Bun HTTP Server

```
apps/server/
├── src/
│   ├── index.ts                     # Bun.serve entry, route registration
│   ├── router.ts                    # Path-based routing table
│   │
│   ├── middleware/
│   │   ├── auth.ts                  # JWT validation, session attach
│   │   ├── cors.ts
│   │   ├── rateLimit.ts             # In-memory rate limiter (Redis-switchable)
│   │   └── logger.ts                # Structured logging
│   │
│   ├── routes/
│   │   ├── auth/                    # login, logout, refresh, oauth callback
│   │   ├── files/                   # CRUD, move, copy, bulk ops
│   │   ├── folders/                 # Create, rename, color, permissions
│   │   ├── upload/                  # tus protocol handler
│   │   ├── download/                # Streaming download, zip of selection
│   │   ├── share/                   # Link generation, permission management
│   │   ├── search/                  # Query Orama index
│   │   ├── activity/                # Activity events per item
│   │   ├── notifications/           # User notification stream
│   │   ├── thumbnails/              # sharp-generated thumbnail service
│   │   └── ws/                      # WebSocket upgrade handler
│   │
│   ├── services/
│   │   ├── FileService.ts           # Core file operations
│   │   ├── FolderService.ts
│   │   ├── ShareService.ts
│   │   ├── SearchService.ts
│   │   ├── ThumbnailService.ts      # sharp pipeline
│   │   ├── ActivityService.ts
│   │   ├── QuotaService.ts
│   │   └── NotificationService.ts
│   │
│   ├── cache/
│   │   ├── interface.ts             # ICacheStore interface
│   │   ├── memory.ts                # Map-based in-memory impl
│   │   └── redis.ts                 # Redis impl (ioredis) — swap via env
│   │
│   └── ws/
│       ├── hub.ts                   # Connection registry
│       ├── handlers.ts              # Message dispatch
│       └── broadcaster.ts           # Room-based broadcast
│
└── package.json
```

---

## Data Flow Diagrams

### File Upload Flow

```
Browser
  │
  ├─ 1. POST /api/upload/create  →  Server creates tus upload session
  │                                  Returns: uploadId, offset
  │
  ├─ 2. PATCH /api/upload/{id}   →  Chunked upload (1MB chunks)
  │      (repeated until EOF)        Server: writes to temp dir
  │
  ├─ 3. POST /api/upload/{id}/complete
  │                                  Server:
  │                                    ① Move temp → storage path
  │                                    ② Insert FileRecord to DB
  │                                    ③ Queue thumbnail job
  │                                    ④ Index in Orama
  │                                    ⑤ Broadcast WS event to room
  │
  └─ 4. WS event → all clients in folder room → UI invalidates query
```

### File Tree Fetch Flow

```
Route loader (server-side)
  │
  ├─ db.query: SELECT files WHERE parent_id = ? AND owner_id = ?
  │            ORDER BY is_folder DESC, name ASC
  │            LIMIT 200
  │
  ├─ Merge with in-memory share grants (ICacheStore)
  │
  └─ Return: { items[], breadcrumbs[], quota }

Client
  ├─ TanStack Query hydration from loader data
  ├─ Infinite scroll: cursor-based pagination
  └─ Optimistic updates for move/rename/delete
```

### WebSocket Room Model

```
Rooms:
  folder:{folderId}    — all clients viewing this folder
  file:{fileId}        — all clients with file open/previewing
  user:{userId}        — personal notification channel

Events (server → client):
  FILE_CREATED         { parentId, file }
  FILE_DELETED         { parentId, fileId }
  FILE_RENAMED         { fileId, name }
  FILE_MOVED           { fileId, fromParent, toParent }
  UPLOAD_COMPLETE      { parentId, file }
  COLLABORATOR_JOIN    { fileId, user }
  COLLABORATOR_LEAVE   { fileId, userId }
  NOTIFICATION         { type, payload }
  QUOTA_UPDATE         { used, total }
```

---

## Caching Architecture

```typescript
// packages/@clouddrive/server/src/cache/interface.ts
export interface ICacheStore {
  get<T>(key: string): Promise<T | null>
  set<T>(key: string, value: T, ttlSeconds?: number): Promise<void>
  del(key: string): Promise<void>
  invalidate(pattern: string): Promise<void>
}

// Switch via env:  CACHE_DRIVER=memory | redis
```

**What's cached:**
| Key pattern | TTL | Content |
|-------------|-----|---------|
| `user:{id}:session` | 7d | Session payload |
| `folder:{id}:children` | 30s | Folder listing (invalidated on mutation) |
| `file:{id}:meta` | 60s | File metadata |
| `share:{token}` | 5m | Share link permissions |
| `quota:{userId}` | 30s | Used/total storage |
| `search:recent:{userId}` | 1h | Recent search terms |

---

## Security Model

```
Authentication:  JWT (oslo) — access token (15min) + refresh (7d)
Authorization:   Permission check on every route handler

Permission hierarchy:
  OWNER    → full control
  EDITOR   → read + write, no delete, no share management
  VIEWER   → read-only
  NONE     → no access (explicit deny)

Inheritance:
  Folder permissions cascade to children UNLESS child has explicit grant
  Share links carry their own permission scope, checked separately

Windows path safety:
  All file paths sanitized server-side:
    - Reject path traversal (../)
    - Normalize to forward slashes
    - Enforce max path length (260 chars for Win32 compat)
    - Block reserved names: CON, PRN, AUX, NUL, COM1..9, LPT1..9
    - Strip characters: \ / : * ? " < > |
```

---

## Storage Layout (Windows filesystem)

```
C:\CloudDrive\data\
  ├── storage\
  │   └── {userId}\                  # Per-user storage root
  │       ├── {fileId}.bin           # Content — opaque binary, keyed by UUID
  │       └── thumbs\
  │           └── {fileId}_{size}.webp
  │
  ├── temp\                          # Resumable upload temp dir (auto-cleaned)
  │   └── uploads\
  │       └── {uploadId}\
  │           └── chunks\
  │
  └── db\
      ├── clouddrive.db              # Main SQLite DB
      └── search.db                  # Orama persisted index (optional)
```

**Design rationale:** Files stored by opaque UUID, not by path. The database is the source of truth for names, structure, and permissions. This eliminates path-collision bugs and makes rename/move O(1) DB operations (no filesystem move needed for pure renames).

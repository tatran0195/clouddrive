# CloudDrive — OneDrive Clone · Master Document

> Deep-analysis clone of Microsoft OneDrive (2025 edition) using React Router v7, React 19, Vite 8, Bun, Turborepo, Zod v4, and Tailwind CSS v4 with a custom Mantine-aligned design system.  
> **Target: Windows-only, no Docker, no cross-platform concern.**

---

## Document Index

| File | Purpose |
|------|---------|
| `README.md` | This file — overview & navigation |
| `architecture/SYSTEM_OVERVIEW.md` | Full system architecture, monorepo structure, data flow |
| `architecture/TECH_DECISIONS.md` | Stack rationale, trade-offs, rejected alternatives |
| `architecture/DATA_MODEL.md` | Core entities, DB schema, file-tree model |
| `architecture/AUTH_FLOW.md` | Authentication, sessions, permissions model |
| `architecture/FILE_PIPELINE.md` | Upload pipeline, chunked transfer, thumbnails, indexing |
| `architecture/REALTIME.md` | WebSocket / SSE strategy for live collaboration |
| `design-system/DESIGN_TOKENS.md` | Token layer — colors, spacing, typography, motion |
| `design-system/COMPONENT_CATALOG.md` | All UI components, variants, usage rules |
| `design-system/THEMING.md` | Light/dark mode, CSS variable strategy |
| `api/API_SPEC.md` | REST + tRPC contract for all major resources |
| `packages/PACKAGE_GRAPH.md` | Turborepo workspace dependency graph |
| `phases/PHASE_OVERVIEW.md` | 12-phase roadmap summary |
| `phases/PHASE_01.md` — `PHASE_12.md` | Detailed per-phase specs |

---

## Project Name Convention

Internal codename: **`@clouddrive/*`**  
Repo root: `clouddrive/`

---

## Feature Parity Target (OneDrive 2025)

### Core File Management
- [x] File/folder tree (hierarchical, infinite nesting)
- [x] Drag-and-drop upload (chunked, resumable)
- [x] Multi-select with bulk operations
- [x] Rename, move, copy, delete, restore from trash
- [x] Folder color customization (synced across views)
- [x] Favorites (starred items, cross-view sync)
- [x] File versioning (up to N versions per file)
- [x] Context menu (right-click) with full operation set

### Views & Navigation
- [x] **Home** — Recent files, AI recommendations panel
- [x] **My Files** — Full tree explorer (list / grid / tiles)
- [x] **Shared** — Items shared with me + items I shared
- [x] **Photos** — Media gallery with Moments grouping
- [x] **Recycle Bin** — Soft-delete with 30-day retention
- [x] **Favorites** — Starred files/folders
- [x] **People** — Files organized by collaborator
- [x] **Quick Access** — Pinned locations

### Sharing & Permissions
- [x] Share with specific people (email)
- [x] Link sharing: Anyone / Organization / Specific people
- [x] Permission levels: View / Edit / Owner
- [x] Link expiration dates
- [x] Password-protected links
- [x] Permission inheritance model (folder → children)
- [x] Stop sharing / revoke access

### Search
- [x] Full-text search across file names + content
- [x] Filter by: type, size, date modified, shared by
- [x] Sort: name, date, size, type
- [x] Search within folder scope
- [x] Recent searches

### Preview & Office Integration
- [x] In-browser preview: PDF, images, video, audio, text
- [x] Office document viewer (WOPI-compatible stub)
- [x] Media viewer with slideshow
- [x] Zoom, rotate for images

### Collaboration
- [x] Real-time co-editing indicator (who's viewing/editing)
- [x] Activity feed per file/folder
- [x] Comments on files
- [x] Notifications (in-app)

### Offline / Sync (Web)
- [x] Mark files for offline availability (IndexedDB cache)
- [x] Sync status indicators
- [x] Conflict resolution UI

### Settings
- [x] Storage quota display
- [x] Notification preferences
- [x] Connected apps
- [x] Version history management

---

## Technology Stack Summary

```
Frontend:   React 19 + React Router v7 (SSR mode) + Vite 8
Runtime:    Bun v1.x (runtime + package manager)
Monorepo:   Turborepo v2
UI:         Tailwind CSS v4 + custom design system (Mantine-aligned)
Validation: Zod v4
State:      Zustand v5 + TanStack Query v5
DB:         better-sqlite3 (dev) / SQLite via Bun (prod-local)
ORM:        Drizzle ORM v0.40+
Cache:      In-memory (Map-based) → Redis-switchable interface
Auth:       oslo + Arctic (OAuth2) + JWT sessions
File:       tus-js-client (resumable upload) + sharp (thumbnails)
Realtime:   Bun native WebSocket
Search:     Orama (in-process full-text)
Testing:    Vitest + Playwright
Lint/Fmt:   Biome v2
```

---

## Quick Start (after full implementation)

```bash
# Clone and install
git clone https://github.com/you/clouddrive
cd clouddrive
bun install

# Dev (all apps in parallel via Turborepo)
bun run dev

# Build
bun run build

# DB migrate
bun run db:migrate

# Test
bun run test
```

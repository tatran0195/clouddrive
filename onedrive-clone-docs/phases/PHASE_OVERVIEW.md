# Implementation Phases — Overview

## Roadmap Summary

| Phase | Name | Duration | Deliverable |
|-------|------|----------|-------------|
| 01 | Monorepo Foundation | 3–4 days | Turborepo scaffold, all packages stubbed, dev pipeline running |
| 02 | Design System Core | 4–5 days | Token layer, 15 primitive components, Storybook/Vitest |
| 03 | Auth System | 3–4 days | Login/register/logout, JWT + refresh, OAuth2 stubs |
| 04 | Database & Core API | 4–5 days | Drizzle schema, SQLite, CRUD endpoints for files/folders |
| 05 | File Upload Pipeline | 4–5 days | tus server, chunked upload, DropZone UI, UploadQueue |
| 06 | File Explorer UI | 5–6 days | AppShell, Sidebar, FileGrid (3 modes), ContextMenu, Toolbar |
| 07 | Search & Navigation | 3–4 days | Orama indexing, SearchBar, filters, breadcrumbs, Recent/Favorites |
| 08 | Sharing & Permissions | 4–5 days | ShareModal, link generation, permission inheritance, People tab |
| 09 | File Preview | 3–4 days | Image/PDF/Video viewer, PreviewPanel slide-out |
| 10 | Realtime & Collaboration | 3–4 days | WebSocket hub, live folder sync, collaborator presence |
| 11 | Versioning & Trash | 2–3 days | Version history, restore, Recycle Bin, permanent delete |
| 12 | Polish & Production | 4–5 days | Thumbnails, notifications, quota UI, perf, E2E tests |

**Total estimated: ~46–59 developer-days**

---

## Phase Dependency Graph

```
Phase 01 (Foundation)
    │
    ├──► Phase 02 (Design System)
    │         │
    │         └──► Phase 06 (File Explorer UI) ──────────────┐
    │                                                          │
    ├──► Phase 03 (Auth)                                      │
    │         │                                               │
    │         └──► Phase 04 (Database & Core API) ───────────┤
    │                   │                                     │
    │                   ├──► Phase 05 (Upload Pipeline) ──── ┤
    │                   │                                     │
    │                   ├──► Phase 07 (Search) ────────────── ┤
    │                   │                                     │
    │                   ├──► Phase 08 (Sharing) ───────────── ┤
    │                   │                                     │
    │                   ├──► Phase 09 (Preview) ─────────────►┤
    │                   │                                     │
    │                   └──► Phase 10 (Realtime) ────────────►┤
    │                                                          │
    │              Phase 11 (Versioning & Trash) ─────────────┤
    │                                                          │
    └─────────────────────────────────────────────────────────►Phase 12 (Polish)
```

---

## Definition of Done (per phase)

Each phase is "done" when:
1. All TypeScript compiles without errors (`turbo typecheck`)
2. All unit tests pass (`turbo test`)
3. Biome lint passes with zero errors (`turbo lint`)
4. The feature is manually testable end-to-end in dev mode
5. The phase-specific E2E test scenarios pass (added in Phase 12 but defined per-phase)

---

## Parallel Work Opportunities

After Phase 04 completes, these can run in parallel:
- Phase 05 (Upload) + Phase 07 (Search)
- Phase 06 (UI) can begin after Phase 02

After Phase 06 + 05 complete:
- Phase 08 (Sharing) + Phase 09 (Preview) can run in parallel

Phase 10 (Realtime) is best started after Phase 04 + 05 (needs stable file events).
Phase 11 (Versioning) only needs Phase 04.
Phase 12 ties everything together.

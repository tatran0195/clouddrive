# Client-Side Architecture: API Client, Stores & Hooks

## Typed API Client

```typescript
// apps/web/app/lib/api.ts
// Typed fetch wrapper — mirrors all server endpoints as TypeScript functions

import type {
  UserDto, FileNodeDto, ShareGrantDto, FileVersionDto,
  NotificationDto, PagedResult, SearchResultDto, BreadcrumbDto,
  ActivityEventDto,
} from '@clouddrive/types'

// ─── Base fetch with auth ────────────────────────────────────────────────────

let accessToken: string | null = null

export function setAccessToken(token: string | null) {
  accessToken = token
}

async function apiFetch<T>(
  path: string,
  options: RequestInit & { params?: Record<string, string | number | boolean | undefined> } = {},
): Promise<T> {
  const { params, ...init } = options

  let url = path
  if (params) {
    const search = new URLSearchParams()
    for (const [k, v] of Object.entries(params)) {
      if (v !== undefined) search.set(k, String(v))
    }
    const qs = search.toString()
    if (qs) url += `?${qs}`
  }

  const headers = new Headers(init.headers)
  headers.set('Content-Type', 'application/json')
  if (accessToken) headers.set('Authorization', `Bearer ${accessToken}`)

  const res = await fetch(url, { ...init, headers, credentials: 'include' })

  if (res.status === 401) {
    const isExpired = res.headers.get('X-Token-Expired') === 'true'
    if (isExpired) {
      const refreshed = await refreshTokens()
      if (refreshed) {
        // Retry with new token
        headers.set('Authorization', `Bearer ${accessToken}`)
        const retry = await fetch(url, { ...init, headers, credentials: 'include' })
        if (retry.ok) return retry.json() as Promise<T>
      }
    }
    // Clear auth + redirect to login
    setAccessToken(null)
    window.location.href = '/auth/login'
    throw new Error('Unauthorized')
  }

  if (!res.ok) {
    const error = await res.json().catch(() => ({ code: 'UNKNOWN', message: res.statusText }))
    throw Object.assign(new Error(error.message), { status: res.status, code: error.code, details: error.details })
  }

  if (res.status === 204) return undefined as T
  return res.json() as Promise<T>
}

async function refreshTokens(): Promise<boolean> {
  try {
    const res = await fetch('/api/auth/refresh', {
      method: 'POST',
      credentials: 'include',
    })
    if (!res.ok) return false
    const { accessToken: newToken } = await res.json()
    setAccessToken(newToken)
    return true
  } catch {
    return false
  }
}

// ─── Namespaced API ──────────────────────────────────────────────────────────

export const api = {
  auth: {
    login: (body: { email: string; password: string }) =>
      apiFetch<{ accessToken: string; user: UserDto }>('/api/auth/login', {
        method: 'POST', body: JSON.stringify(body),
      }),
    register: (body: { email: string; password: string; displayName: string }) =>
      apiFetch<{ accessToken: string; user: UserDto }>('/api/auth/register', {
        method: 'POST', body: JSON.stringify(body),
      }),
    logout: () =>
      apiFetch<void>('/api/auth/logout', { method: 'POST' }),
    me: () =>
      apiFetch<UserDto>('/api/auth/me'),
  },

  files: {
    list: (params: {
      parentId?: string | null
      cursor?:   string
      limit?:    number
      sort?:     string
      order?:    string
      type?:     'file' | 'folder'
    }) =>
      apiFetch<PagedResult<FileNodeDto>>('/api/files', { params: {
        ...params,
        parentId: params.parentId ?? undefined,
      }}),

    recent: (limit = 20) =>
      apiFetch<FileNodeDto[]>('/api/files/recent', { params: { limit } }),

    favorites: (params?: { cursor?: string; limit?: number }) =>
      apiFetch<PagedResult<FileNodeDto>>('/api/files/favorites', { params }),

    trash: (params?: { cursor?: string; limit?: number }) =>
      apiFetch<PagedResult<FileNodeDto>>('/api/files/trash', { params }),

    get: (id: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}`),

    breadcrumbs: (id: string) =>
      apiFetch<BreadcrumbDto[]>(`/api/files/${id}/breadcrumbs`),

    activity: (id: string, params?: { cursor?: string; limit?: number }) =>
      apiFetch<PagedResult<ActivityEventDto>>(`/api/files/${id}/activity`, { params }),

    versions: (id: string) =>
      apiFetch<FileVersionDto[]>(`/api/files/${id}/versions`),

    createFolder: (body: { parentId: string | null; name: string; color?: string }) =>
      apiFetch<FileNodeDto>('/api/files', {
        method: 'POST', body: JSON.stringify({ ...body, type: 'folder' }),
      }),

    rename: (id: string, name: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}`, {
        method: 'PATCH', body: JSON.stringify({ name }),
      }),

    move: (id: string, targetParentId: string | null) =>
      apiFetch<FileNodeDto>(`/api/files/${id}/move`, {
        method: 'POST', body: JSON.stringify({ targetParentId }),
      }),

    copy: (id: string, targetParentId: string | null, name?: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}/copy`, {
        method: 'POST', body: JSON.stringify({ targetParentId, name }),
      }),

    trash: (id: string) =>
      apiFetch<void>(`/api/files/${id}`, { method: 'DELETE' }),

    deletePermanent: (id: string) =>
      apiFetch<void>(`/api/files/${id}/permanent`, { method: 'DELETE' }),

    restore: (id: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}/restore`, { method: 'POST' }),

    favorite: (id: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}/favorite`, { method: 'POST' }),

    unfavorite: (id: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}/favorite`, { method: 'DELETE' }),

    setColor: (id: string, color: string) =>
      apiFetch<FileNodeDto>(`/api/files/${id}`, {
        method: 'PATCH', body: JSON.stringify({ color }),
      }),

    bulkDelete: (ids: string[]) =>
      apiFetch<{ deleted: number }>('/api/files/bulk/delete', {
        method: 'POST', body: JSON.stringify({ ids }),
      }),

    bulkMove: (ids: string[], targetParentId: string) =>
      apiFetch<{ moved: number }>('/api/files/bulk/move', {
        method: 'POST', body: JSON.stringify({ ids, targetParentId }),
      }),

    bulkRestore: (ids: string[]) =>
      apiFetch<{ restored: number }>('/api/files/bulk/restore', {
        method: 'POST', body: JSON.stringify({ ids }),
      }),

    downloadUrl: (id: string) => `/api/files/${id}/download`,
  },

  shares: {
    list: (nodeId: string) =>
      apiFetch<ShareGrantDto[]>(`/api/files/${nodeId}/shares`),

    create: (nodeId: string, body: {
      email?:      string
      permission:  'view' | 'edit'
      linkScope?:  'anyone' | 'organization' | 'specific'
      password?:   string
      expiresAt?:  string
    }) =>
      apiFetch<ShareGrantDto>(`/api/files/${nodeId}/shares`, {
        method: 'POST', body: JSON.stringify(body),
      }),

    update: (nodeId: string, grantId: string, body: {
      permission?: 'view' | 'edit'
      expiresAt?:  string | null
      isActive?:   boolean
    }) =>
      apiFetch<ShareGrantDto>(`/api/files/${nodeId}/shares/${grantId}`, {
        method: 'PATCH', body: JSON.stringify(body),
      }),

    remove: (nodeId: string, grantId: string) =>
      apiFetch<void>(`/api/files/${nodeId}/shares/${grantId}`, { method: 'DELETE' }),

    resolvePublic: (token: string) =>
      apiFetch<{ node: FileNodeDto; grant: ShareGrantDto } | { status: 'expired' | 'not-found' | 'needs-password' }>(
        `/api/share/${token}`
      ),

    verifyPassword: (token: string, password: string) =>
      apiFetch<{ accessToken: string }>(`/api/share/${token}/verify`, {
        method: 'POST', body: JSON.stringify({ password }),
      }),
  },

  search: {
    query: (params: {
      q:        string
      type?:    'file' | 'folder'
      mime?:    string
      after?:   string
      before?:  string
      minSize?: number
      maxSize?: number
      limit?:   number
    }) =>
      apiFetch<SearchResultDto>('/api/search', { params }),

    recent: () =>
      apiFetch<string[]>('/api/search/recent'),

    clearRecent: () =>
      apiFetch<void>('/api/search/recent', { method: 'DELETE' }),
  },

  notifications: {
    list: () =>
      apiFetch<NotificationDto[]>('/api/notifications'),

    readAll: () =>
      apiFetch<void>('/api/notifications/read-all', { method: 'POST' }),

    markRead: (id: string) =>
      apiFetch<NotificationDto>(`/api/notifications/${id}/read`, { method: 'PATCH' }),

    remove: (id: string) =>
      apiFetch<void>(`/api/notifications/${id}`, { method: 'DELETE' }),
  },

  user: {
    quota: () =>
      apiFetch<{ used: number; total: number }>('/api/users/me/quota'),

    update: (body: { displayName?: string; avatarUrl?: string }) =>
      apiFetch<UserDto>('/api/users/me', {
        method: 'PATCH', body: JSON.stringify(body),
      }),

    sessions: () =>
      apiFetch<Array<{ id: string; userAgent: string; ipAddress: string; createdAt: string }>>(
        '/api/users/me/sessions'
      ),

    revokeSession: (id: string) =>
      apiFetch<void>(`/api/users/me/sessions/${id}`, { method: 'DELETE' }),
  },
}
```

---

## TanStack Query Keys

```typescript
// apps/web/app/lib/query-keys.ts
// Centralized query key factory — prevents typos and enables targeted invalidation

export const qk = {
  // Files
  folder:      (parentId: string | null)  => ['folder', parentId] as const,
  file:        (id: string)               => ['file', id] as const,
  breadcrumbs: (id: string)               => ['breadcrumbs', id] as const,
  recent:      ()                         => ['recent'] as const,
  favorites:   ()                         => ['favorites'] as const,
  trash:       ()                         => ['trash'] as const,
  activity:    (id: string)               => ['activity', id] as const,
  versions:    (id: string)               => ['versions', id] as const,

  // Shares
  shares:      (nodeId: string)           => ['shares', nodeId] as const,
  people:      ()                         => ['people'] as const,

  // Search
  search:      (q: string, filters: any)  => ['search', q, filters] as const,
  searchRecent: ()                        => ['search-recent'] as const,

  // User
  quota:       ()                         => ['quota'] as const,
  user:        ()                         => ['user'] as const,
  sessions:    ()                         => ['sessions'] as const,

  // Notifications
  notifications: ()                       => ['notifications'] as const,
}
```

---

## All Zustand Stores

### `apps/web/app/stores/layout.store.ts`

```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'
import type { ViewMode, SortField, SortOrder } from '@clouddrive/types'

interface LayoutStore {
  viewMode:           ViewMode
  sortField:          SortField
  sortOrder:          SortOrder
  sidebarCollapsed:   boolean
  detailsPanelOpen:   boolean
  detailsNodeId:      string | null

  setViewMode:       (mode: ViewMode) => void
  setSortField:      (field: SortField) => void
  toggleSortOrder:   () => void
  toggleSidebar:     () => void
  toggleDetailsPanel: (nodeId?: string) => void
  closeDetailsPanel: () => void
}

export const useLayoutStore = create<LayoutStore>()(
  persist(
    (set, get) => ({
      viewMode:          'grid',
      sortField:         'name',
      sortOrder:         'asc',
      sidebarCollapsed:  false,
      detailsPanelOpen:  false,
      detailsNodeId:     null,

      setViewMode:       (viewMode) => set({ viewMode }),
      setSortField:      (sortField) => set({ sortField }),
      toggleSortOrder:   () => set(s => ({ sortOrder: s.sortOrder === 'asc' ? 'desc' : 'asc' })),
      toggleSidebar:     () => set(s => ({ sidebarCollapsed: !s.sidebarCollapsed })),

      toggleDetailsPanel: (nodeId) => set(s => {
        if (nodeId && s.detailsNodeId === nodeId && s.detailsPanelOpen) {
          return { detailsPanelOpen: false, detailsNodeId: null }
        }
        return { detailsPanelOpen: true, detailsNodeId: nodeId ?? s.detailsNodeId }
      }),

      closeDetailsPanel:  () => set({ detailsPanelOpen: false, detailsNodeId: null }),
    }),
    {
      name: 'clouddrive-layout',
      partialMerge: true,
      // Only persist UI prefs, not panel state
      partialize: (s) => ({
        viewMode: s.viewMode,
        sortField: s.sortField,
        sortOrder: s.sortOrder,
        sidebarCollapsed: s.sidebarCollapsed,
      }),
    },
  ),
)
```

### `apps/web/app/stores/selection.store.ts`

```typescript
import { create } from 'zustand'

interface SelectionStore {
  selectedIds:    Set<string>
  lastSelectedId: string | null
  anchorId:       string | null   // shift-click anchor

  select:         (id: string) => void
  deselect:       (id: string) => void
  toggle:         (id: string) => void
  selectRange:    (toId: string, allIds: string[]) => void
  selectAll:      (ids: string[]) => void
  clear:          () => void
  isSelected:     (id: string) => boolean
  count:          () => number
}

export const useSelectionStore = create<SelectionStore>((set, get) => ({
  selectedIds:    new Set(),
  lastSelectedId: null,
  anchorId:       null,

  select: (id) => set(s => ({
    selectedIds: new Set([...s.selectedIds, id]),
    lastSelectedId: id,
    anchorId: id,
  })),

  deselect: (id) => set(s => {
    const next = new Set(s.selectedIds)
    next.delete(id)
    return { selectedIds: next }
  }),

  toggle: (id) => {
    const { selectedIds } = get()
    if (selectedIds.has(id)) get().deselect(id)
    else get().select(id)
  },

  selectRange: (toId, allIds) => set(s => {
    const anchor = s.anchorId
    if (!anchor) return { selectedIds: new Set([toId]), lastSelectedId: toId }
    const fromIdx = allIds.indexOf(anchor)
    const toIdx   = allIds.indexOf(toId)
    if (fromIdx === -1 || toIdx === -1) return {}
    const [start, end] = fromIdx < toIdx ? [fromIdx, toIdx] : [toIdx, fromIdx]
    const rangeIds = allIds.slice(start, end + 1)
    return {
      selectedIds: new Set([...s.selectedIds, ...rangeIds]),
      lastSelectedId: toId,
    }
  }),

  selectAll: (ids) => set({
    selectedIds: new Set(ids),
    lastSelectedId: ids[ids.length - 1] ?? null,
  }),

  clear: () => set({ selectedIds: new Set(), lastSelectedId: null, anchorId: null }),

  isSelected: (id) => get().selectedIds.has(id),
  count: () => get().selectedIds.size,
}))
```

### `apps/web/app/stores/clipboard.store.ts`

```typescript
import { create } from 'zustand'

type ClipboardMode = 'copy' | 'cut'

interface ClipboardStore {
  mode:     ClipboardMode | null
  nodeIds:  string[]
  set:      (mode: ClipboardMode, ids: string[]) => void
  clear:    () => void
  hasItems: () => boolean
}

export const useClipboardStore = create<ClipboardStore>((set, get) => ({
  mode:     null,
  nodeIds:  [],
  set:      (mode, nodeIds) => set({ mode, nodeIds }),
  clear:    () => set({ mode: null, nodeIds: [] }),
  hasItems: () => get().nodeIds.length > 0,
}))
```

### `apps/web/app/stores/theme.store.ts`

```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'
import type { ThemeMode } from '@clouddrive/types'

interface ThemeStore {
  mode:    ThemeMode
  setMode: (mode: ThemeMode) => void
  effective: () => 'light' | 'dark'
}

export const useThemeStore = create<ThemeStore>()(
  persist(
    (set, get) => ({
      mode: 'system',
      setMode: (mode) => {
        set({ mode })
        applyTheme(get().effective())
      },
      effective: () => {
        const { mode } = get()
        if (mode === 'system') {
          return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'
        }
        return mode
      },
    }),
    { name: 'clouddrive-theme' },
  ),
)

function applyTheme(theme: 'light' | 'dark') {
  document.documentElement.setAttribute('data-theme', theme)
}

// Call on app init
export function initTheme() {
  const store = useThemeStore.getState()
  applyTheme(store.effective())

  // Watch system preference changes
  window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
    if (useThemeStore.getState().mode === 'system') {
      applyTheme(e.matches ? 'dark' : 'light')
    }
  })
}
```

---

## File Operations Hook

```typescript
// apps/web/app/hooks/useFileOps.ts
// Wraps all file operations with optimistic updates, error toasts, and WS invalidation

import { useMutation, useQueryClient } from '@tanstack/react-query'
import { api } from '~/lib/api'
import { qk } from '~/lib/query-keys'
import { toast } from '@clouddrive/ui'
import { useSelectionStore } from '~/stores/selection.store'

export function useFileOps(parentId: string | null) {
  const qc = useQueryClient()
  const clearSelection = useSelectionStore(s => s.clear)

  const invalidateFolder = () => qc.invalidateQueries({ queryKey: qk.folder(parentId) })
  const invalidateRecent = () => qc.invalidateQueries({ queryKey: qk.recent() })

  const rename = useMutation({
    mutationFn: ({ id, name }: { id: string; name: string }) => api.files.rename(id, name),
    onMutate: async ({ id, name }) => {
      await qc.cancelQueries({ queryKey: qk.folder(parentId) })
      const prev = qc.getQueryData(qk.folder(parentId))
      qc.setQueryData(qk.folder(parentId), (old: any) => ({
        ...old,
        items: old?.items?.map((f: any) => f.id === id ? { ...f, name } : f) ?? [],
      }))
      return { prev }
    },
    onError: (err, _, ctx) => {
      qc.setQueryData(qk.folder(parentId), ctx?.prev)
      toast.error('Rename failed', { description: (err as any).message })
    },
    // WS event handles invalidation; no need to refetch here
  })

  const moveToTrash = useMutation({
    mutationFn: (id: string) => api.files.trash(id),
    onMutate: async (id) => {
      await qc.cancelQueries({ queryKey: qk.folder(parentId) })
      const prev = qc.getQueryData(qk.folder(parentId))
      qc.setQueryData(qk.folder(parentId), (old: any) => ({
        ...old,
        items: old?.items?.filter((f: any) => f.id !== id) ?? [],
      }))
      clearSelection()
      return { prev }
    },
    onSuccess: () => {
      toast.success('Moved to Recycle Bin')
      qc.invalidateQueries({ queryKey: qk.trash() })
      qc.invalidateQueries({ queryKey: qk.quota() })
    },
    onError: (err, _, ctx) => {
      qc.setQueryData(qk.folder(parentId), ctx?.prev)
      toast.error('Delete failed', { description: (err as any).message })
    },
  })

  const bulkTrash = useMutation({
    mutationFn: (ids: string[]) => api.files.bulkDelete(ids),
    onMutate: async (ids) => {
      await qc.cancelQueries({ queryKey: qk.folder(parentId) })
      const prev = qc.getQueryData(qk.folder(parentId))
      const idSet = new Set(ids)
      qc.setQueryData(qk.folder(parentId), (old: any) => ({
        ...old,
        items: old?.items?.filter((f: any) => !idSet.has(f.id)) ?? [],
      }))
      clearSelection()
      return { prev }
    },
    onSuccess: (result) => {
      toast.success(`${result.deleted} item${result.deleted !== 1 ? 's' : ''} moved to Recycle Bin`)
      qc.invalidateQueries({ queryKey: qk.trash() })
      qc.invalidateQueries({ queryKey: qk.quota() })
    },
    onError: (err, _, ctx) => {
      qc.setQueryData(qk.folder(parentId), ctx?.prev)
      toast.error('Delete failed')
    },
  })

  const createFolder = useMutation({
    mutationFn: (body: { name: string; color?: string }) =>
      api.files.createFolder({ parentId, ...body }),
    onSuccess: (folder) => {
      qc.setQueryData(qk.folder(parentId), (old: any) => ({
        ...old,
        items: [folder, ...(old?.items ?? [])],
        total: (old?.total ?? 0) + 1,
      }))
      toast.success(`Folder "${folder.name}" created`)
    },
    onError: (err) => {
      toast.error('Could not create folder', { description: (err as any).message })
    },
  })

  const move = useMutation({
    mutationFn: ({ id, targetParentId }: { id: string; targetParentId: string | null }) =>
      api.files.move(id, targetParentId),
    onSuccess: (_, { id }) => {
      // Remove from current folder
      qc.setQueryData(qk.folder(parentId), (old: any) => ({
        ...old,
        items: old?.items?.filter((f: any) => f.id !== id) ?? [],
      }))
      clearSelection()
      toast.success('Moved successfully')
    },
    onError: (err) => toast.error('Move failed', { description: (err as any).message }),
  })

  const toggleFavorite = useMutation({
    mutationFn: ({ id, isFavorited }: { id: string; isFavorited: boolean }) =>
      isFavorited ? api.files.unfavorite(id) : api.files.favorite(id),
    onMutate: ({ id, isFavorited }) => {
      qc.setQueryData(qk.folder(parentId), (old: any) => ({
        ...old,
        items: old?.items?.map((f: any) =>
          f.id === id ? { ...f, isFavorited: !isFavorited } : f
        ) ?? [],
      }))
    },
    onSuccess: (_, { isFavorited }) => {
      qc.invalidateQueries({ queryKey: qk.favorites() })
      toast.success(isFavorited ? 'Removed from Favorites' : 'Added to Favorites')
    },
  })

  return { rename, moveToTrash, bulkTrash, createFolder, move, toggleFavorite }
}
```

---

## Drag and Drop Hook

```typescript
// apps/web/app/hooks/useDnd.ts
// Handles: drag files within the app (move), drag files from OS (upload)

import { useState, useCallback, useRef, type DragEvent } from 'react'
import { useFileOps } from './useFileOps'
import { useUpload } from './useUpload'

export function useDnd(currentFolderId: string | null) {
  const [dragOverId, setDragOverId] = useState<string | null>(null)
  const [isDraggingOS, setIsDraggingOS] = useState(false)  // OS file drag
  const dragCounter = useRef(0)

  const { move } = useFileOps(currentFolderId)
  const { uploadFiles } = useUpload()

  // Internal drag (move file/folder to another folder)
  const onDragStart = useCallback((e: DragEvent, nodeId: string) => {
    e.dataTransfer.setData('application/clouddrive-node', nodeId)
    e.dataTransfer.effectAllowed = 'move'
  }, [])

  const onDragOver = useCallback((e: DragEvent, targetId: string | null) => {
    e.preventDefault()
    e.dataTransfer.dropEffect = 'move'
    setDragOverId(targetId)
  }, [])

  const onDrop = useCallback((e: DragEvent, targetFolderId: string | null) => {
    e.preventDefault()
    setDragOverId(null)

    const nodeId = e.dataTransfer.getData('application/clouddrive-node')
    const files  = Array.from(e.dataTransfer.files)

    if (nodeId) {
      // Internal drag-and-drop move
      if (nodeId !== targetFolderId) {
        move.mutate({ id: nodeId, targetParentId: targetFolderId })
      }
    } else if (files.length > 0) {
      // OS file drop — upload
      uploadFiles(files, targetFolderId)
    }
  }, [move, uploadFiles])

  // OS file drag (enters/leaves the entire page)
  const onPageDragEnter = useCallback((e: DragEvent) => {
    if (e.dataTransfer.types.includes('Files')) {
      dragCounter.current++
      setIsDraggingOS(true)
    }
  }, [])

  const onPageDragLeave = useCallback(() => {
    dragCounter.current--
    if (dragCounter.current <= 0) {
      dragCounter.current = 0
      setIsDraggingOS(false)
    }
  }, [])

  const onPageDrop = useCallback((e: DragEvent) => {
    dragCounter.current = 0
    setIsDraggingOS(false)
  }, [])

  return {
    dragOverId,
    isDraggingOS,
    onDragStart,
    onDragOver,
    onDrop,
    onPageDragEnter,
    onPageDragLeave,
    onPageDrop,
  }
}
```

---

## Format Utilities

```typescript
// apps/web/app/lib/format.ts

export function formatBytes(bytes: number, decimals = 1): string {
  if (bytes === 0) return '0 B'
  const k = 1024
  const sizes = ['B', 'KB', 'MB', 'GB', 'TB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return `${parseFloat((bytes / Math.pow(k, i)).toFixed(decimals))} ${sizes[i]}`
}

export function formatDate(date: string | Date, style: 'short' | 'long' | 'relative' = 'short'): string {
  const d = typeof date === 'string' ? new Date(date) : date
  if (style === 'relative') return formatRelative(d)
  return d.toLocaleDateString('en-US', style === 'long'
    ? { year: 'numeric', month: 'long', day: 'numeric', hour: '2-digit', minute: '2-digit' }
    : { year: 'numeric', month: 'short', day: 'numeric' }
  )
}

function formatRelative(date: Date): string {
  const diff = Date.now() - date.getTime()
  const seconds = Math.floor(diff / 1000)
  if (seconds < 60)  return 'just now'
  if (seconds < 3600) return `${Math.floor(seconds / 60)}m ago`
  if (seconds < 86400) return `${Math.floor(seconds / 3600)}h ago`
  if (seconds < 604800) return `${Math.floor(seconds / 86400)}d ago`
  return formatDate(date, 'short')
}

export function formatQuota(used: number, total: number): string {
  return `${formatBytes(used)} of ${formatBytes(total)} used`
}

export function getQuotaPercent(used: number, total: number): number {
  if (total === 0) return 0
  return Math.min(100, Math.round((used / total) * 100))
}

export function getMimeGroup(mimeType: string | null): string {
  if (!mimeType) return 'other'
  if (mimeType.startsWith('image/')) return 'images'
  if (mimeType.startsWith('video/')) return 'videos'
  if (mimeType.startsWith('audio/')) return 'audio'
  if (mimeType.startsWith('text/'))  return 'documents'
  if (mimeType.includes('pdf'))      return 'documents'
  if (mimeType.includes('word') || mimeType.includes('document')) return 'documents'
  if (mimeType.includes('excel') || mimeType.includes('spreadsheet')) return 'spreadsheets'
  if (mimeType.includes('powerpoint') || mimeType.includes('presentation')) return 'presentations'
  if (mimeType.includes('zip') || mimeType.includes('tar') || mimeType.includes('gzip')) return 'archives'
  return 'other'
}

export function getFileExtension(name: string): string {
  const dot = name.lastIndexOf('.')
  return dot === -1 ? '' : name.slice(dot + 1).toLowerCase()
}

// Truncate long filenames for display
export function truncateFilename(name: string, maxLength = 30): string {
  if (name.length <= maxLength) return name
  const ext = getFileExtension(name)
  const base = name.slice(0, name.length - (ext ? ext.length + 1 : 0))
  const keep = maxLength - (ext ? ext.length + 4 : 3)  // 3 for '...'
  return ext
    ? `${base.slice(0, keep)}...${ext}`
    : `${base.slice(0, maxLength - 3)}...`
}
```

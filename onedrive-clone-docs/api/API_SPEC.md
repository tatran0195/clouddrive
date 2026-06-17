# API Specification

All endpoints are prefixed `/api/`. Authentication via `Authorization: Bearer {token}` unless marked public.

---

## Auth

| Method | Path | Body | Response | Notes |
|--------|------|------|----------|-------|
| POST | `/auth/register` | `{email, password, name}` | `{accessToken, user}` | Creates account |
| POST | `/auth/login` | `{email, password}` | `{accessToken, user}` | Sets refresh cookie |
| POST | `/auth/logout` | — | `204` | Clears session |
| POST | `/auth/refresh` | — | `{accessToken}` | Uses refresh cookie |
| GET  | `/auth/me` | — | `UserDto` | Current user |
| GET  | `/auth/login/github` | — | `302` | OAuth redirect |
| GET  | `/auth/callback/github` | — | `302` | OAuth callback |
| GET  | `/auth/login/google` | — | `302` | OAuth redirect |
| GET  | `/auth/callback/google` | — | `302` | OAuth callback |

---

## Files & Folders

### Listing

| Method | Path | Query | Response |
|--------|------|-------|----------|
| GET | `/files` | `parentId?, cursor?, limit?, sort?, order?` | `PagedResult<FileNodeDto>` |
| GET | `/files/recent` | `limit?` | `FileNodeDto[]` |
| GET | `/files/favorites` | `cursor?, limit?` | `PagedResult<FileNodeDto>` |
| GET | `/files/trash` | `cursor?, limit?` | `PagedResult<FileNodeDto>` |
| GET | `/files/:id` | — | `FileNodeDto` |
| GET | `/files/:id/breadcrumbs` | — | `BreadcrumbDto[]` |
| GET | `/files/:id/activity` | `cursor?, limit?` | `PagedResult<ActivityEventDto>` |
| GET | `/files/:id/versions` | — | `FileVersionDto[]` |
| GET | `/files/:id/permissions` | — | `ShareGrantDto[]` |

### Mutations

| Method | Path | Body | Response |
|--------|------|------|----------|
| POST | `/files` | `{parentId, name, type, ...}` | `FileNodeDto` |
| PATCH | `/files/:id` | `{name?, color?, isFavorited?}` | `FileNodeDto` |
| DELETE | `/files/:id` | — | `204` (moves to trash) |
| DELETE | `/files/:id/permanent` | — | `204` (hard delete) |
| POST | `/files/:id/restore` | — | `FileNodeDto` |
| POST | `/files/:id/move` | `{targetParentId}` | `FileNodeDto` |
| POST | `/files/:id/copy` | `{targetParentId, name?}` | `FileNodeDto` |
| POST | `/files/:id/favorite` | — | `FileNodeDto` |
| DELETE | `/files/:id/favorite` | — | `FileNodeDto` |

### Bulk Operations

| Method | Path | Body | Response |
|--------|------|------|----------|
| POST | `/files/bulk/delete` | `{ids: string[]}` | `{deleted: number}` |
| POST | `/files/bulk/move` | `{ids: string[], targetParentId}` | `{moved: number}` |
| POST | `/files/bulk/copy` | `{ids: string[], targetParentId}` | `FileNodeDto[]` |
| POST | `/files/bulk/restore` | `{ids: string[]}` | `{restored: number}` |

### Download

| Method | Path | Notes |
|--------|------|-------|
| GET | `/files/:id/download` | Streams file content, sets Content-Disposition |
| POST | `/files/bulk/download` | Body: `{ids}`. Returns a ZIP stream |

---

## Upload (tus protocol)

| Method | Path | Headers | Response |
|--------|------|---------|----------|
| POST | `/upload` | `Upload-Length`, `Upload-Metadata` | `201` + `Location` header |
| PATCH | `/upload/:id` | `Upload-Offset`, `Content-Type: application/offset+octet-stream` | `204` + `Upload-Offset` |
| HEAD | `/upload/:id` | — | `200` + `Upload-Offset` (resume query) |
| DELETE | `/upload/:id` | — | `204` (cancel upload) |

**Metadata format** (base64 key-value pairs):
```
Upload-Metadata: filename dG9rZW4ucGRm, mimeType YXBwbGljYXRpb24vcGRm, parentId MDFIWFlaQUJD
```

---

## Sharing

| Method | Path | Body | Response |
|--------|------|------|----------|
| GET | `/files/:id/shares` | — | `ShareGrantDto[]` |
| POST | `/files/:id/shares` | `{email?, linkScope?, permission, expiresAt?, password?}` | `ShareGrantDto` |
| PATCH | `/files/:id/shares/:grantId` | `{permission?, expiresAt?, isActive?}` | `ShareGrantDto` |
| DELETE | `/files/:id/shares/:grantId` | — | `204` |
| POST | `/files/:id/shares/link` | `{linkScope, permission, expiresAt?, password?}` | `{url, grant: ShareGrantDto}` |
| GET | `/share/:token` | — | `PublicShareDto` | Public (no auth) |
| POST | `/share/:token/verify` | `{password}` | `{accessToken}` | For password-protected links |

---

## Search

| Method | Path | Query | Response |
|--------|------|-------|----------|
| GET | `/search` | `q, type?, mime?, after?, before?, minSize?, maxSize?, limit?` | `SearchResultDto` |
| GET | `/search/recent` | — | `string[]` (recent queries) |
| DELETE | `/search/recent` | — | `204` |

---

## Thumbnails

| Method | Path | Query | Response |
|--------|------|-------|----------|
| GET | `/thumbnails/:fileId` | `size=sm\|md\|lg` | Image (WebP) or `404` |

---

## Notifications

| Method | Path | Body | Response |
|--------|------|------|----------|
| GET | `/notifications` | — | `NotificationDto[]` |
| POST | `/notifications/read-all` | — | `204` |
| PATCH | `/notifications/:id/read` | — | `NotificationDto` |
| DELETE | `/notifications/:id` | — | `204` |

---

## User / Settings

| Method | Path | Body | Response |
|--------|------|------|----------|
| GET | `/users/me` | — | `UserDto` |
| PATCH | `/users/me` | `{displayName?, avatarUrl?}` | `UserDto` |
| GET | `/users/me/quota` | — | `{used, total}` |
| GET | `/users/me/sessions` | — | `SessionDto[]` |
| DELETE | `/users/me/sessions/:id` | — | `204` |

---

## DTO Shapes

```typescript
// packages/@clouddrive/types/src/dto.ts

export interface UserDto {
  id: string
  email: string
  displayName: string
  avatarUrl: string | null
  storageUsed: number
  storageQuota: number
  role: 'user' | 'admin'
  createdAt: string  // ISO8601
}

export interface FileNodeDto {
  id: string
  parentId: string | null
  name: string
  type: 'file' | 'folder'
  mimeType: string | null
  size: number | null
  extension: string | null
  color: string | null           // folder only
  childCount: number             // folder only
  isFavorited: boolean
  isTrashed: boolean
  isOffline: boolean
  versionCount: number
  currentVersionId: string | null
  thumbnailUrl: string | null    // derived
  sharedWith: UserPresenceDto[]  // who this is shared with (preview, max 3)
  isShared: boolean
  permission: 'owner' | 'edit' | 'view'
  createdAt: string
  updatedAt: string
  lastOpenedAt: string | null
}

export interface BreadcrumbDto {
  id: string
  name: string
  depth: number
}

export interface ShareGrantDto {
  id: string
  nodeId: string
  grantedBy: UserDto
  granteeUser: UserDto | null
  shareToken: string | null
  shareUrl: string | null
  permission: 'view' | 'edit'
  linkScope: 'anyone' | 'organization' | 'specific' | null
  hasPassword: boolean
  expiresAt: string | null
  useCount: number
  isActive: boolean
  createdAt: string
}

export interface ActivityEventDto {
  id: string
  actor: UserDto | null
  action: string
  payload: Record<string, unknown> | null
  createdAt: string
}

export interface FileVersionDto {
  id: string
  fileId: string
  versionNumber: number
  size: number
  uploadedBy: UserDto
  label: string | null
  createdAt: string
}

export interface NotificationDto {
  id: string
  type: string
  title: string
  body: string | null
  nodeId: string | null
  isRead: boolean
  createdAt: string
}

export interface PagedResult<T> {
  items: T[]
  nextCursor: string | null
  total: number
}

export interface UserPresenceDto {
  id: string
  displayName: string
  avatarUrl: string | null
}

export interface SearchResultDto {
  hits: Array<{
    id: string
    name: string
    type: 'file' | 'folder'
    score: number
    highlight: { name: string }
  }>
  total: number
  facets: {
    type: Record<string, number>
    mimeGroup: Record<string, number>
  }
}
```

---

## Zod v4 Validation Schemas

```typescript
// packages/@clouddrive/validations/src/files.ts
import { z } from 'zod/v4'

export const createFolderSchema = z.object({
  parentId: z.string().ulid().nullable(),
  name: z.string()
    .min(1, 'Name required')
    .max(255, 'Name too long')
    .regex(/^[^\\/:*?"<>|]+$/, 'Invalid characters in name'),
  color: z.string().regex(/^#[0-9a-f]{6}$/i).optional(),
})

export const renameSchema = z.object({
  name: z.string()
    .min(1)
    .max(255)
    .regex(/^[^\\/:*?"<>|]+$/, 'Invalid characters'),
})

export const moveSchema = z.object({
  targetParentId: z.string().ulid().nullable(),
})

export const bulkIdsSchema = z.object({
  ids: z.array(z.string().ulid()).min(1).max(500),
})

export const createShareSchema = z.object({
  email: z.email().optional(),
  permission: z.enum(['view', 'edit']),
  linkScope: z.enum(['anyone', 'organization', 'specific']).optional(),
  password: z.string().min(6).max(100).optional(),
  expiresAt: z.iso.datetime().optional(),
})

export const searchQuerySchema = z.object({
  q: z.string().min(1).max(500),
  type: z.enum(['file', 'folder']).optional(),
  mime: z.string().optional(),
  after: z.iso.datetime().optional(),
  before: z.iso.datetime().optional(),
  minSize: z.coerce.number().int().min(0).optional(),
  maxSize: z.coerce.number().int().min(0).optional(),
  limit: z.coerce.number().int().min(1).max(100).default(30),
})
```

---

## Error Response Format

```typescript
// Consistent error envelope
interface ApiError {
  code: string          // Machine-readable: 'QUOTA_EXCEEDED', 'NOT_FOUND', etc.
  message: string       // Human-readable
  details?: unknown     // Zod validation errors, etc.
}

// HTTP status → code mapping:
// 400  BAD_REQUEST
// 401  UNAUTHORIZED / TOKEN_EXPIRED
// 403  FORBIDDEN / INSUFFICIENT_PERMISSION
// 404  NOT_FOUND
// 409  CONFLICT (filename exists, offset mismatch)
// 413  QUOTA_EXCEEDED
// 422  VALIDATION_ERROR (+ details with Zod errors)
// 429  RATE_LIMITED
// 500  INTERNAL_ERROR
```

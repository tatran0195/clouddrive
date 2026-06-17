# Data Model & Database Schema

## Entity Relationship Overview

```
User ─────────────┬──── owns ──────── FileNode (polymorphic: file | folder)
                  │                        │
                  │                        ├─ parent_id → FileNode (self-ref)
                  │                        ├─ FileVersion (versions)
                  │                        ├─ ShareGrant (shared access)
                  │                        ├─ ActivityEvent (audit log)
                  │                        └─ Tag (labels/colors)
                  │
                  ├──── ShareGrant (granted to)
                  ├──── Notification
                  └──── UserSession
```

---

## Drizzle Schema (SQLite)

```typescript
// packages/@clouddrive/db/src/schema.ts

import {
  sqliteTable, text, integer, real, blob,
  index, uniqueIndex, primaryKey
} from 'drizzle-orm/sqlite-core'
import { sql } from 'drizzle-orm'

// ─────────────────────────────────────────────
// USERS
// ─────────────────────────────────────────────

export const users = sqliteTable('users', {
  id:           text('id').primaryKey(),                   // ULID
  email:        text('email').notNull().unique(),
  displayName:  text('display_name').notNull(),
  avatarUrl:    text('avatar_url'),
  passwordHash: text('password_hash'),                    // null if OAuth-only
  oauthProvider: text('oauth_provider'),                  // 'github' | 'google' | null
  oauthId:      text('oauth_id'),
  role:         text('role').notNull().default('user'),    // 'user' | 'admin'
  storageQuota: integer('storage_quota').notNull()
                  .default(5 * 1024 * 1024 * 1024),       // 5GB default
  storageUsed:  integer('storage_used').notNull().default(0),
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
  updatedAt:    integer('updated_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  emailIdx:     uniqueIndex('users_email_idx').on(t.email),
  oauthIdx:     index('users_oauth_idx').on(t.oauthProvider, t.oauthId),
}))

// ─────────────────────────────────────────────
// SESSIONS
// ─────────────────────────────────────────────

export const sessions = sqliteTable('sessions', {
  id:           text('id').primaryKey(),                   // ULID
  userId:       text('user_id').notNull()
                  .references(() => users.id, { onDelete: 'cascade' }),
  refreshToken: text('refresh_token').notNull().unique(),
  userAgent:    text('user_agent'),
  ipAddress:    text('ip_address'),
  expiresAt:    integer('expires_at', { mode: 'timestamp' }).notNull(),
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  userIdx:      index('sessions_user_idx').on(t.userId),
  expiresIdx:   index('sessions_expires_idx').on(t.expiresAt),
}))

// ─────────────────────────────────────────────
// FILE NODES (unified files + folders table)
// ─────────────────────────────────────────────

export const fileNodes = sqliteTable('file_nodes', {
  id:           text('id').primaryKey(),                   // ULID
  ownerId:      text('owner_id').notNull()
                  .references(() => users.id, { onDelete: 'cascade' }),
  parentId:     text('parent_id'),                        // null = root
  name:         text('name').notNull(),
  type:         text('type').notNull(),                   // 'file' | 'folder'

  // File-only fields (null for folders)
  mimeType:     text('mime_type'),
  size:         integer('size'),                          // bytes
  extension:    text('extension'),                        // 'pdf', 'docx', etc.
  storageKey:   text('storage_key'),                      // UUID path on disk
  checksum:     text('checksum'),                         // SHA-256 hex

  // Folder-only fields
  color:        text('color'),                            // hex color, user-set
  childCount:   integer('child_count').notNull().default(0),
  totalSize:    integer('total_size').notNull().default(0),

  // Common
  isFavorited:  integer('is_favorited', { mode: 'boolean' }).notNull().default(false),
  isTrashed:    integer('is_trashed', { mode: 'boolean' }).notNull().default(false),
  trashedAt:    integer('trashed_at', { mode: 'timestamp' }),
  isOffline:    integer('is_offline', { mode: 'boolean' }).notNull().default(false),

  // Version tracking
  currentVersionId: text('current_version_id'),          // FK to file_versions
  versionCount: integer('version_count').notNull().default(1),

  // Metadata (extensible JSON blob)
  meta:         text('meta'),                             // JSON: exif, dimensions, etc.

  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
  updatedAt:    integer('updated_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
  lastOpenedAt: integer('last_opened_at', { mode: 'timestamp' }),
}, t => ({
  ownerIdx:     index('file_nodes_owner_idx').on(t.ownerId),
  parentIdx:    index('file_nodes_parent_idx').on(t.parentId),
  ownerParent:  index('file_nodes_owner_parent_idx').on(t.ownerId, t.parentId),
  trashIdx:     index('file_nodes_trash_idx').on(t.ownerId, t.isTrashed),
  favIdx:       index('file_nodes_fav_idx').on(t.ownerId, t.isFavorited),
  recentIdx:    index('file_nodes_recent_idx').on(t.ownerId, t.lastOpenedAt),
  mimeIdx:      index('file_nodes_mime_idx').on(t.ownerId, t.mimeType),
}))

// ─────────────────────────────────────────────
// FILE VERSIONS
// ─────────────────────────────────────────────

export const fileVersions = sqliteTable('file_versions', {
  id:           text('id').primaryKey(),                   // ULID
  fileId:       text('file_id').notNull()
                  .references(() => fileNodes.id, { onDelete: 'cascade' }),
  versionNumber: integer('version_number').notNull(),     // 1, 2, 3...
  storageKey:   text('storage_key').notNull(),
  size:         integer('size').notNull(),
  checksum:     text('checksum').notNull(),
  uploadedBy:   text('uploaded_by').notNull()
                  .references(() => users.id),
  label:        text('label'),                            // user-set label
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  fileIdx:      index('file_versions_file_idx').on(t.fileId),
  fileVersionUq: uniqueIndex('file_versions_uq')
                  .on(t.fileId, t.versionNumber),
}))

// ─────────────────────────────────────────────
// SHARE GRANTS
// ─────────────────────────────────────────────

export const shareGrants = sqliteTable('share_grants', {
  id:           text('id').primaryKey(),                   // ULID
  nodeId:       text('node_id').notNull()
                  .references(() => fileNodes.id, { onDelete: 'cascade' }),
  grantedBy:    text('granted_by').notNull()
                  .references(() => users.id),

  // Recipient: either a user or a public link
  granteeUserId: text('grantee_user_id')
                  .references(() => users.id, { onDelete: 'cascade' }),
  shareToken:   text('share_token').unique(),             // for link shares

  permission:   text('permission').notNull(),             // 'view' | 'edit' | 'owner'
  linkScope:    text('link_scope'),                       // 'anyone' | 'organization' | 'specific'
  password:     text('password'),                         // hashed, for password-protected links
  expiresAt:    integer('expires_at', { mode: 'timestamp' }),
  maxUses:      integer('max_uses'),                      // null = unlimited
  useCount:     integer('use_count').notNull().default(0),

  isActive:     integer('is_active', { mode: 'boolean' }).notNull().default(true),
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  nodeIdx:      index('share_grants_node_idx').on(t.nodeId),
  granteeIdx:   index('share_grants_grantee_idx').on(t.granteeUserId),
  tokenIdx:     index('share_grants_token_idx').on(t.shareToken),
  granterIdx:   index('share_grants_granter_idx').on(t.grantedBy),
}))

// ─────────────────────────────────────────────
// ACTIVITY EVENTS (audit log)
// ─────────────────────────────────────────────

export const activityEvents = sqliteTable('activity_events', {
  id:           text('id').primaryKey(),                   // ULID
  nodeId:       text('node_id')
                  .references(() => fileNodes.id, { onDelete: 'cascade' }),
  actorId:      text('actor_id')
                  .references(() => users.id, { onDelete: 'set null' }),
  action:       text('action').notNull(),
  // 'file.created' | 'file.renamed' | 'file.moved' | 'file.deleted'
  // 'file.restored' | 'file.downloaded' | 'file.viewed'
  // 'share.created' | 'share.revoked'
  // 'version.created' | 'comment.added'
  payload:      text('payload'),                          // JSON diff/details
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  nodeIdx:      index('activity_events_node_idx').on(t.nodeId),
  actorIdx:     index('activity_events_actor_idx').on(t.actorId),
  timeIdx:      index('activity_events_time_idx').on(t.createdAt),
}))

// ─────────────────────────────────────────────
// NOTIFICATIONS
// ─────────────────────────────────────────────

export const notifications = sqliteTable('notifications', {
  id:           text('id').primaryKey(),
  userId:       text('user_id').notNull()
                  .references(() => users.id, { onDelete: 'cascade' }),
  type:         text('type').notNull(),
  // 'share.received' | 'file.commented' | 'quota.warning'
  // 'version.created' | 'share.accessed'
  title:        text('title').notNull(),
  body:         text('body'),
  nodeId:       text('node_id'),                          // related file/folder
  isRead:       integer('is_read', { mode: 'boolean' }).notNull().default(false),
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  userUnreadIdx: index('notifications_user_unread_idx')
                  .on(t.userId, t.isRead),
}))

// ─────────────────────────────────────────────
// UPLOAD SESSIONS (tus state)
// ─────────────────────────────────────────────

export const uploadSessions = sqliteTable('upload_sessions', {
  id:           text('id').primaryKey(),                   // tus upload ID
  userId:       text('user_id').notNull()
                  .references(() => users.id, { onDelete: 'cascade' }),
  parentId:     text('parent_id'),                        // target folder
  fileName:     text('file_name').notNull(),
  mimeType:     text('mime_type'),
  totalSize:    integer('total_size').notNull(),
  offset:       integer('offset').notNull().default(0),
  tempPath:     text('temp_path').notNull(),
  status:       text('status').notNull().default('uploading'),
  // 'uploading' | 'complete' | 'failed' | 'expired'
  expiresAt:    integer('expires_at', { mode: 'timestamp' }).notNull(),
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
}, t => ({
  userIdx:      index('upload_sessions_user_idx').on(t.userId),
  statusIdx:    index('upload_sessions_status_idx').on(t.status, t.expiresAt),
}))

// ─────────────────────────────────────────────
// TAGS / LABELS (future extensibility)
// ─────────────────────────────────────────────

export const tags = sqliteTable('tags', {
  id:           text('id').primaryKey(),
  userId:       text('user_id').notNull()
                  .references(() => users.id, { onDelete: 'cascade' }),
  name:         text('name').notNull(),
  color:        text('color'),
  createdAt:    integer('created_at', { mode: 'timestamp' })
                  .notNull().default(sql`(unixepoch())`),
})

export const fileNodeTags = sqliteTable('file_node_tags', {
  nodeId:       text('node_id').notNull()
                  .references(() => fileNodes.id, { onDelete: 'cascade' }),
  tagId:        text('tag_id').notNull()
                  .references(() => tags.id, { onDelete: 'cascade' }),
}, t => ({
  pk:           primaryKey({ columns: [t.nodeId, t.tagId] }),
}))
```

---

## Key Query Patterns

### Folder listing (paginated, cursor-based)

```typescript
// Get children of a folder, files after folders
const items = await db
  .select()
  .from(fileNodes)
  .where(and(
    eq(fileNodes.parentId, folderId),
    eq(fileNodes.ownerId, userId),
    eq(fileNodes.isTrashed, false),
    cursor ? gt(fileNodes.id, cursor) : undefined
  ))
  .orderBy(
    desc(fileNodes.type),    // folders first ('folder' > 'file' alpha)
    asc(fileNodes.name)
  )
  .limit(PAGE_SIZE)
```

### Breadcrumb path (recursive CTE)

```sql
WITH RECURSIVE ancestors AS (
  SELECT id, name, parent_id, 0 as depth
  FROM file_nodes WHERE id = ?
  UNION ALL
  SELECT f.id, f.name, f.parent_id, a.depth + 1
  FROM file_nodes f
  JOIN ancestors a ON f.id = a.parent_id
)
SELECT id, name, depth FROM ancestors ORDER BY depth DESC;
```

### Recent files (Home page)

```typescript
const recent = await db
  .select({ ...fileNodeCols, owner: userCols })
  .from(fileNodes)
  .leftJoin(users, eq(fileNodes.ownerId, users.id))
  .where(and(
    eq(fileNodes.ownerId, userId),
    eq(fileNodes.type, 'file'),
    eq(fileNodes.isTrashed, false),
    isNotNull(fileNodes.lastOpenedAt)
  ))
  .orderBy(desc(fileNodes.lastOpenedAt))
  .limit(20)
```

### Permission check (with share inheritance)

```typescript
async function resolvePermission(
  nodeId: string,
  requesterId: string,
): Promise<'owner' | 'edit' | 'view' | null> {
  // 1. Check ownership
  const node = await db.select().from(fileNodes)
    .where(eq(fileNodes.id, nodeId)).get()
  if (node?.ownerId === requesterId) return 'owner'

  // 2. Check direct grant on this node
  const directGrant = await db.select().from(shareGrants)
    .where(and(
      eq(shareGrants.nodeId, nodeId),
      eq(shareGrants.granteeUserId, requesterId),
      eq(shareGrants.isActive, true)
    )).get()
  if (directGrant) return directGrant.permission as any

  // 3. Walk ancestors for inherited grant (recursive CTE)
  const inheritedGrant = await db.run(sql`
    WITH RECURSIVE ancestors AS (
      SELECT id, parent_id FROM file_nodes WHERE id = ${nodeId}
      UNION ALL
      SELECT f.id, f.parent_id FROM file_nodes f
      JOIN ancestors a ON f.id = a.parent_id
    )
    SELECT sg.permission FROM share_grants sg
    JOIN ancestors a ON sg.node_id = a.id
    WHERE sg.grantee_user_id = ${requesterId}
      AND sg.is_active = 1
    ORDER BY a.rowid DESC
    LIMIT 1
  `)

  return inheritedGrant.rows[0]?.permission ?? null
}
```

---

## SQLite Pragmas (Performance)

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA temp_store = MEMORY;
PRAGMA mmap_size = 268435456;   -- 256MB
PRAGMA cache_size = -64000;     -- 64MB
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
```

# File Upload Pipeline

## Overview

CloudDrive uses the **tus resumable upload protocol** for all file uploads. This means:
- Upload survives network interruption — can resume from last acknowledged byte
- Chunked in 1MB pieces — memory-safe for very large files
- Server-side tus handler written in Bun (no library needed — tus is just HTTP PATCH)

---

## Upload Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                        BROWSER SIDE                                  │
│                                                                      │
│  FileDropZone                                                        │
│       │                                                              │
│       ▼                                                              │
│  useUpload() hook                                                    │
│       │                                                              │
│       ├─ 1. Validate file (size quota check against storageUsed)     │
│       ├─ 2. Check for filename conflict in target folder             │
│       ├─ 3. Show conflict modal if needed (replace/keepboth/skip)    │
│       ├─ 4. Add to UploadStore queue (status: pending)               │
│       └─ 5. Start tus upload                                         │
│                ↕                                                     │
└─────────────────────────────────────────────────────────────────────┘
                 ↕  HTTP
┌─────────────────────────────────────────────────────────────────────┐
│                        SERVER SIDE                                   │
│                                                                      │
│  POST /api/upload                  ← Creation request               │
│       │                                                              │
│       ├─ Validate auth + quota                                       │
│       ├─ Create UploadSession in DB                                  │
│       ├─ Create temp dir: %CLOUDDRIVE_DATA%\temp\uploads\{id}\       │
│       └─ Return: 201 + Location: /api/upload/{uploadId}              │
│                                                                      │
│  PATCH /api/upload/{id}            ← Chunk upload (repeating)       │
│       │                                                              │
│       ├─ Validate Upload-Offset header matches DB offset             │
│       ├─ Write chunk to temp file (append mode)                      │
│       ├─ Update offset in DB + UploadSession                         │
│       └─ Return: 204 + Upload-Offset: {new_offset}                  │
│                                                                      │
│  HEAD /api/upload/{id}             ← Resume query (on reconnect)    │
│       └─ Return: 200 + Upload-Offset: {current_offset}              │
│                                                                      │
│  ── When offset === totalSize ──                                     │
│                                                                      │
│  Completion pipeline (async, in order):                             │
│       ├─ 1. Verify checksum (SHA-256 of assembled file)             │
│       ├─ 2. Move temp → storage: %DATA%\storage\{userId}\{fileId}   │
│       ├─ 3. Insert FileNode record (type=file, storageKey=fileId)   │
│       ├─ 4. Update parent folder: childCount+1, totalSize+=size     │
│       ├─ 5. Update user storageUsed                                  │
│       ├─ 6. Mark UploadSession status=complete                       │
│       ├─ 7. Queue thumbnail job (if image/video/pdf)                 │
│       ├─ 8. Index in Orama                                           │
│       ├─ 9. Log ActivityEvent: file.created                         │
│       └─ 10. Broadcast WS event to folder:{parentId} room           │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## tus Server Implementation (Bun)

```typescript
// apps/server/src/routes/upload/handler.ts

const CHUNK_SIZE = 1 * 1024 * 1024  // 1MB

export async function handleTusCreation(req: Request, ctx: AppContext): Promise<Response> {
  const userId = ctx.user.id
  const uploadLength = Number(req.headers.get('Upload-Length'))
  const metadata = parseTusMetadata(req.headers.get('Upload-Metadata') ?? '')

  // Quota check
  const user = await db.select().from(users).where(eq(users.id, userId)).get()
  if (!user) return new Response('Unauthorized', { status: 401 })
  if (user.storageUsed + uploadLength > user.storageQuota) {
    return new Response('Quota exceeded', { status: 413 })
  }

  const uploadId = generateULID()
  const tempPath = path.join(TEMP_DIR, 'uploads', uploadId)
  await Bun.write(tempPath, new Uint8Array(0))  // create empty file

  await db.insert(uploadSessions).values({
    id: uploadId,
    userId,
    parentId: metadata.parentId ?? null,
    fileName: metadata.filename,
    mimeType: metadata.mimeType ?? 'application/octet-stream',
    totalSize: uploadLength,
    offset: 0,
    tempPath,
    status: 'uploading',
    expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000),  // 24h
  })

  return new Response(null, {
    status: 201,
    headers: {
      'Location': `/api/upload/${uploadId}`,
      'Tus-Resumable': '1.0.0',
    },
  })
}

export async function handleTusPatch(
  req: Request,
  uploadId: string,
  ctx: AppContext,
): Promise<Response> {
  const session = await db.select().from(uploadSessions)
    .where(eq(uploadSessions.id, uploadId)).get()
  if (!session || session.userId !== ctx.user.id) {
    return new Response('Not found', { status: 404 })
  }

  const offset = Number(req.headers.get('Upload-Offset'))
  if (offset !== session.offset) {
    return new Response('Conflict', { status: 409,
      headers: { 'Upload-Offset': String(session.offset) } })
  }

  const chunk = await req.arrayBuffer()
  const file = Bun.file(session.tempPath)
  const writer = file.writer({ highWaterMark: CHUNK_SIZE })
  // Append by seeking — use Node fs for append
  const fs = await import('node:fs/promises')
  await fs.appendFile(session.tempPath, Buffer.from(chunk))

  const newOffset = offset + chunk.byteLength
  await db.update(uploadSessions)
    .set({ offset: newOffset })
    .where(eq(uploadSessions.id, uploadId))

  if (newOffset === session.totalSize) {
    // Fire-and-forget completion pipeline
    completeUpload(session, ctx).catch(console.error)
  }

  return new Response(null, {
    status: 204,
    headers: {
      'Upload-Offset': String(newOffset),
      'Tus-Resumable': '1.0.0',
    },
  })
}
```

---

## Thumbnail Pipeline

```typescript
// apps/server/src/services/ThumbnailService.ts
import sharp from 'sharp'

const THUMB_SIZES = [
  { name: 'sm',  width: 48,  height: 48 },
  { name: 'md',  width: 240, height: 160 },
  { name: 'lg',  width: 720, height: 480 },
]

export async function generateThumbnails(
  fileId: string,
  sourcePath: string,
  mimeType: string,
): Promise<void> {
  if (!isThumbnailable(mimeType)) return

  const thumbDir = path.join(STORAGE_ROOT, 'thumbs')
  await fs.mkdir(thumbDir, { recursive: true })

  for (const size of THUMB_SIZES) {
    const outPath = path.join(thumbDir, `${fileId}_${size.name}.webp`)

    if (mimeType.startsWith('image/')) {
      await sharp(sourcePath)
        .resize(size.width, size.height, { fit: 'cover', position: 'centre' })
        .webp({ quality: 80 })
        .toFile(outPath)
    } else if (mimeType === 'application/pdf') {
      // PDF: use sharp with pdf plugin or poppler CLI
      await generatePdfThumbnail(sourcePath, outPath, size)
    } else if (mimeType.startsWith('video/')) {
      // Video: extract frame at 10% duration using ffmpeg (must be installed)
      await generateVideoThumbnail(sourcePath, outPath, size)
    }
  }

  // Update FileNode with hasThumb = true
  await db.update(fileNodes)
    .set({ meta: JSON.stringify({ hasThumb: true }) })
    .where(eq(fileNodes.id, fileId))
}

function isThumbnailable(mime: string): boolean {
  return (
    mime.startsWith('image/') ||
    mime.startsWith('video/') ||
    mime === 'application/pdf'
  )
}
```

---

## Search Indexing

```typescript
// apps/server/src/services/SearchService.ts
import { create, insert, search, remove } from '@orama/orama'
import { persist, restore } from '@orama/plugin-data-persistence'

let searchIndex: Awaited<ReturnType<typeof create>>

export async function initSearchIndex() {
  searchIndex = await create({
    schema: {
      id:          'string',
      name:        'string',
      type:        'enum',
      mimeType:    'string',
      ownerId:     'string',
      parentPath:  'string',
      size:        'number',
      createdAt:   'number',
      updatedAt:   'number',
    },
    components: {
      tokenizer: { stemming: true, language: 'english' }
    }
  })

  // Restore persisted index if exists
  const indexPath = path.join(DATA_DIR, 'db', 'search.json')
  if (await exists(indexPath)) {
    const raw = await Bun.file(indexPath).text()
    await restore('json', searchIndex, raw)
  }
}

export async function indexFile(node: typeof fileNodes.$inferSelect) {
  await insert(searchIndex, {
    id: node.id,
    name: node.name,
    type: node.type,
    mimeType: node.mimeType ?? '',
    ownerId: node.ownerId,
    parentPath: '',  // resolved separately
    size: node.size ?? 0,
    createdAt: node.createdAt.getTime(),
    updatedAt: node.updatedAt.getTime(),
  })
}

export async function searchFiles(
  query: string,
  filters: {
    ownerId: string
    type?: 'file' | 'folder'
    mimeGroup?: string
    after?: Date
    before?: Date
    minSize?: number
    maxSize?: number
  },
  limit = 30,
) {
  return search(searchIndex, {
    term: query,
    properties: ['name'],
    where: {
      ownerId: { eq: filters.ownerId },
      ...(filters.type ? { type: { eq: filters.type } } : {}),
      ...(filters.after ? { updatedAt: { gte: filters.after.getTime() } } : {}),
      ...(filters.before ? { updatedAt: { lte: filters.before.getTime() } } : {}),
      ...(filters.minSize ? { size: { gte: filters.minSize } } : {}),
      ...(filters.maxSize ? { size: { lte: filters.maxSize } } : {}),
    },
    limit,
    boost: { name: 2 },
    tolerance: 1,  // 1-char typo tolerance
  })
}
```

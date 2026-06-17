# Realtime Architecture (WebSocket)

## Strategy

CloudDrive uses **Bun native WebSocket** for realtime events. No Socket.io, no library overhead.  
The architecture follows a **Room-based pub/sub** model identical to Socket.io rooms but implemented directly.

---

## Connection Lifecycle

```
Browser                                    Bun Server
  │                                            │
  ├─ GET /api/ws?token={jwt}  ─────────────────►│
  │                                            ├─ Verify JWT
  │                                            ├─ Upgrade to WebSocket
  │  101 Switching Protocols  ◄─────────────── ┤
  │                                            │
  ├─ { type: "SUBSCRIBE", rooms: [            │
  │     "folder:01HXYZ",                       │
  │     "user:01HABC"                          │
  │   ] }                     ─────────────────►│
  │                                            ├─ Register in ConnectionHub
  │                                            ├─ Join rooms
  │  { type: "SUBSCRIBED" }   ◄─────────────── ┤
  │                                            │
  │  [events flow...]                          │
  │                                            │
  ├─ { type: "PING" }         ─────────────────►│
  │  { type: "PONG" }         ◄─────────────── ┤
  │                                            │
  ├─ [disconnect / timeout]                   │
  │                                            ├─ Remove from all rooms
  │                                            └─ Broadcast COLLABORATOR_LEAVE
```

---

## Server: Connection Hub

```typescript
// apps/server/src/ws/hub.ts

interface Connection {
  ws: ServerWebSocket<{ userId: string }>
  userId: string
  rooms: Set<string>
  connectedAt: number
  lastPing: number
}

class ConnectionHub {
  private connections = new Map<string, Connection>()   // connId → Connection
  private rooms = new Map<string, Set<string>>()        // room → Set<connId>

  register(connId: string, ws: ServerWebSocket<any>, userId: string) {
    this.connections.set(connId, {
      ws, userId, rooms: new Set(),
      connectedAt: Date.now(),
      lastPing: Date.now(),
    })
    // Always join personal user room
    this.join(connId, `user:${userId}`)
  }

  join(connId: string, room: string) {
    const conn = this.connections.get(connId)
    if (!conn) return
    conn.rooms.add(room)
    if (!this.rooms.has(room)) this.rooms.set(room, new Set())
    this.rooms.get(room)!.add(connId)
  }

  leave(connId: string, room: string) {
    const conn = this.connections.get(connId)
    if (!conn) return
    conn.rooms.delete(room)
    this.rooms.get(room)?.delete(connId)
  }

  broadcast(room: string, event: WsEvent, excludeConnId?: string) {
    const connIds = this.rooms.get(room)
    if (!connIds) return
    const payload = JSON.stringify(event)
    for (const connId of connIds) {
      if (connId === excludeConnId) continue
      const conn = this.connections.get(connId)
      conn?.ws.send(payload)
    }
  }

  sendToUser(userId: string, event: WsEvent) {
    this.broadcast(`user:${userId}`, event)
  }

  disconnect(connId: string) {
    const conn = this.connections.get(connId)
    if (!conn) return
    for (const room of conn.rooms) {
      this.rooms.get(room)?.delete(connId)
    }
    this.connections.delete(connId)
  }

  getRoomMembers(room: string): string[] {
    const connIds = this.rooms.get(room) ?? new Set()
    return [...connIds]
      .map(id => this.connections.get(id)?.userId)
      .filter(Boolean) as string[]
  }
}

export const hub = new ConnectionHub()
```

---

## Event Type Definitions

```typescript
// packages/@clouddrive/realtime/src/events.ts

export type WsEvent =
  // File mutations
  | { type: 'FILE_CREATED';      parentId: string; file: FileNodeDto }
  | { type: 'FILE_DELETED';      parentId: string; fileId: string }
  | { type: 'FILE_RENAMED';      fileId: string;   name: string }
  | { type: 'FILE_MOVED';        fileId: string;   fromParentId: string; toParentId: string; file: FileNodeDto }
  | { type: 'FILE_UPDATED';      fileId: string;   changes: Partial<FileNodeDto> }
  | { type: 'UPLOAD_COMPLETE';   parentId: string; file: FileNodeDto }
  | { type: 'VERSION_CREATED';   fileId: string;   version: FileVersionDto }

  // Folder mutations
  | { type: 'FOLDER_CREATED';    parentId: string; folder: FileNodeDto }
  | { type: 'FOLDER_DELETED';    parentId: string; folderId: string }
  | { type: 'FOLDER_RECOLORED';  folderId: string; color: string }

  // Collaboration
  | { type: 'COLLABORATOR_JOIN';  fileId: string;   user: UserPresenceDto }
  | { type: 'COLLABORATOR_LEAVE'; fileId: string;   userId: string }
  | { type: 'CURSORS_UPDATE';     fileId: string;   userId: string; cursor: unknown }

  // Share
  | { type: 'SHARE_GRANTED';    nodeId: string;   grantee: string; permission: string }
  | { type: 'SHARE_REVOKED';    nodeId: string;   granteeId: string }

  // User
  | { type: 'NOTIFICATION';     notification: NotificationDto }
  | { type: 'QUOTA_UPDATE';     used: number; total: number }
  | { type: 'TRASH_UPDATED';    action: 'added' | 'restored' | 'purged'; nodeId: string }

  // System
  | { type: 'SUBSCRIBED' }
  | { type: 'PING' }
  | { type: 'PONG' }
  | { type: 'ERROR';            code: string; message: string }

export type WsClientMessage =
  | { type: 'SUBSCRIBE';        rooms: string[] }
  | { type: 'UNSUBSCRIBE';      rooms: string[] }
  | { type: 'PING' }
```

---

## Bun WebSocket Server Setup

```typescript
// apps/server/src/index.ts (excerpt)

Bun.serve({
  port: Number(process.env.PORT ?? 3001),

  fetch(req, server) {
    const url = new URL(req.url)

    if (url.pathname === '/api/ws') {
      const token = url.searchParams.get('token')
      const user = verifyAccessToken(token ?? '')
      if (!user) return new Response('Unauthorized', { status: 401 })

      const upgraded = server.upgrade(req, { data: { userId: user.id } })
      return upgraded ? undefined : new Response('WS upgrade failed', { status: 500 })
    }

    return router.handle(req)
  },

  websocket: {
    open(ws) {
      const connId = generateULID()
      ws.data.connId = connId
      hub.register(connId, ws, ws.data.userId)
    },

    message(ws, raw) {
      try {
        const msg: WsClientMessage = JSON.parse(String(raw))
        wsDispatch(ws.data.connId, msg)
      } catch {
        ws.send(JSON.stringify({ type: 'ERROR', code: 'INVALID_JSON', message: 'Invalid message' }))
      }
    },

    close(ws) {
      const connId = ws.data.connId
      // Broadcast leave to all files this user was viewing
      const rooms = hub.getConnectionRooms(connId)
      for (const room of rooms) {
        if (room.startsWith('file:')) {
          const fileId = room.slice(5)
          hub.broadcast(room, { type: 'COLLABORATOR_LEAVE', fileId, userId: ws.data.userId })
        }
      }
      hub.disconnect(connId)
    },

    perMessageDeflate: true,
    idleTimeout: 120,  // 2 minutes, client pings every 30s
  },
})
```

---

## Client Hook

```typescript
// apps/web/app/hooks/useRealtime.ts

import { useEffect, useRef, useCallback } from 'react'
import { useQueryClient } from '@tanstack/react-query'
import type { WsEvent } from '@clouddrive/realtime'

const WS_RECONNECT_DELAYS = [1000, 2000, 5000, 10000, 30000]

export function useRealtime(rooms: string[]) {
  const wsRef = useRef<WebSocket | null>(null)
  const queryClient = useQueryClient()
  const reconnectAttempt = useRef(0)
  const pingInterval = useRef<ReturnType<typeof setInterval>>()

  const connect = useCallback(() => {
    const token = getAccessToken()  // from cookie/localStorage
    const ws = new WebSocket(`${WS_URL}?token=${token}`)
    wsRef.current = ws

    ws.onopen = () => {
      reconnectAttempt.current = 0
      ws.send(JSON.stringify({ type: 'SUBSCRIBE', rooms }))
      pingInterval.current = setInterval(() => {
        ws.readyState === WebSocket.OPEN && ws.send(JSON.stringify({ type: 'PING' }))
      }, 30_000)
    }

    ws.onmessage = (e) => {
      const event: WsEvent = JSON.parse(e.data)
      handleEvent(event, queryClient)
    }

    ws.onclose = () => {
      clearInterval(pingInterval.current)
      const delay = WS_RECONNECT_DELAYS[
        Math.min(reconnectAttempt.current++, WS_RECONNECT_DELAYS.length - 1)
      ]
      setTimeout(connect, delay)
    }
  }, [rooms, queryClient])

  useEffect(() => {
    connect()
    return () => {
      wsRef.current?.close()
      clearInterval(pingInterval.current)
    }
  }, [connect])
}

function handleEvent(event: WsEvent, qc: ReturnType<typeof useQueryClient>) {
  switch (event.type) {
    case 'FILE_CREATED':
    case 'UPLOAD_COMPLETE':
    case 'FILE_DELETED':
    case 'FILE_RENAMED':
    case 'FILE_MOVED':
      // Invalidate the parent folder query → triggers re-fetch
      qc.invalidateQueries({ queryKey: ['folder', event.parentId ?? event.fileId] })
      qc.invalidateQueries({ queryKey: ['recent'] })
      break

    case 'QUOTA_UPDATE':
      qc.setQueryData(['quota'], { used: event.used, total: event.total })
      break

    case 'NOTIFICATION':
      qc.invalidateQueries({ queryKey: ['notifications'] })
      // Also show toast
      showNotificationToast(event.notification)
      break

    case 'FOLDER_RECOLORED':
      qc.setQueryData(['file', event.folderId], (old: any) =>
        old ? { ...old, color: event.color } : old)
      break
  }
}
```

---

## Presence (Collaborator Badges)

When a user opens a file preview, the client joins `file:{fileId}` room and announces presence:

```typescript
// On file preview open:
ws.send(JSON.stringify({ type: 'SUBSCRIBE', rooms: [`file:${fileId}`] }))

// Server broadcasts to room:
hub.broadcast(`file:${fileId}`, {
  type: 'COLLABORATOR_JOIN',
  fileId,
  user: { id, displayName, avatarUrl }
})
```

UI shows "Alice is viewing this" badge in the file details panel.

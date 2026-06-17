# Authentication & Authorization Flow

## Strategy

- **Local accounts**: email + password (Argon2id hash via oslo)
- **OAuth2**: GitHub, Google (via Arctic)
- **Sessions**: JWT access token (15min) + HttpOnly cookie refresh token (7d)
- **CSRF**: SameSite=Strict cookies + custom header check for mutations

---

## Token Flow

```
Login
  ├─ POST /api/auth/login { email, password }
  │       │
  │       ├─ Verify password (oslo/password, Argon2id)
  │       ├─ Create Session record in DB
  │       ├─ Sign JWT access token (15min, oslo/jwt)
  │       ├─ Sign refresh token (opaque, 7d)
  │       └─ Response:
  │             Body:    { accessToken, user }
  │             Cookie:  refresh_token=...; HttpOnly; SameSite=Strict; Path=/api/auth
  │
  │
Normal Request
  ├─ GET /api/files?parentId=xxx
  │       Authorization: Bearer {accessToken}
  │       │
  │       ├─ auth middleware: verify JWT → attach ctx.user
  │       └─ handler executes
  │
  │
Access Token Expired (401)
  ├─ POST /api/auth/refresh
  │       Cookie: refresh_token=...
  │       │
  │       ├─ Verify refresh token exists in DB, not expired
  │       ├─ Rotate refresh token (issue new one, invalidate old)
  │       ├─ Sign new access token
  │       └─ Response: { accessToken }
  │
  │
Logout
  └─ POST /api/auth/logout
          ├─ Delete Session from DB
          └─ Clear refresh_token cookie
```

---

## Middleware

```typescript
// apps/server/src/middleware/auth.ts
import { decodeJwt, verifyJwt } from 'oslo/jwt'

export async function authMiddleware(
  req: Request,
  ctx: AppContext,
  next: () => Promise<Response>,
): Promise<Response> {
  const authHeader = req.headers.get('Authorization')
  if (!authHeader?.startsWith('Bearer ')) {
    return new Response('Unauthorized', { status: 401 })
  }

  const token = authHeader.slice(7)

  try {
    const payload = await verifyJwt(token, JWT_SECRET)
    ctx.user = {
      id: payload.sub as string,
      email: payload.email as string,
      role: payload.role as string,
    }
    return next()
  } catch {
    // Check if expired specifically
    try {
      const decoded = decodeJwt(token)
      if (decoded.exp && decoded.exp < Date.now() / 1000) {
        return new Response('Token expired', { status: 401,
          headers: { 'X-Token-Expired': 'true' } })
      }
    } catch {}
    return new Response('Invalid token', { status: 401 })
  }
}
```

---

## OAuth2 (Arctic)

```typescript
// apps/server/src/routes/auth/oauth.ts
import { GitHub, Google } from 'arctic'

const github = new GitHub(
  process.env.GITHUB_CLIENT_ID!,
  process.env.GITHUB_CLIENT_SECRET!,
  `${BASE_URL}/api/auth/callback/github`
)

// Step 1: Redirect to OAuth provider
export async function handleOAuthLogin(provider: 'github' | 'google'): Promise<Response> {
  const state = generateState()       // oslo/oauth2
  const codeVerifier = generateCodeVerifier()  // PKCE

  // Store state + verifier in short-lived session cookie
  const url = await (provider === 'github'
    ? github.createAuthorizationURL(state, ['user:email'])
    : google.createAuthorizationURL(state, codeVerifier, ['email', 'profile']))

  return new Response(null, {
    status: 302,
    headers: {
      'Location': url.toString(),
      'Set-Cookie': [
        `oauth_state=${state}; HttpOnly; SameSite=Lax; Max-Age=600`,
        `oauth_verifier=${codeVerifier}; HttpOnly; SameSite=Lax; Max-Age=600`,
      ].join(', '),
    },
  })
}

// Step 2: Handle callback
export async function handleOAuthCallback(
  req: Request,
  provider: 'github' | 'google',
): Promise<Response> {
  const url = new URL(req.url)
  const code = url.searchParams.get('code')!
  const state = url.searchParams.get('state')!
  const cookies = parseCookies(req.headers.get('Cookie') ?? '')

  if (state !== cookies.oauth_state) {
    return new Response('State mismatch', { status: 400 })
  }

  const tokens = provider === 'github'
    ? await github.validateAuthorizationCode(code)
    : await google.validateAuthorizationCode(code, cookies.oauth_verifier)

  // Fetch user profile from provider
  const profile = await fetchOAuthProfile(provider, tokens.accessToken())

  // Upsert user
  let user = await db.select().from(users)
    .where(and(
      eq(users.oauthProvider, provider),
      eq(users.oauthId, profile.id)
    )).get()

  if (!user) {
    user = await db.insert(users).values({
      id: generateULID(),
      email: profile.email,
      displayName: profile.name,
      avatarUrl: profile.avatarUrl,
      oauthProvider: provider,
      oauthId: profile.id,
    }).returning().get()
  }

  return issueTokensAndRedirect(user, '/')
}
```

---

## React Router v7 Auth Guard

```typescript
// apps/web/app/routes/_layout.tsx

import { redirect } from 'react-router'
import type { Route } from './+types/_layout'

export async function loader({ request }: Route.LoaderArgs) {
  const user = await getSessionUser(request)
  if (!user) throw redirect('/auth/login')
  return { user }
}

export default function AuthenticatedLayout({ loaderData }: Route.ComponentProps) {
  const { user } = loaderData
  return (
    <AppShell user={user}>
      <Outlet />
    </AppShell>
  )
}
```

---

## Permission Check Helper

```typescript
// packages/@clouddrive/auth/src/permissions.ts

export type Permission = 'owner' | 'edit' | 'view'

export function assertPermission(
  actual: Permission | null,
  required: Permission,
): asserts actual is Permission {
  const levels: Permission[] = ['view', 'edit', 'owner']
  const actualLevel = actual ? levels.indexOf(actual) : -1
  const requiredLevel = levels.indexOf(required)
  if (actualLevel < requiredLevel) {
    throw new PermissionError(required, actual)
  }
}

// Usage in route handler:
export async function handleFileDelete(fileId: string, ctx: AppContext) {
  const permission = await resolvePermission(fileId, ctx.user.id)
  assertPermission(permission, 'edit')  // throws 403 if insufficient
  // ... proceed with delete
}
```

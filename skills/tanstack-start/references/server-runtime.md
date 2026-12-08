# `@tanstack/react-start/server` runtime reference

Everything here is server-only. These helpers read an AsyncLocalStorage request context, so they work anywhere in the call stack during a request without parameter threading — and throw outside one. Importing this subpath from a client module is a build-time violation and a runtime crash.

Valid call sites: `createServerFn().handler()`, middleware `.server()`, server route handlers, and `src/server.ts`.

## Contents

- Request reads
- Response writes (and the `Headers` requirement)
- Cookies
- Sessions
- Validated query strings
- The three request phases
- Custom server entry and `createStartHandler`
- Typed `server.requestContext`
- CDN asset rewriting with `transformAssets`
- Early Hints and inline CSS
- Custom client entry
- Cache-Control safety

## Request reads

```ts
import {
  getRequest,
  getRequestHeader,
  getRequestHeaders,
  getRequestHost,
  getRequestIP,
  getRequestProtocol,
  getRequestUrl,
} from '@tanstack/react-start/server'
```

| Function | Signature | Notes |
| --- | --- | --- |
| `getRequest()` | `() => Request` | the whole standard `Request` |
| `getRequestHeaders()` | `() => TypedHeaders<RequestHeaderMap>` | a `Headers`-like object with autocompleted, typo-checked header names |
| `getRequestHeader(name)` | `(name: RequestHeaderName) => string \| undefined` | |
| `getRequestIP(opts?)` | `{ xForwardedFor?: boolean } => string \| undefined` | opt in to trusting the proxy header |
| `getRequestHost(opts?)` | `{ xForwardedHost?: boolean } => string` | falls back to `"localhost"` |
| `getRequestUrl(opts?)` | `{ xForwardedHost?, xForwardedProto? } => URL` | |
| `getRequestProtocol(opts?)` | `{ xForwardedProto?: boolean } => 'http' \| 'https' \| (string & {})` | defaults to `'http'` |

Header names are typed against `fetchdts` unions, so `getRequestHeader('authorizaton')` is a compile error rather than a silent `undefined`.

## Response writes

```ts
import { setResponseHeader, setResponseHeaders, setResponseStatus } from '@tanstack/react-start/server'

setResponseStatus(200)
// Set headers one at a time. `setResponseHeaders` is unusable — see below.
setResponseHeader('Cache-Control', 'private, max-age=60')
setResponseHeader('Vary', 'Cookie, Authorization')
setResponseHeader('X-Request-Id', requestId)
```

**Do not use `setResponseHeaders` (plural). It cannot be called correctly.** Its parameter type
is `TypedHeaders<ResponseHeaderMap>`, and `fetchdts` declares that as
`interface TypedHeaders<T> extends Omit<Headers, 'append' | 'delete' | 'get' | ...>` — a `Headers`
interface, not a record. So the two ways to call it fail in opposite directions:

- A plain object literal is a **compile error**: `TS2353: Object literal may only specify known
  properties, and ''Cache-Control'' does not exist in type 'TypedHeaders<ResponseHeaderMap>'`.
- A real `Headers` type-checks and then **silently sets nothing**, because the body is
  `for (const [name, value] of Object.entries(headers))` and `Object.entries()` on a `Headers`
  instance returns `[]` — its data lives in internal slots, not own enumerable properties. This
  also means `setResponseHeaders(getResponseHeaders())` is a no-op, even though
  `getResponseHeaders()` returns exactly the declared type.

Use `setResponseHeader(name, value)` (singular) instead; it calls `event.res.headers.set(name, value)`
directly, and handles `Array<string>` by `delete` + repeated `append`. Plenty of existing material —
including the first-party skill shipped inside the package — still shows a `setResponseHeaders`
object-literal call, which has never compiled.

| Function | Signature |
| --- | --- |
| `setResponseHeaders(headers)` | `(headers: TypedHeaders<ResponseHeaderMap>) => void` — **broken, do not use**; see above |
| `getResponseHeaders()` | `() => TypedHeaders<ResponseHeaderMap>` |
| `getResponseHeader(name)` | `(name: ResponseHeaderName) => string \| undefined` |
| `setResponseHeader(name, value)` | `(name: ResponseHeaderName, value: string \| Array<string>) => void` |
| `removeResponseHeader(name)` | `(name: ResponseHeaderName) => void` |
| `clearResponseHeaders(names?)` | `(headerNames?: Array<ResponseHeaderName>) => void` |
| `getResponseStatus()` | `() => number` |
| `setResponseStatus(code?, text?)` | `(code?: number, text?: string) => void` |
| `getResponse()` | `() => { status?, statusText?, get headers(): Headers, get errHeaders(): Headers }` |

## Cookies

```ts
import { deleteCookie, getCookie, getCookies, setCookie } from '@tanstack/react-start/server'

const all = getCookies() // Record<string, string>
const token = getCookie('__Host-session') // string | undefined

setCookie('__Host-session', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  path: '/',
  maxAge: 60 * 60 * 24,
})

deleteCookie('__Host-session', { path: '/' })
```

The options object is `CookieSerializeOptions` from `cookie-es`. Pass the same `path` (and `domain`, if any) to `deleteCookie` that you used to set it, or the browser keeps the original cookie.

## Sessions

Encrypted, cookie-backed sessions. `password` is required for every operation except `clearSession`, and must be at least 32 characters for the default `aes-256-cbc`.

```ts
import { clearSession, updateSession, useSession } from '@tanstack/react-start/server'
import { createServerFn } from '@tanstack/react-start'

// Build the config inside the request, not at module scope — on edge runtimes
// process.env is injected per request.
function sessionConfig() {
  return {
    password: process.env.SESSION_SECRET!,
    name: 'app-session',
    maxAge: 60 * 60 * 24 * 7,
  }
}

export const me = createServerFn({ method: 'GET' }).handler(async () => {
  const session = await useSession<{ userId: string }>(sessionConfig())
  return session.data
})

export const login = createServerFn({ method: 'POST' })
  .validator((d: { userId: string }) => d)
  .handler(async ({ data }) => {
    await updateSession(sessionConfig(), { userId: data.userId })
    return { ok: true }
  })

export const logout = createServerFn({ method: 'POST' }).handler(async () => {
  await clearSession({ name: 'app-session' }) // Partial<SessionConfig> — no password needed
  return { ok: true }
})
```

`SessionConfig` fields:

| Field | Type | Default |
| --- | --- | --- |
| `password` | `string` | required (min 32 chars for aes-256-cbc) |
| `maxAge` | `number` (seconds) | none |
| `name` | `string` | `'start'` |
| `cookie` | `false \| CookieSerializeOptions` | secure, httpOnly, `path: '/'` |
| `sessionHeader` | `false \| string` | `'x-start-session'`, or `'x-{name}-session'` |
| `seal` | `SealOptions` | aes-256-cbc + sha256 |
| `crypto` | `Crypto` | platform `crypto` |
| `generateId` | `() => string` | `Crypto.randomUUID` |

API surface:

| Function | Returns |
| --- | --- |
| `useSession<T>(config)` | `Promise<SessionManager<T>>` — `{ id, data, update(), clear() }` |
| `getSession<T>(config)` | `Promise<Session<T>>` — `{ id, createdAt, data }` |
| `updateSession<T>(config, update?)` | `Promise<Session<T>>`; `update` may be a partial or `(oldData) => partial` |
| `sealSession(config)` | `Promise<string>` |
| `unsealSession(config, sealed)` | `Promise<Partial<Session>>` |
| `clearSession(config)` | `Promise<void>` — takes `Partial<SessionConfig>` |

`SessionConfig` is a public type export — `start-server-core`'s index does `export type { SessionConfig } from './session.js'`, and `@tanstack/react-start/server` re-exports it. Import it to annotate a shared session-config factory:

```ts
import type { SessionConfig } from '@tanstack/react-start/server'

function sessionConfig(): SessionConfig {
  return { password: process.env.SESSION_SECRET!, name: 'app-session', maxAge: 60 * 60 * 24 * 7 }
}
```

## Validated query strings

```ts
import { getValidatedQuery } from '@tanstack/react-start/server'
import { z } from 'zod'

const schema = z.object({ page: z.coerce.number().default(1), q: z.string().optional() })

// The explicit type argument is REQUIRED.
const query = await getValidatedQuery<typeof schema>(schema)
```

The parameter is declared as bare `StandardSchemaV1` while the return type is `InferOutput<TSchema>`, so inference has nothing to latch onto: `await getValidatedQuery(schema)` yields `unknown`. It takes a schema, not a callback.

## The three request phases

`createStartHandler` dispatches every request in order:

1. **Server function** — the url matches `serverFns.base` (default `/_serverFn`). Deserializes the payload, runs global request middleware, then function middleware, then the handler, and serializes the result.
2. **Server route** — matches the url against routes that declare `server.handlers`. Runs route middleware then the method handler. The handler may return a `Response`, `undefined`, or `next({ context })` to fall through.
3. **App SSR** — runs `beforeLoad`/`loader` for the matched chain, dehydrates state for hydration, and calls the handler callback (`defaultStreamHandler` or `defaultRenderHandler`) to render HTML.

## Custom server entry

`src/server.ts` is optional. The built-in handler is the default export of `@tanstack/react-start/server-entry`:

```ts
// src/server.ts
import handler, { createServerEntry } from '@tanstack/react-start/server-entry'

export default createServerEntry({
  fetch(request) {
    return handler.fetch(request)
  },
})
```

To swap the render strategy, build your own handler:

```ts
// src/server.ts
import { createStartHandler, defaultStreamHandler, defineHandlerCallback } from '@tanstack/react-start/server'
import { createServerEntry } from '@tanstack/react-start/server-entry'

const customHandler = defineHandlerCallback((ctx) => defaultStreamHandler(ctx))

export default createServerEntry({ fetch: createStartHandler(customHandler) })
```

`createStartHandler` accepts either a handler callback directly or `{ handler, transformAssets? }`. `defaultStreamHandler` streams; `defaultRenderHandler` renders to a single string. `requestHandler(handler)` adapts a handler to a `(request, opts)` function for hosts that need that shape.

## Typed `server.requestContext`

Inject per-request dependencies with types. This augmentation is hand-written, and it goes on **`@tanstack/react-router`**, not `@tanstack/react-start`:

```ts
// src/server.ts
import handler, { createServerEntry } from '@tanstack/react-start/server-entry'

declare module '@tanstack/react-router' {
  interface Register {
    server: { requestContext: { db: Db; tenantId: string } }
  }
}

export default createServerEntry({
  fetch(request) {
    return handler.fetch(request, { context: { db, tenantId: 't1' } })
  },
})
```

Once `requestContext` is registered as a non-`undefined` type, the second argument to `handler.fetch` becomes **required** — the handler type flips signature based on whether its options object has any required key. That is the error you will see if you register the type and forget to pass the context.

The options object also carries `onEarlyHints`, `responseLinkHeader`, and `inlineCss` at the top level. A per-request CSP **`nonce` goes inside `context`**, not beside it — `RequestOptions` intersects the early-hints and inline-CSS options with a `{ context?: TRequestContext & { nonce?: string } }` branch:

```ts
handler.fetch(request, { context: { nonce } }) // correct
handler.fetch(request, { nonce })              // TS2353: 'nonce' does not exist in type 'RequestOptions<Register>'
```

## CDN asset rewriting

```ts
import { createStartHandler, defaultStreamHandler, getRequest } from '@tanstack/react-start/server'
import { createServerEntry } from '@tanstack/react-start/server-entry'

export default createServerEntry({
  fetch: createStartHandler({
    handler: defaultStreamHandler,
    transformAssets: 'https://cdn.example.com',
  }),
})
```

The string shorthand prefixes every emitted asset url. The object form takes `{ transform: ({ url }) => ({ href }), cache?: boolean }` for per-request decisions, e.g. reading a `x-cdn-base` header via `getRequest()`. With `server.build.inlineCss` enabled and `inlineCss.transformAssets` on, `url(...)` references inside inlined CSS are rewritten too.

## Early Hints and inline CSS

Both experimental, both per-request options on `handler.fetch`:

```ts
handler.fetch(request, {
  onEarlyHints: ({ links }) => {
    /* write a 103 response using the runtime's own API */
  },
  responseLinkHeader: true, // fallback: append collected Link values to the final response
  inlineCss: false, // opt this request out of build-time inlined CSS
})
```

`onEarlyHints` only fires in production (`TSS_DEV_SERVER !== 'true'`). It runs in two phases, `'static'` (manifest preloads and stylesheets for matched routes) and `'dynamic'` (route `head().links`, skipped for redirects). Browsers generally honour only the first 103 per navigation, so write at most one.

## Custom client entry

`src/client.tsx` is also optional:

```tsx
// src/client.tsx
import { StrictMode } from 'react'
import { hydrateRoot } from 'react-dom/client'
import { StartClient } from '@tanstack/react-start/client'

hydrateRoot(
  document,
  <StrictMode>
    <StartClient />
  </StrictMode>,
)
```

`StartClient` takes **no props** — the router comes from a virtual module, so `<StartClient router={router} />` is a type error. `hydrateStart()` is available if you need the router instance before rendering. `RouterProvider` is not used in Start; `StartClient` / `StartServer` own it.

## Cache-Control safety

If a handler reads a cookie, session, or auth header, its response is not `public`. `Cache-Control: public, max-age=N` authorises every CDN and shared proxy between you and the user to replay one user's response to the next.

```ts
// identity-dependent — private plus Vary, so any cache that stores it keys by identity
setResponseHeader('Cache-Control', 'private, max-age=60')
setResponseHeader('Vary', 'Cookie, Authorization')

// sensitive — opt out entirely
setResponseHeader('Cache-Control', 'no-store')
```

Use the singular setter here specifically. Writing this through `setResponseHeaders` is the worst
case of the no-op described above: the call type-checks, sets nothing, and the response goes out
with no `Cache-Control` at all — so a shared proxy applies its own heuristic freshness to a
response you meant to mark `no-store`.

Reach for `public` only when the response is byte-for-byte identical regardless of who asks.

# Middleware, CSRF, and server routes

## Contents

- The two middleware kinds
- Request middleware: options, response mutation, short-circuiting
- Function middleware: `.client()` / `.server()` option objects
- `sendContext` client to server, and server to client
- Middleware validators
- Header and fetch precedence
- Global registration via `createStart`
- `createCsrfMiddleware` full options
- Auth: the middleware factory pattern
- The security ladder: shape check is not access check
- Server routes: full type surface
- `createHandlers` and per-method middleware
- Falling through to SSR with `next()`
- File-route conventions and collisions

## The two middleware kinds

```ts
import { createMiddleware } from '@tanstack/react-start'

// The `type` option is the union 'request' | 'function'. The `MiddlewareType`
// alias is declared internally but NOT re-exported, so importing it by name
// fails with TS2305. The exported type names are `RequestMiddleware`,
// `FunctionMiddleware`, `AnyRequestMiddleware`, and `AnyFunctionMiddleware`.
const requestMw = createMiddleware() // or createMiddleware({ type: 'request' })
const functionMw = createMiddleware({ type: 'function' })
```

To annotate middleware in your own helper signatures, use the exported aliases. The kind is carried on the internal `'~types'.type` field, so the wrong kind is rejected at the call site rather than inside the helper:

```ts
import type { AnyFunctionMiddleware, AnyRequestMiddleware } from '@tanstack/react-start'

export function requestChain(...mw: Array<AnyRequestMiddleware>) { return mw }
export function functionChain(...mw: Array<AnyFunctionMiddleware>) { return mw }

requestChain(functionMw) // TS2345: '"function"' is not assignable to type '"request"'
```

A bare `createMiddleware()` resolves to **request** middleware. `createMiddleware()` has no `.handler()` method at all — that API was removed.

| | Request middleware | Function middleware |
| --- | --- | --- |
| Methods | `.middleware()`, `.server()` | `.middleware()`, `.validator()`, `.client()`, `.server()` |
| Enforced order | `middleware → server` | `middleware → validator → client → server` |
| Scope | SSR renders, server routes, server functions | `createServerFn` invocations only |
| Can depend on | request middleware only | request **and** function middleware |
| Input validation | no | yes |
| Client-side phase | no | yes |
| Global slot | `createStart({ requestMiddleware })` | `createStart({ functionMiddleware })` |
| Attachable to `server.middleware` on routes | yes | no |

Every `.client()` and `.server()` callback **must return the result of `next()`**. The result type literally carries a property named `'use functions must return the result of next()'`, so forgetting produces a confusing but recognizable type error.

## Request middleware

Shape of what `.server()` receives, with generic parameters elided for readability:

```ts
interface RequestServerOptions {
  request: Request
  pathname: string
  context: AssignAllServerRequestContext // accumulated from upstream middleware
  next: <TServerContext = undefined>(options?: { context?: TServerContext }) => Promise<RequestServerResult>
  handlerType: 'serverFn' | 'router'
  serverFnMeta?: ServerFnMeta // present only for server-function requests
}

interface RequestServerResult {
  request: Request
  pathname: string
  context: AssignAllServerRequestContext
  response: Response // mutable
}
```

Two capabilities most docs omit: the awaited `next()` result exposes the outgoing `Response`, and returning a bare `Response` short-circuits the chain.

```ts
import { createMiddleware } from '@tanstack/react-start'

// Add a header to every outgoing response.
export const timingHeader = createMiddleware().server(async ({ next }) => {
  const started = Date.now()
  const result = await next()
  result.response.headers.set('Server-Timing', `total;dur=${Date.now() - started}`)
  return result
})

// Short-circuit: block a path before anything else runs.
export const blockLegacy = createMiddleware().server(async ({ next, pathname }) => {
  if (pathname.startsWith('/legacy')) return new Response('Gone', { status: 410 })
  return next()
})
```

`handlerType` lets one global middleware behave differently for RPC traffic (`'serverFn'`) and page/SSR traffic (`'router'`). `serverFnMeta` (`{ id, name, filename }`) is only populated for `'serverFn'`.

## Function middleware option objects

```ts
interface FunctionMiddlewareClientFnOptions {
  data // intersection of all validator INPUTS in the chain
  context // client context accumulated before next()
  sendContext // client → server values accumulated by upstream middleware (untrusted on the server)
  method: Method
  signal: AbortSignal
  serverFnMeta: ClientFnMeta // { id } only — no name/filename on the client
  filename: string
  fetch?: CustomFetch
  next: (ctx?: {
    context?: TNewClientContext
    sendContext?: TSendContext // client → server, must be serializable
    headers?: HeadersInit
    fetch?: CustomFetch
  }) => Promise<FunctionClientResultWithContext>
}

interface FunctionMiddlewareServerFnOptions {
  data // intersection of all validator OUTPUTS in the chain
  context
  method: Method
  serverFnMeta: ServerFnMeta // { id, name, filename }
  signal: AbortSignal
  next: (ctx?: {
    context?: TNewServerContext // stays on the server
    sendContext?: TSendContext // server → client, must be serializable
  }) => Promise<FunctionServerResultWithContext>
}
```

Server → client values set by an upstream `.server(({ next }) => next({ sendContext }))` are **not** on the client option object — `.client()` runs before the request exists. They appear on `result.context` after `await next()` inside `.client()`, as in the example below.

`.client()` callbacks **also run on the server during SSR**, because the server function is invoked directly rather than over HTTP. Browser globals there throw `ReferenceError`. Guard with `typeof window !== 'undefined'` or move the read to cookies/headers.

## `sendContext` both directions

```ts
import { createMiddleware } from '@tanstack/react-start'

// server → client
const serverTimer = createMiddleware({ type: 'function' }).server(async ({ next }) =>
  next({ sendContext: { serverTime: new Date() } }),
)

const clientLogger = createMiddleware({ type: 'function' })
  .middleware([serverTimer])
  .client(async ({ next }) => {
    const result = await next()
    console.log('server time:', result.context.serverTime)
    return result
  })
```

Client-to-server `sendContext` is untrusted input. See the security ladder below.

## Middleware validators

Function middleware can validate input, and its output intersects into every downstream `data`:

```ts
import { createMiddleware } from '@tanstack/react-start'
import { z } from 'zod'

export const paginated = createMiddleware({ type: 'function' })
  .validator(z.object({ page: z.number().int().min(1).default(1) }))
  .server(async ({ next, data }) => next({ context: { page: data.page } }))
```

`.inputValidator()` is the deprecated spelling of the same method and emits compiler warnings.

## Header and fetch precedence

Headers set through client middleware `next({ headers })` merge across the chain.

**Headers and fetch resolve in opposite directions with respect to the call site.** Call-site headers *seed* the chain and every middleware merges on top of them, so middleware wins. The call-site fetch is pinned in `_callSiteFetch` and short-circuits every middleware value, so the call site wins.

| Precedence | Headers | Fetch |
| --- | --- | --- |
| Highest | later middleware | call site (`fn({ fetch })`) |
| | earlier middleware | later middleware |
| | call site (`fn({ headers })`) | earlier middleware |
| | — | `createStart({ serverFns: { fetch } })` |
| Lowest | — | global `fetch` |

Header merging is `mergeHeaders(ctx.headers, userCtx.headers)` inside `next()`, and `mergeHeaders` reduces left-to-right with `set()`, so the last writer wins — the middleware. `set-cookie` is the exception: it is appended, not replaced, so cookies from every layer survive.

Practical consequence: do **not** rely on a call-site `Authorization`, idempotency key, or trace header to beat a middleware default — it will silently lose on the wire. The merged `headers` are present on the client middleware context at runtime but are **not** declared on `FunctionMiddlewareClientFnOptions`, so a middleware cannot type-safely read what the call site sent. Route the per-call value through the validator instead, and let the middleware decide:

```ts
const traced = createMiddleware({ type: 'function' })
  .validator((input: { traceId?: string }) => input)
  .client(async ({ next, data }) =>
    next({ headers: { 'x-trace-id': data.traceId ?? crypto.randomUUID() } }),
  )
```

Otherwise, simply do not set that header in middleware and let the call site own it outright.

Custom fetch only applies on the client; during SSR the handler is called directly.

## Global registration

```ts
// src/start.ts
import { createCsrfMiddleware, createStart } from '@tanstack/react-start'
import { timingHeader } from './server/timing'
import { auditLog } from './server/audit'

export const startInstance = createStart(() => ({
  requestMiddleware: [createCsrfMiddleware({ filter: (ctx) => ctx.handlerType === 'serverFn' }), timingHeader],
  functionMiddleware: [auditLog],
}))
```

Global middleware context only appears in `createServerFn` handler types once the generated `Register['config']` line exists in `routeTree.gen.ts`, which requires the export to be named `startInstance`.

## `createCsrfMiddleware`

Server functions are same-origin RPC endpoints; this middleware validates `Sec-Fetch-Site`, then `Origin`, then `Referer`.

| Option | Type | Default |
| --- | --- | --- |
| `filter` | `(ctx: RequestServerOptions) => boolean \| Promise<boolean>` | undefined — validates every request the middleware sees |
| `origin` | `string \| Array<string> \| (value, ctx) => boolean \| Promise<boolean>` | the trusted request origin |
| `secFetchSite` | same matcher shape over `'same-origin' \| 'same-site' \| 'cross-site' \| 'none'` | `'same-origin'` |
| `referer` | `boolean \| ((referer: string, ctx) => boolean \| Promise<boolean>)` | `true` (used as a fallback when the other two headers are absent) |
| `allowRequestsWithoutOriginCheck` | `boolean` | `false` |
| `failureResponse` | `Response \| ((ctx) => Response \| Promise<Response>)` | `new Response('Forbidden', { status: 403 })` |

**The auto-install rule.** With no `src/start.ts`, Start uses `[createCsrfMiddleware({ filter: (ctx) => ctx.handlerType === 'serverFn' })]` as the request-middleware chain for you. The moment a `startInstance` exists, only your `requestMiddleware` array runs — protection disappears unless you add it back. The only signal is a dev-only `console.warn`; production is silent. `isCsrfRequestAllowed(opts, ctx)` and `getCsrfRequestValidationResult(opts, ctx)` are exported if you need the check without the middleware, and `csrfSymbol` is the brand Start looks for when deciding whether to warn.

The default `filter` narrows to server functions. Dropping the filter also validates SSR page navigations, which will reject legitimate cross-site top-level GETs — keep the filter unless you have measured the alternative.

## Auth: the middleware factory pattern

```ts
// src/server/auth-middleware.ts
import { createMiddleware } from '@tanstack/react-start'
import { getCookie } from '@tanstack/react-start/server'

export const authMiddleware = createMiddleware({ type: 'function' }).server(async ({ next }) => {
  const token = getCookie('__Host-session')
  const session = token ? await db.sessions.findValid(token) : null
  if (!session) throw new Error('Unauthorized')
  return next({ context: { session } })
})

export function requirePermissions(permissions: Record<string, Array<string>>) {
  return createMiddleware({ type: 'function' })
    .middleware([authMiddleware])
    .server(async ({ next, context }) => {
      if (!(await auth.hasPermission(context.session, permissions))) throw new Error('Forbidden')
      return next()
    })
}
```

`authMiddleware` above is a **function** middleware, so it works only on `createServerFn`. Server routes need a parallel **request** middleware — the two are not interchangeable (see the collision note under `createHandlers`):

```ts
// src/server/auth-request.ts
import { createMiddleware } from '@tanstack/react-start'
import { getCookie } from '@tanstack/react-start/server'

export const requireSessionRequest = createMiddleware().server(async ({ next }) => {
  const token = getCookie('__Host-session')
  const session = token ? await db.sessions.findValid(token) : null
  // Request middleware can short-circuit by returning a bare Response.
  if (!session) return new Response('Unauthorized', { status: 401 })
  return next({ context: { session } })
})
```

```ts
import { createServerFn } from '@tanstack/react-start'
import { requirePermissions } from '~/server/auth-middleware'

export const getClients = createServerFn({ method: 'GET' })
  .middleware([requirePermissions({ client: ['read'] })])
  .handler(async ({ context }) => db.clients.findMany({ where: { orgId: context.session.orgId } }))
```

Route `beforeLoad` is navigation UX. It does not run when someone POSTs directly to the RPC url. Attach the middleware to every server function and server route that touches private data, and test the direct unauthenticated call.

Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, finite `Max-Age`, and prefer the `__Host-` name prefix (which requires no `Domain`, `Path=/`, and `Secure`). Rotate the session on login, logout, password change, and any role change. Never read the session secret at module scope.

## The security ladder

Layer 1, wrong — no validation:

```ts
.server(async ({ next, context }) => {
  await db.query(`SELECT * FROM workspace_${context.workspaceId}`) // injectable and tenant-walkable
  return next()
})
```

Layer 2, still wrong — shape only. A well-formed UUID is *some* workspace, not *this user's* workspace:

```ts
.server(async ({ next, context }) => {
  const workspaceId = z.string().uuid().parse(context.workspaceId)
  return next({ context: { workspaceId } })
})
```

Layer 3, correct — shape **and** access, with the principal coming from a server-trusted source:

```ts
import { createMiddleware } from '@tanstack/react-start'
import { z } from 'zod'
import { authMiddleware } from './auth-middleware'

export const workspaceMiddleware = createMiddleware({ type: 'function' })
  .middleware([authMiddleware]) // session from the cookie, never from sendContext
  .client(async ({ next }) => next({ sendContext: { workspaceId: currentWorkspaceId() } }))
  .server(async ({ next, context }) => {
    const workspaceId = z.string().uuid().parse(context.workspaceId)
    const member = await db.memberships.find({ userId: context.session.userId, workspaceId })
    if (!member) throw new Error('Not a member of this workspace')
    return next({ context: { workspaceId } })
  })
```

## Server routes: full type surface

Generic parameters elided for readability:

```ts
interface RouteServerOptions {
  middleware?: ReadonlyArray<AnyRequestMiddleware>
  handlers?:
    | Partial<Record<RouteMethod, RouteMethodHandlerFn>>
    | ((opts: { createHandlers: CreateHandlersFn }) => CustomHandlerFunctionsRecord)
}

type RouteMethod = 'ANY' | 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'OPTIONS' | 'HEAD'
type RouteMethodResult<TContext> = Response | undefined | { isNext: true; context: TContext }

interface RouteMethodHandlerCtx {
  request: Request
  params: ResolveAllParamsFromParent // path params, including parents
  context: AssignAllMethodContext // route middleware plus this method's middleware
  pathname: string
  next: <TContext = undefined>(options?: { context?: TContext }) => { isNext: true; context: TContext }
}

interface RouteMethodBuilderOptions {
  handler?: RouteMethodHandlerFn
  middleware?: ReadonlyArray<AnyRequestMiddleware>
}
```

`server.middleware` accepts **request** middleware only. An unmatched `HEAD` falls back to `GET`, then to `ANY`, per RFC 9110.

## `createHandlers` and per-method middleware

The object form of `handlers` cannot carry per-method middleware; the callback form can, and the two compose — route-level middleware runs first.

**Both `middleware` slots here are `ReadonlyArray<AnyRequestMiddleware>`.** Reusing the `{ type: 'function' }` `authMiddleware` from the section above fails with `TS2322: Type '"function"' is not assignable to type '"request"'`, so this example uses `requireSessionRequest` instead. `validateBody` must likewise be a request middleware.

```ts
import { createFileRoute } from '@tanstack/react-router'
import { requireSessionRequest } from '~/server/auth-request'
import { validateBody } from '~/server/validate-body'

export const Route = createFileRoute('/api/posts')({
  server: {
    middleware: [requireSessionRequest], // all methods
    handlers: ({ createHandlers }) =>
      createHandlers({
        GET: async () => Response.json(await db.posts.findMany()),
        POST: {
          middleware: [validateBody], // POST only, after requireSessionRequest
          handler: async ({ request }) => Response.json(await db.posts.create(await request.json()), { status: 201 }),
        },
      }),
  },
})
```

## Falling through to SSR with `next()`

Returning `next({ context })` from a handler declines to produce a response and lets the normal SSR pipeline render the route, contributing typed values to that route chain's `serverContext`:

```ts
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/reports/$id')({
  server: {
    handlers: {
      GET: async ({ request, params, next }) => {
        if (request.headers.get('accept')?.includes('application/pdf')) {
          return new Response(await renderPdf(params.id), { headers: { 'Content-Type': 'application/pdf' } })
        }
        return next({ context: { renderedAt: Date.now() } })
      },
    },
  },
  loader: ({ serverContext }) => ({ renderedAt: serverContext?.renderedAt }),
  component: Report,
})
```

`serverContext` is optional on `beforeLoad` / `loader` because it is absent during client-side navigation — the server route did not run.

## File-route conventions and collisions

| File | Route |
| --- | --- |
| `routes/users.ts` | `/users` |
| `routes/users/$id.ts` | `/users/$id` |
| `routes/api/file/$.ts` | `/api/file/$` (splat, read via `params._splat`) |
| `routes/my-script[.]js.ts` | `/my-script.js` (escaped dot) |
| `routes/sitemap[.]xml.ts` | `/sitemap.xml` |

The generator checks full-path uniqueness only across **childless leaf** routes — it filters to `d.children === undefined` before comparing, and separately treats a parent whose children include an `index` as a legitimate branch. So:

| Combination | Result |
| --- | --- |
| `routes/users.ts` + `routes/users/index.ts` | **legal** — the parent-layout plus index pair. `users.ts` gains a child, so it is excluded from the check |
| `routes/users.ts` + `routes/users/route.ts` | error — the parent is declared twice, both inferring `/users` |
| `routes/users.index.ts` + `routes/users/index.ts` | error — two leaves both inferring `/users/` |
| `routes/users.detail.ts` + `routes/users/detail.ts` | error — two leaves both inferring `/users/detail` |

The message is `Conflicting configuration paths were found for the following routes: "/users", "/users". Please ensure each Route has a unique full path.` A single file can hold both `server.handlers` and a `component` — useful for a route that serves HTML to browsers and JSON to API clients.

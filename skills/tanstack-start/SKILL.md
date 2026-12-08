---
name: tanstack-start
description: >-
  Full-stack React framework on TanStack Router: createServerFn RPCs, request and function
  middleware, server routes, app config via createStart in src/start.ts, selective SSR, and
  the tanstackStart() Vite/Rsbuild plugin. Use when working with @tanstack/react-start —
  createServerFn with .validator(), createMiddleware, createCsrfMiddleware, server route
  handlers, getRequest/setResponseHeaders/useSession from @tanstack/react-start/server,
  wiring vite.config.ts, ssr false or 'data-only', SPA mode, prerendering, deploying to
  Cloudflare/Netlify/Nitro, or replacing app.config.ts, Vinxi, createAPIFileRoute,
  registerGlobalMiddleware, or .inputValidator() code.
---

# TanStack Start

TanStack Start is TanStack Router plus a server: `createServerFn` RPCs, server routes, middleware, streaming SSR, and a Vite or Rsbuild plugin that generates the route tree and splits the client/server bundles. It is **not** Next.js or Remix — no `"use server"`, no `getServerSideProps`, no `app/layout.tsx`, no `react-router-dom`. Every routing API (`createFileRoute`, `Link`, `Outlet`, loaders, search params, `redirect`, `notFound`) still comes from `@tanstack/react-router`; Start adds the server half plus a handful of route options by module augmentation.

Verified against `@tanstack/react-start` 1.168.34, `@tanstack/start-client-core` 1.170.14, `@tanstack/start-server-core` 1.169.17, `@tanstack/start-plugin-core` 1.171.25. Officially a v1 Release Candidate on the `1.x` `latest` tag. **The version numbers are deliberately skewed** — `react-start@1.168` bundles `start-client-core@1.170` — so never gate a feature on the `@tanstack/react-start` version; read `node_modules/@tanstack/start-client-core/package.json`.

## Three things that cause the most damage

1. **Everything is isomorphic by default.** `loader` and `beforeLoad` run on the server *and* in the browser. A DB call or a secret read in a loader ships to the client. Server-only work belongs in `createServerFn`.
2. **A server function is a public HTTP endpoint** at `/_serverFn/...`. Route `beforeLoad` protects the route's UI, never the RPC. Every server function touching private data needs middleware or an in-handler check.
3. **Two export names are load-bearing.** `src/router.tsx` must export `getRouter` (required file); `src/start.ts` must export `startInstance` (optional file). The generated footer in `routeTree.gen.ts` imports both by name, so a rename breaks type-checking there (TS2305). The *runtime* failure modes differ: a renamed `getRouter` throws when the handler calls `routerEntry.getRouter()`, while a renamed `startInstance` fails silently — Start falls back to CSRF-only request middleware, your global middleware never runs, and `Register['config']` is dropped.

## Setup

```bash
npm i @tanstack/react-start @tanstack/react-router react react-dom
npm i -D vite @vitejs/plugin-react typescript @types/react @types/react-dom
```

```ts
// vite.config.ts
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import viteReact from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    tanstackStart(), // MUST precede viteReact()
    viteReact(),
  ],
})
```

There is no `@tanstack/react-start/config`, no `app.config.ts`, no Vinxi, and no `target` / `server.preset` option. Do **not** add `@tanstack/router-plugin` separately — route generation lives inside `tanstackStart({ router: { ... } })`. Leave `verbatimModuleSyntax` off in `tsconfig.json`; it leaks server bundles into the client bundle.

```tsx
// src/router.tsx — REQUIRED file, export name must be `getRouter`
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

export function getRouter() {
  return createRouter({ routeTree, scrollRestoration: true, defaultPreload: 'intent' })
}
```

```tsx
// src/routes/__root.tsx
import type { ReactNode } from 'react'
import { HeadContent, Outlet, Scripts, createRootRoute } from '@tanstack/react-router'

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { title: 'My App' },
    ],
  }),
  shellComponent: RootShell,
  component: () => <Outlet />,
})

function RootShell({ children }: { children: ReactNode }) {
  return (
    <html>
      <head>
        <HeadContent />
      </head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  )
}
```

Put the `<html>` document in `shellComponent`, not in `component`. The shell is always server-rendered, which is what makes `ssr: false` legal on the root route. Missing `<Scripts />` means no client JS and no hydration; missing `<HeadContent />` means no title or meta.

**The `Register` augmentation is code-generated.** The plugin writes this footer into `src/routeTree.gen.ts` — do not hand-write it, and note the augmented module is `@tanstack/react-start`, not `@tanstack/react-router`:

```ts
declare module '@tanstack/react-start' {
  interface Register {
    ssr: true
    router: Awaited<ReturnType<typeof getRouter>>
    config: Awaited<ReturnType<typeof startInstance.getOptions>>
  }
}
```

The `config` line is what makes global middleware context and custom serialization adapters flow into every `createServerFn` handler's types. It is emitted only when `src/start.ts` exists and exports `startInstance`.

## Choosing an approach

| Goal | Use this |
| --- | --- |
| Read data for a route | `createServerFn({ method: 'GET' })`, called from `loader` |
| Mutate data from a component | `createServerFn({ method: 'POST' })` wrapped in `useServerFn`, then `router.invalidate()` |
| `PUT` / `PATCH` / `DELETE`, webhooks, non-JS clients, files | server route: `createFileRoute(...)({ server: { handlers } })` — server functions are `GET`/`POST` only |
| Cross-cutting logic for server functions only | `createMiddleware({ type: 'function' })` |
| Cross-cutting logic for every request (SSR + routes + fns) | `createMiddleware()` (request middleware) |
| Global middleware, serialization adapters, default SSR mode | `createStart(() => ({ ... }))` in `src/start.ts` |
| Read request / write response headers / cookies / sessions | `@tanstack/react-start/server` inside a handler |
| One symbol behaving differently per environment | `createIsomorphicFn().server(...).client(...)` |
| A whole module that must never reach the client | `*.server.ts` filename or `import '@tanstack/react-start/server-only'` |
| Skip server render for one route | `ssr: false` (or `'data-only'` to keep the server loader) |
| Ship a static shell, no server render at all | `tanstackStart({ spa: { enabled: true } })` |
| Delay hydration of a heavy subtree | `<Hydrate when={...}>` from `@tanstack/react-start` |
| Deploy | the host's own Vite plugin (`@cloudflare/vite-plugin`, `@netlify/vite-plugin-tanstack-start`, `nitro/vite`) |

## Server functions

Builder order is type-enforced: `.middleware()` → `.validator()` → `.handler()`. `.handler()` returns the callable.

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { createServerFn } from '@tanstack/react-start'
import { z } from 'zod'
import { findPostsByAuthor } from '~/db/posts.server'

const getPosts = createServerFn({ method: 'GET' })
  .validator(z.object({ authorId: z.string().uuid() }))
  .handler(async ({ data }) => ({ posts: await findPostsByAuthor(data.authorId) }))

export const Route = createFileRoute('/authors/$authorId/posts')({
  loader: ({ params }) => getPosts({ data: { authorId: params.authorId } }),
  component: PostList,
})

function PostList() {
  const { posts } = Route.useLoaderData()
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>
}
```

`.validator()` is the canonical validator method. `.inputValidator()` still exists but is `@deprecated` and emits compiler warnings — a lot of 2025-era material teaches it. It accepts a plain function or any Standard Schema (Zod, Valibot, ArkType).

Options are only `{ method, strict }`. `method` defaults to `'GET'`; only `'GET'` and `'POST'` exist. `strict` (default `true`) is a **type-level** serializability check on validator input and handler output — `strict: false` or `strict: { output: false }` relaxes the types without changing runtime behavior. There is no `response` option: to return a raw response, just return a `Response` from the handler.

For mutations called from a component, wrap in `useServerFn`:

```tsx
import { useRouter } from '@tanstack/react-router'
import { createServerFn, useServerFn } from '@tanstack/react-start'
import { z } from 'zod'
import { authMiddleware } from '~/server/auth-middleware'

const updateTitle = createServerFn({ method: 'POST' })
  .middleware([authMiddleware])
  .validator(z.object({ id: z.string(), title: z.string().min(1) }))
  .handler(async ({ data, context }) => {
    await db.posts.update(data.id, { title: data.title, userId: context.session.userId })
    return { ok: true }
  })

function TitleForm({ id }: { id: string }) {
  const router = useRouter()
  const submit = useServerFn(updateTitle)

  return (
    <form
      onSubmit={async (event) => {
        event.preventDefault()
        const title = String(new FormData(event.currentTarget).get('title'))
        await submit({ data: { id, title } })
        await router.invalidate()
      }}
    >
      <input name="title" />
      <button type="submit">Save</button>
    </form>
  )
}
```

`useServerFn` is **required** when the function can `throw redirect()` — the hook catches the redirect and calls `router.navigate()`. It does **not** handle `notFound()`: the implementation only branches on `isRedirect`, so a thrown `notFound()` is re-thrown to your caller unchanged and never reaches `notFoundComponent`. Throw `notFound()` only from `loader` / `beforeLoad`, where the router handles it; from a component-invoked function, catch it yourself. `useServerFn` is a harmless pass-through otherwise, so wrap by default.

Streaming uses an async generator (a typed `ReadableStream` return also works):

```ts
import { createServerFn } from '@tanstack/react-start'

export const streamTokens = createServerFn().handler(async function* () {
  for (const content of ['a', 'b', 'c']) yield { content }
})

// client: for await (const chunk of await streamTokens()) console.log(chunk.content)
```

## Global config and middleware (`src/start.ts`)

`createStart` takes a **function returning options** (may be async) and the export must be named `startInstance`.

```ts
// src/start.ts
import { createCsrfMiddleware, createMiddleware, createStart } from '@tanstack/react-start'

const requestLogger = createMiddleware().server(async ({ next, request, pathname, handlerType }) => {
  const started = Date.now()
  const result = await next({ context: { requestId: crypto.randomUUID() } })
  console.log(handlerType, request.method, pathname, Date.now() - started)
  return result
})

export const startInstance = createStart(() => ({
  // Required once this file exists — see the CSRF note below.
  requestMiddleware: [createCsrfMiddleware({ filter: (ctx) => ctx.handlerType === 'serverFn' }), requestLogger],
  functionMiddleware: [],
  serializationAdapters: [],
  defaultSsr: true,
}))
```

**Creating `src/start.ts` silently disables Start's automatic CSRF protection.** With no start instance, Start installs `createCsrfMiddleware({ filter: (ctx) => ctx.handlerType === 'serverFn' })` for you. As soon as a `startInstance` exists, only your `requestMiddleware` array runs. The only signal is a dev-mode `console.warn` ("TanStack Start server functions are not protected by the CSRF middleware") — production is silent and unprotected. Suppress the warning deliberately with `tanstackStart({ serverFns: { disableCsrfMiddlewareWarning: true } })`.

Two distinct middleware kinds. **`createMiddleware()` has no `.handler()`** — that method does not exist.

| | Request middleware | Function middleware |
| --- | --- | --- |
| Created with | `createMiddleware()` | `createMiddleware({ type: 'function' })` |
| Methods | `.middleware()`, `.server()` | `.middleware()`, `.validator()`, `.client()`, `.server()` |
| Runs for | every request: SSR, server routes, server fns | `createServerFn` calls only |
| May depend on | request middleware | request **and** function middleware |
| Global slot | `createStart({ requestMiddleware })` | `createStart({ functionMiddleware })` |
| Attach to server routes | yes | no |

Request middleware `.server()` receives `{ request, pathname, context, next, handlerType, serverFnMeta? }`, and `await next()` resolves to `{ request, pathname, context, response }` — so it can mutate the outgoing `Response`, or short-circuit by returning a bare `Response`.

```ts
// src/server/auth-middleware.ts
import { createMiddleware } from '@tanstack/react-start'
import { getCookie } from '@tanstack/react-start/server'

// For createServerFn only.
export const authMiddleware = createMiddleware({ type: 'function' }).server(async ({ next }) => {
  const token = getCookie('session')
  const session = token ? await db.sessions.findValid(token) : null
  if (!session) throw new Error('Unauthorized')
  return next({ context: { session } })
})

// For server routes. The function middleware above is NOT assignable to
// `server.middleware`, which is typed `ReadonlyArray<AnyRequestMiddleware>`.
export const requireSessionRequest = createMiddleware().server(async ({ next }) => {
  const token = getCookie('session')
  const session = token ? await db.sessions.findValid(token) : null
  if (!session) return new Response('Unauthorized', { status: 401 })
  return next({ context: { session } })
})
```

Attach one to **every** server function or server route that reads or writes private data. Validating the *shape* of a client-sent id (`z.string().uuid()`) is not authorization — re-check it against the session principal before using it as a filter.

## Server routes

Server routes live in the same `src/routes` tree and use the `server` property. They accept the full HTTP method set: `ANY | GET | POST | PUT | PATCH | DELETE | OPTIONS | HEAD` (a missing `HEAD` falls back to `GET`, then `ANY`).

**`server.middleware` and per-method `middleware` accept request middleware only.** Passing a `{ type: 'function' }` middleware is a compile error: `Type '"function"' is not assignable to type '"request"'`.

```ts
// src/routes/api/users.ts
import { createFileRoute } from '@tanstack/react-router'
import { requireSessionRequest } from '~/server/auth-middleware'

export const Route = createFileRoute('/api/users')({
  server: {
    middleware: [requireSessionRequest], // request middleware; applies to all handlers
    handlers: {
      GET: async () => Response.json(await db.users.findMany()),
      POST: async ({ request }) =>
        Response.json(await db.users.create(await request.json()), { status: 201 }),
    },
  },
})
```

Per-method middleware needs the `createHandlers` callback form:

```ts
import { createFileRoute } from '@tanstack/react-router'
import { requireSessionRequest } from '~/server/auth-middleware'

export const Route = createFileRoute('/api/data')({
  server: {
    handlers: ({ createHandlers }) =>
      createHandlers({
        GET: async () => Response.json({ public: true }),
        POST: {
          middleware: [requireSessionRequest],
          handler: async ({ context }) => Response.json({ user: context.session.user }),
        },
      }),
  },
})
```

A handler receives `{ request, params, context, pathname, next }` and may return a `Response`, `undefined`, or `next({ context })` to fall through to normal SSR while contributing typed `serverContext` to that route's `beforeLoad` / `loader`. The same file can hold both `server.handlers` and a `component`.

## Where code runs

```ts
import { createClientOnlyFn, createIsomorphicFn, createServerOnlyFn } from '@tanstack/react-start'

const getSecret = createServerOnlyFn(() => process.env.API_SECRET) // throws on the client
const save = createClientOnlyFn((v: string) => localStorage.setItem('k', v)) // throws on the server

const log = createIsomorphicFn()
  .server((m: string) => console.log('[server]', m))
  .client((m: string) => console.log('[client]', m))
```

`createServerOnlyFn` / `createClientOnlyFn` throw in the wrong environment; a partially-implemented `createIsomorphicFn` is a silent no-op returning `undefined` instead. For whole modules, use a `*.server.ts` / `*.client.ts` filename or add `import '@tanstack/react-start/server-only'` at the top of the file. For components that must wait for the browser, use `<ClientOnly>` / `useHydrated()` from `@tanstack/react-router`.

Never read `process.env` at module scope: the value can be inlined into the client bundle, and on Cloudflare Workers env is injected per request so the read is `undefined` even on the server. Read it inside `.handler()`, `.server()`, or a route handler. Only `VITE_`-prefixed vars reach the browser, via `import.meta.env`.

## Rendering modes

```tsx
export const Route = createFileRoute('/dashboard')({
  ssr: 'data-only', // server beforeLoad + loader, client-only render
  loader: () => getStats(),
  component: Dashboard,
})
```

`ssr` accepts `true` (default), `false`, `'data-only'`, or a function of `({ params, search })` returning one of those. Children may only become **more restrictive** (`true` → `'data-only'` → `false`); a child `ssr: true` under a parent `ssr: false` is silently ignored. Change the global default with `createStart(() => ({ defaultSsr: false }))`.

Deferred hydration keeps a server-rendered subtree as inert HTML and, by default, moves its children into a separate chunk:

```tsx
import { Hydrate } from '@tanstack/react-start'
import { idle, visible } from '@tanstack/react-start/hydration'

<Hydrate when={visible({ rootMargin: '400px' })} prefetch={idle()}>
  <Reviews />
</Hydrate>
```

Strategies are `load()`, `idle()`, `visible()`, `media()`, `interaction()`, `condition()`, `never()`. `when` is required; `split` defaults to `true`. Passing a declarative `prefetch` strategy forbids `split: false` — a strategy can only prefetch a chunk that exists.

## Deployment

Hosting is "add the provider's own Vite plugin". There are no Nitro presets in Start's own config.

```ts
import { cloudflare } from '@cloudflare/vite-plugin'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import viteReact from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

// Cloudflare's plugin goes BEFORE tanstackStart().
export default defineConfig({
  plugins: [cloudflare({ viteEnvironment: { name: 'ssr' } }), tanstackStart(), viteReact()],
})
```

Cloudflare Workers additionally need `wrangler.jsonc` with `"main": "@tanstack/react-start/server-entry"` and `"compatibility_flags": ["nodejs_compat"]`, and there is no `.output/server/index.mjs` to `node`. Netlify: `@netlify/vite-plugin-tanstack-start`. Vercel / Railway / Node / Docker / Bun: `nitro` (plain `npm install nitro`, not `nitro-nightly`) via `import { nitro } from 'nitro/vite'`, then `node .output/server/index.mjs`.

## Pitfalls

- **Route generation and server-fn compilation silently misbehave** → `viteReact()` listed before `tanstackStart()`. Start's plugin must come first (Cloudflare's is the one exception, which goes before both).
- **Global middleware never runs and its context is missing from `context` types** → the `createStart` export is not named `startInstance`, so `startInstance?.getOptions()` resolves to nothing and Start substitutes CSRF-only middleware. A renamed `getRouter` is a *different* bug with a louder symptom: the request handler throws when it calls `routerEntry.getRouter()`.
- **`config: typeof startInstance['~types']` is a type error** → `StartInstance` has no `'~types'` (only `StartInstanceOptions` does). Use `Awaited<ReturnType<typeof startInstance.getOptions>>`.
- **`setResponseHeaders({ 'Cache-Control': 'no-store' })` fails with TS2353** → do not "fix" it by passing a `Headers`. The parameter type is a `Headers` interface but the body iterates `Object.entries()`, which is `[]` for a real `Headers`, so that form type-checks and sets nothing. Call `setResponseHeader('Cache-Control', 'no-store')` per header instead.
- **`getValidatedQuery(schema)` returns `unknown`** → the parameter is typed as bare `StandardSchemaV1`, so inference fails. Pass the type argument: `getValidatedQuery<typeof schema>(schema)`.
- **`prerender: { routes: [...] }` is not in the schema** → it fails to type-check (TS2353) in a typed `vite.config.ts`; in an untyped config or behind a cast, Zod silently strips it and nothing prerenders. Use `pages: [{ path }]`, `prerender.crawlLinks`, or `prerender.autoStaticPathsDiscovery`.
- **`ReferenceError: localStorage is not defined` from a middleware `.client()` callback** → `.client()` also runs on the server during SSR. Guard with `typeof window !== 'undefined'` or read cookies instead.
- **`Cache-Control: public` on an identity-dependent server function leaks data across tenants** via any shared cache. If the handler reads a cookie, session, or auth header, use `private` plus `Vary: Cookie, Authorization`, or `no-store`.
- **A violation that works in `vite dev` fails the production build** → import protection defaults to `mock` in dev and `error` in build. Reproduce with `importProtection: { behavior: 'error' }`.
- **`ssr: false` on the root route does nothing useful without `shellComponent`** → the `<html>` shell is always SSRed and must live in `shellComponent`.
- **`await getItems` returns a function, not data** → `createServerFn` returns a callable; write `await getItems()`.
- **Duplicate route paths error at build time** → only two *childless* files inferring the same full path collide, e.g. `routes/users.index.ts` + `routes/users/index.ts`, or a parent declared twice as `routes/users.ts` + `routes/users/route.ts`. `routes/users.ts` + `routes/users/index.ts` is **legal** — that is the parent-layout plus index pair, and the generator skips any node that has children.
- **`@tanstack/react-start/server` imported from a client module** is a denied specifier at build time and crashes at runtime (no AsyncLocalStorage context). Keep it inside server-fn handlers, middleware `.server()`, server route handlers, and `src/server.ts`.
- **`<Hydrate>` does nothing after a client navigation** → it can only reuse HTML from the initial document. It is not a general lazy-mount primitive.

## References

- [references/server-functions.md](references/server-functions.md) — complete `createServerFn` surface: `ServerFnCtx`, the returned fetcher (`.url`, `headers`, `signal`, `fetch`), `strict` semantics, every return shape (raw `Response`, async generator, `ReadableStream`, `RawStream`), `FormData` input, errors/`redirect`/`notFound`, the serializable type set, and custom serialization adapters. Open when writing or debugging an RPC.
- [references/middleware-and-server-routes.md](references/middleware-and-server-routes.md) — full option objects for both middleware kinds, `sendContext` in both directions, header and fetch precedence (they resolve in **opposite** directions relative to the call site), all `createCsrfMiddleware` options with defaults, middleware factories, the shape-check-vs-access-check security ladder, and the complete server-route type surface. Open for auth, context plumbing, or API endpoints.
- [references/server-runtime.md](references/server-runtime.md) — everything in `@tanstack/react-start/server`: request reads, response writes, cookies, the full session API and `SessionConfig` table, `getValidatedQuery`, `createStartHandler` and `transformAssets`, custom server and client entries, and typed `server.requestContext`. Open when touching the request/response layer.
- [references/rendering-and-hydration.md](references/rendering-and-hydration.md) — selective SSR including the functional form and inheritance, `shellComponent`, SPA mode, static prerendering, ISR via route `headers()`, the full `<Hydrate>` prop union and all seven strategies, plus experimental RSC including the full Vite/Rsbuild plugin wiring. Open when tuning what renders where.
- [references/config-and-deployment.md](references/config-and-deployment.md) — the complete `tanstackStart()` option table with defaults (Vite and Rsbuild), `importProtection` reference, and copy-paste deploy recipes for Cloudflare, Netlify, Nitro, Bun, and Rsbuild. Open when editing `vite.config.ts` or shipping.

Installing `@tanstack/react-start` also ships first-party per-topic skills under `node_modules/@tanstack/react-start/skills/` and `node_modules/@tanstack/start-client-core/skills/start-core/`. They are deeper than this file on server components and auth primitives, but are pinned to an older version and contain stale `setResponseHeaders({ ... })` and `createAPIFileRoute` examples, plus a wrong "call-site headers override all middleware headers" claim in `start-core/middleware` — prefer this skill's shapes where they disagree.

<details>
<summary>Older patterns you may find in existing code</summary>

- Vinxi + `app.config.ts` + `defineConfig` from `@tanstack/react-start/config` → `vite.config.ts` + `tanstackStart()` from `@tanstack/react-start/plugin/vite`. The `/config` subpath no longer exists.
- `server: { preset: 'node-server' | 'vercel' | 'cloudflare-pages' }` or `tanstackStart({ target })` → the host's own Vite plugin. Neither key exists in the schema.
- `tsr: { appDirectory: './app', routesDirectory, generatedRouteTree }` → `tanstackStart({ srcDirectory: 'src', router: { routesDirectory, generatedRouteTree } })`; both router paths resolve relative to `srcDirectory`, and `app/` became `src/`.
- `registerGlobalMiddleware({ middleware: [...] })` → `createStart(() => ({ requestMiddleware, functionMiddleware }))` in `src/start.ts`.
- `createMiddleware().handler(fn)` → `createMiddleware().server(fn)` for request middleware, or `createMiddleware({ type: 'function' }).client(fn).server(fn)`.
- `createAPIFileRoute('/api/x')({ GET })` from `@tanstack/react-start/api`, and `createServerFileRoute` → `createFileRoute('/api/x')({ server: { handlers: { GET } } })`. The `/api` subpath is gone.
- `getWebRequest()` → `getRequest()` from `@tanstack/react-start/server`.
- `createServerFn({ response: 'raw' | 'full' | 'data' })` → return a `Response` from `.handler()`.
- `.inputValidator(...)` → `.validator(...)` (deprecated, warns).
- `<StartClient router={router} />` → `<StartClient />`; the router comes from a virtual module.
- `createStartHandler({ createRouter, getRouterManifest })` → `createStartHandler(defaultStreamHandler)`.
- `defer(promise)` in a loader → return the unawaited promise directly. `defer` is still exported and not deprecated, just unnecessary; `<Await>` / `useAwaited` are unchanged.
- `staticFunctionMiddleware` from `@tanstack/react-start` → the separate `@tanstack/start-static-server-functions` package.
- `pnpm create @tanstack/start` / `@tanstack/create-start` → `npx @tanstack/cli@latest create`.

</details>

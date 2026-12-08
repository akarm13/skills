# Rendering, SSR modes, hydration, and RSC

## Contents

- Selective SSR: the three values
- The functional `ssr` form
- Inheritance rules
- `shellComponent` and why the root is special
- Streaming deferred data
- SPA mode
- Static prerendering and sitemaps
- ISR via route `headers()`
- Deferred hydration: `<Hydrate>`
- Hydration strategies
- `split` and `prefetch` interaction
- Hydration mismatch playbook
- React Server Components (experimental)

## Selective SSR: the three values

```ts
type SSROption = boolean | 'data-only'
```

| Value | Server `beforeLoad`/`loader` | Server render |
| --- | --- | --- |
| `true` (default) | yes | yes |
| `'data-only'` | yes | no — component renders on the client only |
| `false` | no | no |

```tsx
import { createFileRoute } from '@tanstack/react-router'

// Browser-only APIs in the loader: skip the server entirely.
export const Route = createFileRoute('/canvas')({
  ssr: false,
  loader: () => ({ saved: localStorage.getItem('canvas') }),
  component: Canvas,
})
```

```tsx
import { createFileRoute } from '@tanstack/react-router'

// Fetch on the server for a fast first byte, but the component needs the DOM.
export const Route = createFileRoute('/dashboard')({
  ssr: 'data-only',
  loader: () => getStats(),
  component: Dashboard,
})
```

`'data-only'` is the right choice far more often than `false` — you keep the server round-trip savings and lose only the server render.

## The functional `ssr` form

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/docs/$docType/$docId')({
  ssr: ({ params, search }) => {
    if (params.status === 'success' && params.value.docType === 'sheet') return false
    if (search.status === 'success' && search.value.details) return 'data-only'
    return true
  },
  component: Doc,
})
```

`params` and `search` arrive as discriminated unions — `{ status: 'success'; value } | { status: 'error'; error }` — because validation may have failed before this decision is made. Always narrow on `status`. Returning `undefined` falls back to the inherited value.

## Inheritance rules

Children may only become **more restrictive**: `true` → `'data-only'` → `false`. A child declaring `ssr: true` under a parent with `ssr: false` is silently ignored — no warning, and the symptom is a component that never server-renders no matter what you set.

Change the global default in `src/start.ts`:

```ts
import { createStart } from '@tanstack/react-start'

export const startInstance = createStart(() => ({ defaultSsr: false }))
```

## `shellComponent` and why the root is special

The `<html>` document is always server-rendered, even in SPA mode or with `ssr: false` on the root. That is what `shellComponent` is for — a root-route-only option that wraps the root `component`, `errorComponent`, and `notFoundComponent`.

```tsx
import type { ReactNode } from 'react'
import { HeadContent, Outlet, Scripts, createRootRoute } from '@tanstack/react-router'

export const Route = createRootRoute({
  head: () => ({ meta: [{ charSet: 'utf-8' }, { title: 'My App' }] }),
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

Putting `<html>` inside `component` instead makes `ssr: false` on the root illegal, because the shell would have to be client-rendered. `<HeadContent />` must be in `<head>` and `<Scripts />` in `<body>` — a missing `<Scripts />` produces a page that renders once and then never responds to anything.

## Streaming deferred data

Return the unawaited promise from the loader; do not wrap it in `defer()`.

```tsx
import { Await, createFileRoute } from '@tanstack/react-router'
import { Suspense } from 'react'

export const Route = createFileRoute('/dashboard')({
  loader: async () => ({
    critical: await getCritical(),
    slow: getSlow(), // no await — streams in
  }),
  component: Dashboard,
})

function Dashboard() {
  const { critical, slow } = Route.useLoaderData()
  return (
    <>
      <Critical data={critical} />
      <Suspense fallback={<p>Loading…</p>}>
        <Await promise={slow}>{(data) => <Slow data={data} />}</Await>
      </Suspense>
    </>
  )
}
```

`defer` is still exported from `@tanstack/react-router` and carries no `@deprecated` tag, but it is unnecessary — a bare promise in loader data is serialized and streamed. `<Await>` and `useAwaited` are unchanged.

## SPA mode

Prerenders a single shell document and serves it for every navigation; no per-request SSR.

```ts
import { tanstackStart } from '@tanstack/react-start/plugin/vite'

tanstackStart({
  spa: {
    enabled: true,
    maskPath: '/', // the route rendered into the shell; default '/'
    prerender: {
      outputPath: '/_shell', // default
      crawlLinks: false,
      retryCount: 0,
    },
  },
})
```

Emits `/_shell.html`. Deploy with a catch-all rewrite to the shell, and allowlist `/_serverFn/*` and any `/api/*` paths so they still reach the server. `useRouter().isShell()` tells a component it is rendering into the shell rather than a real request.

SPA mode and `defaultSsr: false` are different things: SPA mode changes the deployment shape (one static document); `defaultSsr: false` still runs a server per request.

## Static prerendering and sitemaps

```ts
import { tanstackStart } from '@tanstack/react-start/plugin/vite'

tanstackStart({
  prerender: {
    enabled: true,
    crawlLinks: true,
    concurrency: 14,
    failOnError: true,
    autoStaticPathsDiscovery: true,
  },
  pages: [{ path: '/pricing' }, { path: '/blog/hello', prerender: { enabled: true } }],
  sitemap: { enabled: true, host: 'https://example.com', outputPath: 'sitemap.xml' },
})
```

**`prerender: { routes: [...] }` does not exist.** The schema has no `routes` key and the Zod object is non-strict, so the key is silently dropped and nothing prerenders. Some published guides still show it. Use `pages`, `crawlLinks`, or `autoStaticPathsDiscovery`.

Static routes are discovered automatically; dynamic segments need `crawlLinks` (follow links from prerendered pages) or explicit `pages` entries. `prerender.filter` gets each candidate `Page` and can veto it.

A dynamic sitemap can also be a server route:

```ts
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/sitemap.xml')({
  server: {
    handlers: {
      GET: async () => {
        const posts = await db.posts.findMany()
        const body = `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${posts.map((p) => `  <url><loc>https://example.com/posts/${p.id}</loc></url>`).join('\n')}
</urlset>`
        return new Response(body, { headers: { 'Content-Type': 'application/xml' } })
      },
    },
  },
})
```

The file for that route is `src/routes/sitemap[.]xml.ts` — square brackets escape the dot.

## ISR via route `headers()`

Routes accept a `headers` option, `(ctx) => Awaitable<Record<string, string> | undefined>`, which is where CDN cache directives for a full page belong:

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/blog/$slug')({
  loader: ({ params }) => getPost({ data: { slug: params.slug } }),
  headers: () => ({ 'Cache-Control': 'public, max-age=0, s-maxage=3600, stale-while-revalidate=86400' }),
  head: ({ loaderData }) => ({
    meta: [{ title: loaderData.title }, { name: 'description', content: loaderData.excerpt }],
  }),
  component: Post,
})
```

`s-maxage` targets the shared CDN cache while `max-age=0` keeps browsers honest. Only do this for pages that do not vary by identity.

## Deferred hydration: `<Hydrate>`

Marks a server-rendered subtree as not-yet-interactive and, by default, moves its children into a separate JS chunk.

```tsx
import { Hydrate } from '@tanstack/react-start'
import { idle, interaction, visible } from '@tanstack/react-start/hydration'

export function ProductPage() {
  return (
    <>
      <BuyBox />

      {/* stays static HTML until near the viewport; children in their own chunk */}
      <Hydrate when={visible({ rootMargin: '400px' })} prefetch={idle()}>
        <Reviews />
      </Hydrate>

      {/* cold until the user shows intent; chunk preloaded when scrolled near */}
      <Hydrate
        when={interaction({ events: ['focusin', 'click'] })}
        prefetch={visible({ rootMargin: '1200px' })}
        fallback={null}
        onHydrated={() => {}}
      >
        <ReviewFilters />
      </Hydrate>
    </>
  )
}
```

Experimental. `<Hydrate>` only preserves HTML from the **initial document** — after a client-side navigation there is no server HTML for the boundary, so it renders normally. It is not a general lazy-mount primitive.

Markers emitted into the HTML: `data-ts-hydrate-id`, `data-ts-hydrate-when`, `data-ts-hydrate-interaction-events`.

## Hydration strategies

All from `@tanstack/react-start/hydration`:

| Factory | Signature |
| --- | --- |
| `load()` | `() => HydrationPrefetchStrategy<'load'>` |
| `idle(options?)` | `{ timeout?: number }` |
| `visible(options?)` | `{ rootMargin?: string; threshold?: number \| Array<number> }` |
| `media(query)` | `(query: string)` |
| `interaction(options?)` | `{ events?: HydrationInteractionEvents }` |
| `condition(condition)` | `boolean \| (() => boolean)` — cannot be prefetched |
| `never()` | `()` — cannot be prefetched |

Interaction events: `auxclick`, `click`, `contextmenu`, `dblclick`, `focusin`, `keydown`, `keyup`, `mousedown`, `mouseenter`, `mouseover`, `mouseup`, `pointerdown`, `pointerenter`, `pointerover`, `pointerup`.

## `split` and `prefetch` interaction

```ts
type HydrateCommonOptions = {
  when: ReactHydrationStrategy | (() => ReactHydrationStrategy) // required
  fallback?: React.ReactNode
  onHydrated?: () => void
}

type HydrateOptions =
  | (HydrateCommonOptions & { prefetch?: never; split?: boolean })
  | (HydrateCommonOptions & { prefetch: HydrationPrefetchStrategy; split?: true })
  | (HydrateCommonOptions & { prefetch: HydrationPrefetchFunction; split?: boolean })
```

Reading the union: passing a **declarative** prefetch strategy (`idle()`, `visible()`, …) forbids `split: false`, because a strategy can only prefetch a chunk that exists. `<Hydrate prefetch={idle()} split={false}>` is a type error. Only the prefetch *function* form is compatible with `split: false`.

`split` defaults to `true`, so the default behaviour already keeps the subtree out of the main bundle.

## Hydration mismatch playbook

| Symptom | Cause | Fix |
| --- | --- | --- |
| Text differs between server and client HTML | `new Date()`, `Math.random()`, locale/timezone formatting at render time | render a stable placeholder, fill in after mount, or gate with `useHydrated()` |
| `window`/`localStorage` is not defined during render | component or middleware `.client()` running on the server | `<ClientOnly fallback={...}>`, `useHydrated()`, or `createClientOnlyFn` |
| Whole page renders then goes dead | `<Scripts />` missing from `<body>` | add it to the shell |
| No title or meta tags | `<HeadContent />` missing from `<head>` | add it to the shell |
| A route never server-renders despite `ssr: true` | a parent route sets `ssr: false` | inheritance only tightens; change the parent |

`<ClientOnly>` and `useHydrated()` both come from `@tanstack/react-router`. `useHydrated()` is `false` during SSR and on the first client render, then `true` forever.

## React Server Components (experimental)

Shipped in `@tanstack/react-start-rsc`, surfaced at `@tanstack/react-start/rsc`. Requires **React 19+** and Vite 7+ or Rsbuild 2+. React 18 is still an allowed peer of the package, so the type system will not catch a React 18 project here.

Flipping `rsc: { enabled: true }` is not enough on Vite — `tanstackStart()` only registers TanStack's own RSC plugin, whose virtual modules re-export from `@vitejs/plugin-rsc/{rsc,browser,ssr}`. You must register `rsc()` yourself, **after `tanstackStart()` and before the React plugin**:

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import rsc from '@vitejs/plugin-rsc'
import viteReact from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [tanstackStart({ rsc: { enabled: true } }), rsc(), viteReact()],
})
```

`@vitejs/plugin-rsc` must be **`>= 0.5.30`** (the package's own peer range); `0.5.20`–`0.5.29` suppress client HMR for route components co-located with a `createServerFn`.

Rsbuild needs no extra RSC plugin — `tanstackStart()` wires it internally — but the React plugin comes **first** and needs `splitChunks: false`:

```ts
// rsbuild.config.ts
import { defineConfig } from '@rsbuild/core'
import { pluginReact } from '@rsbuild/plugin-react'
import { tanstackStart } from '@tanstack/react-start/plugin/rsbuild'

export default defineConfig({
  plugins: [pluginReact({ splitChunks: false }), tanstackStart({ rsc: { enabled: true } })],
})
```

A renderable server component, with no client slots:

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { createServerFn } from '@tanstack/react-start'
import { renderServerComponent } from '@tanstack/react-start/rsc'

function Greeting(props: { name: string }) {
  return <h1>Hello {props.name}</h1>
}

const getGreeting = createServerFn().handler(async () => {
  const Renderable = await renderServerComponent(<Greeting name="world" />)
  return { Renderable }
})

export const Route = createFileRoute('/')({
  loader: () => getGreeting(),
  component: () => <>{Route.useLoaderData().Renderable}</>,
})
```

A composite component, when the server tree needs client-owned slots — children, render props, or component props:

```tsx
import type { ComponentType, ReactNode } from 'react'
import { createServerFn } from '@tanstack/react-start'
import { CompositeComponent, createCompositeComponent } from '@tanstack/react-start/rsc'

export const getCard = createServerFn().handler(async () => {
  // Annotate props INLINE. The type parameter is the component function type,
  // not the props type — createCompositeComponent<{ ...props }>(...) does not compile.
  const src = await createCompositeComponent(
    (props: {
      children?: ReactNode
      renderActions?: (args: { id: string }) => ReactNode
      AddToCart?: ComponentType<{ productId: string }>
    }) => (
      <article>
        <footer>{props.renderActions?.({ id: '1' })}</footer>
        {props.AddToCart ? <props.AddToCart productId="p1" /> : null}
        <section>{props.children}</section>
      </article>
    ),
  )
  return { src }
})

export function Card({ src }: { src: Awaited<ReturnType<typeof getCard>>['src'] }) {
  return (
    <CompositeComponent
      src={src}
      renderActions={({ id }) => <button>{id}</button>}
      AddToCart={({ productId }) => <button>{productId}</button>}
    >
      <p>comments</p>
    </CompositeComponent>
  )
}
```

The examples shipped inside the package use `createCompositeComponent<{ ...props }>(...)`, which fails to compile (`Type 'Element' is not assignable to type 'never'` plus `'props' is of type 'unknown'`). Let the component type infer from an inline-annotated function, as above.

Lower-level Flight APIs are also exported: `renderToReadableStream`, `createFromReadableStream` (SSR and browser), `createFromFetch` (browser only).

If you cache an RSC value in TanStack Query, set `structuralSharing: false` — structural sharing walks the RSC proxy and breaks it.

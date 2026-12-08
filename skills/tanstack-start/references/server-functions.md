# createServerFn reference

## Contents

- Signature and options
- `strict` semantics
- Builder methods and enforced order
- Handler context (`ServerFnCtx`)
- The returned fetcher and its call options
- Return shapes: data, raw `Response`, async generator, `ReadableStream`, `RawStream`
- `FormData` input
- Errors, `redirect`, `notFound`, and `useServerFn`
- The serializable type set and custom adapters
- Calling patterns: loaders, components, TanStack Query
- File organization and bundling rules

## Signature and options

```ts
import { createServerFn } from '@tanstack/react-start'
import type { Method, ServerFnOptions, ServerFnStrict } from '@tanstack/react-start'

// type Method = 'GET' | 'POST'
// type ServerFnStrict = boolean | { input?: boolean; output?: boolean }
// interface ServerFnOptions<TMethod, TStrict> { method?: TMethod; strict?: TStrict }
```

| Option | Type | Default |
| --- | --- | --- |
| `method` | `'GET' \| 'POST'` | `'GET'` (set at runtime when omitted) |
| `strict` | `boolean \| { input?: boolean; output?: boolean }` | `true` |

There is no `response` option. There is no `PUT`/`PATCH`/`DELETE` — those need a server route. The builder is itself callable, so re-invoking it narrows `method`/`strict`: `createServerFn()({ method: 'POST' })` is legal but pointless; pass the options once.

## `strict` semantics

`strict` is purely type-level. It controls whether TypeScript checks that validator *input* and handler *output* are serializable across the RPC boundary.

| Value | Effect |
| --- | --- |
| `true` (default) | input and output both checked |
| `false` | both checks off |
| `{ output: false }` | output unchecked, input still checked |
| `{ input: false }` | input unchecked, output still checked |

Turning it off does not change runtime serialization — a value that cannot be serialized still fails at runtime. Prefer registering a serialization adapter over `strict: false`.

## Builder methods and enforced order

`.middleware()` → `.validator()` → `.handler()`. After `.validator()` the builder no longer offers `validator`, so a second call is a type error. `.middleware()` remains available after `.validator()`.

| Method | Accepts |
| --- | --- |
| `.middleware(mws)` | `ReadonlyArray<AnyFunctionMiddleware \| AnyRequestMiddleware \| AnyServerFn>` |
| `.validator(v)` | a function `(input) => output`, a `Validator`, or any Standard Schema |
| `.inputValidator(v)` | same — **`@deprecated`, emits compiler warnings** |
| `.handler(fn?)` | `(ctx: ServerFnCtx) => ServerFnReturnType`; returns the callable fetcher |
| `.options` | the accumulated `ServerFnBaseOptions`, for introspection |

Passing another server function to `.middleware()` is type-legal (`AnyServerFn` is in the constraint) and copies that function's middleware array, but it is undocumented — do not rely on it.

## Handler context (`ServerFnCtx`)

```ts
interface ServerFnCtx<TRegister, TMethod, TMiddlewares, TInputValidator> {
  data: IntersectAllValidatorOutputs<TMiddlewares, TInputValidator>
  serverFnMeta: ServerFnMeta // { id, name, filename }
  context: AssignAllServerFnContext<TRegister, TMiddlewares, {}>
  method: TMethod
}
```

`data` is the intersection of every validator output in the chain (middleware validators included), not just this function's. `context` is the accumulation of every `next({ context })` call from attached middleware plus the global `functionMiddleware`/`requestMiddleware` registered through `createStart` — the latter only flows into types once `Register['config']` is generated.

`ServerFnMeta` is `{ id, name, filename }` on the server. Client-side middleware sees `ClientFnMeta`, which is `{ id }` only — `name` and `filename` are deliberately withheld from the client.

## The returned fetcher and its call options

```ts
interface FetcherBase {
  url: string // e.g. '/_serverFn/<id>' — usable as a <form action> for progressive enhancement
  method: Method
}
interface FetcherBaseOptions {
  headers?: HeadersInit
  signal?: AbortSignal
  fetch?: CustomFetch
}
```

Plus `data`, which is **required** when any validator or middleware in the chain demands input and optional otherwise. `CustomFetch` is exported from `@tanstack/react-start`:

```ts
import type { CustomFetch } from '@tanstack/react-start'
```

Fetch resolution order, highest first: call site → later middleware → earlier middleware → `createStart({ serverFns: { fetch } })` → global `fetch`. Only applies on the client; during SSR the function is invoked directly with no HTTP hop.

## Return shapes

Plain serializable data is the normal case. Four other shapes are supported.

Raw `Response` — replaces the removed `response: 'raw'` option:

```ts
import { createServerFn } from '@tanstack/react-start'

export const getCsv = createServerFn({ method: 'GET' }).handler(async () => {
  return new Response('a,b\n1,2\n', { headers: { 'Content-Type': 'text/csv' } })
})
// caller receives a Response: const res = await getCsv()
```

Async generator — the recommended streaming form; the client iterates with typed chunks:

```ts
import { createServerFn } from '@tanstack/react-start'

type Chunk = { content: string }

export const streamTokens = createServerFn().handler(async function* () {
  for (const content of ['a', 'b', 'c']) {
    yield { content } satisfies Chunk
  }
})

// client
for await (const chunk of await streamTokens()) {
  console.log(chunk.content)
}
```

A typed `ReadableStream<Chunk>` return is also fully typed on the consumer side.

Binary payloads use `RawStream`, which travels over a framed protocol (`application/x-tss-framed; v=1`) rather than JSON:

```ts
import { RawStream, createServerFn } from '@tanstack/react-start'

export const download = createServerFn().handler(async () => {
  return { file: new RawStream(someBinaryStream, { hint: 'binary' }) }
})
```

## `FormData` input

`FormData` is only accepted as validator input when `method: 'POST'` — the type machinery special-cases that combination.

```ts
import { createServerFn } from '@tanstack/react-start'

export const submit = createServerFn({ method: 'POST' })
  .validator((data) => {
    if (!(data instanceof FormData)) throw new Error('Expected FormData')
    return { name: String(data.get('name') ?? '') }
  })
  .handler(async ({ data }) => ({ ok: true, name: data.name }))
```

Because the fetcher exposes `.url` and `.method`, a `POST` function can back a plain HTML form for progressive enhancement: `<form method="post" action={submit.url}>`.

## Errors, `redirect`, `notFound`, and `useServerFn`

Thrown `Error`s propagate to the caller with their message. `redirect()` and `notFound()` from `@tanstack/react-router` are thrown, not returned:

```ts
import { notFound, redirect } from '@tanstack/react-router'
import { createServerFn } from '@tanstack/react-start'

export const getPost = createServerFn({ method: 'GET' })
  .validator((data: { id: string }) => data)
  .handler(async ({ data }) => {
    const session = await currentSession()
    if (!session) throw redirect({ to: '/login' })
    const post = await db.findPost(data.id)
    if (!post) throw notFound() // only handled when called from a loader — see below
    return post
  })
```

From a **loader** or `beforeLoad`, the router handles both throws automatically. From a **component**, wrap the function in `useServerFn`:

```ts
import { useServerFn } from '@tanstack/react-start'
// (serverFn: T) => (...args: Parameters<T>) => ReturnType<T>
```

**`useServerFn` intercepts redirects only.** The shipped implementation branches on `isRedirect` for both the resolved value and the caught error, then calls `router.navigate(router.resolveRedirect(err).options)`. There is no `isNotFound` branch anywhere in the client server-fn path, so a `notFound()` thrown by a component-invoked function is re-thrown to your caller unchanged — it will surface as an unhandled rejection rather than rendering `notFoundComponent`.

Practical rule: throw `notFound()` only from loaders and `beforeLoad`. For a component-invoked mutation, either return a sentinel value the component can branch on, or catch the error yourself:

```tsx
import { isNotFound } from '@tanstack/react-router'

const submit = useServerFn(getPost)
try {
  await submit({ data: { id } })
} catch (err) {
  if (isNotFound(err)) setMissing(true)
  else throw err
}
```

Wrapping is a no-op for plain-data functions, so it is still the correct default — a function that gains a redirect later will keep working.

## The serializable type set and custom adapters

Serializable out of the box: `number`, `string`, `boolean`, `null`, `undefined`, `bigint`, `Date`, `Uint8Array`, `void`, `Map`, `Set`, `Array`, `Promise`, `ReadableStream`, `AsyncGenerator`, `RawStream`, plain objects of those, and server-function references themselves. With RSC enabled, `CompositeComponent` and `RenderableServerComponent` join the set.

Anything else — a `Decimal`, a class instance, a `URL` — needs an adapter registered globally:

```ts
import { createSerializationAdapter } from '@tanstack/react-router'
import { createStart } from '@tanstack/react-start'

class Decimal {
  constructor(readonly value: string) {}
}

const decimalAdapter = createSerializationAdapter({
  key: 'decimal',
  test: (v): v is Decimal => v instanceof Decimal,
  toSerializable: (d) => d.value,
  fromSerializable: (v) => new Decimal(v),
})

export const startInstance = createStart(() => ({
  serializationAdapters: [decimalAdapter],
}))
```

Once `Register['config']` is generated into `routeTree.gen.ts`, `Decimal` becomes a legal server-function return type everywhere.

## Calling patterns

From a loader — this is the SSR-friendly path, and the result lands in the router's loader cache keyed by path, params, and `loaderDeps`:

```ts
loader: ({ params }) => getPosts({ data: { authorId: params.authorId } })
```

With TanStack Query — server functions are ordinary async functions:

```ts
queryOptions({ queryKey: ['posts', authorId], queryFn: () => getPosts({ data: { authorId } }) })
useMutation({ mutationFn: updateTitle })
```

Prefetch from a loader with `context.queryClient.ensureQueryData(...)`. Pick one cache owner per piece of data: the router loader cache or Query. They do not cascade — `router.invalidate()` and `queryClient.invalidateQueries()` are separate. If the mutation can throw `redirect()`, wrap it in `useServerFn` before handing it to `useMutation`.

## File organization and bundling rules

```text
src/utils/
├── users.functions.ts   # createServerFn wrappers — safe to import anywhere
├── users.server.ts      # server-only helpers (DB, secrets)
└── schemas.ts           # shared Standard Schemas — client-safe
```

Static imports of server functions are always safe: the compiler replaces the handler body with an RPC stub in the client bundle. Dynamic `import()` of a module containing server functions can defeat that environment-shaking — use static imports.

A server function cannot close over client-side variables; the handler body is extracted into the server bundle. Pass values through `data` (validated) or `sendContext` (middleware, and always re-validate on the server).

`generateFunctionId` on the plugin lets you control the ids that appear in `.url` (default is a SHA256 derivation from filename plus function name); it is experimental.

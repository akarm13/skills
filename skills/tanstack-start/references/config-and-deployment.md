# `tanstackStart()` options and deployment

## Contents

- Project layout and entry resolution
- Plugin ordering
- Full option table with defaults
- Options that do not exist
- Import protection
- Rsbuild
- Environment variables
- Cloudflare Workers
- Netlify
- Nitro: Vercel, Railway, Node, Docker, Bun
- Devtools and lint tooling

## Project layout and entry resolution

```text
my-app/
├── src/
│   ├── routes/
│   │   ├── __root.tsx        # document shell
│   │   └── index.tsx
│   ├── router.tsx            # REQUIRED — must export `getRouter`
│   ├── start.ts              # optional — must export `startInstance`
│   ├── client.tsx            # optional custom client entry
│   ├── server.ts             # optional custom server entry
│   └── routeTree.gen.ts      # generated; carries the Register augmentation
├── vite.config.ts
├── tsconfig.json
└── package.json
```

| Entry | Required | Override |
| --- | --- | --- |
| `router` | **yes** | `tanstackStart({ router: { entry } })` |
| `start` | no | `tanstackStart({ start: { entry } })` |
| `client` | no | `tanstackStart({ client: { entry } })` |
| `server` | no | `tanstackStart({ server: { entry } })` |

All are resolved relative to `srcDirectory` (default `'src'`) with any of the `.ts`/`.tsx`/`.js`/`.jsx` extensions. There is no `ssr.tsx` and no `app/` directory.

```json
{
  "type": "module",
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "start": "node .output/server/index.mjs"
  }
}
```

The `start` script assumes the `nitro/vite` plugin. Cloudflare has no such artifact — remove the script and use `wrangler deploy`. Rsbuild emits `dist/client` plus `dist/server/index.js`.

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "moduleResolution": "Bundler",
    "module": "ESNext",
    "target": "ES2022",
    "skipLibCheck": true,
    "strictNullChecks": true
  }
}
```

Do not enable `verbatimModuleSyntax` — it causes server bundles to leak into the client bundle. For path aliases add `baseUrl` plus `paths`, then `vite-tsconfig-paths` (the Vite peer floor is `>= 7`, so the plugin is still the safe default). `engines.node` is `>= 22.12.0` across the Start packages.

## Plugin ordering

```ts
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import viteReact from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [tanstackStart(), viteReact()],
})
```

`tanstackStart()` must come before the framework plugin, or route generation and server-function extraction misbehave. The one plugin that goes *before* `tanstackStart()` is Cloudflare's. Do not add `@tanstack/router-plugin` separately — route generation is bundled, configured under `tanstackStart({ router: { ... } })`, and `autoCodeSplitting` and `target` are deliberately not exposed there.

## Full option table

Verified against the plugin's Zod schema.

| Option | Type | Default |
| --- | --- | --- |
| `srcDirectory` | `string` | `'src'` |
| `start.entry` | `string` | resolves `src/start.*` |
| `router.entry` | `string` | resolves `src/router.*` |
| `router.basepath` | `string` | — |
| `router.routesDirectory` | `string` | `'routes'`, relative to `srcDirectory` |
| `router.generatedRouteTree` | `string` | `'routeTree.gen.ts'`, relative to `srcDirectory` |
| `router.*` | the rest of `@tanstack/router-plugin`'s config, **minus** `autoCodeSplitting` and `target` | — |
| `client.entry` | `string` | resolves `src/client.*` |
| `client.base` | `string` | `'/_build'` |
| `server.entry` | `string` | resolves `src/server.*` |
| `server.build.staticNodeEnv` | `boolean` | `true` |
| `server.build.inlineCss` | `boolean \| { enabled?: boolean; transformAssets?: boolean }` | `false` (experimental) |
| `serverFns.base` | `string` | `'/_serverFn'` |
| `serverFns.disableCsrfMiddlewareWarning` | `boolean` | `false` |
| `serverFns.generateFunctionId` | `({ filename, functionName }) => string \| undefined` | SHA256 derivation (experimental) |
| `pages` | `Array<{ path; sitemap?; fromCrawl?; prerender? }>` | `[]` |
| `sitemap.enabled` | `boolean` | `true` |
| `sitemap.host` | `string` | — |
| `sitemap.outputPath` | `string` | `'sitemap.xml'` |
| `prerender.enabled` | `boolean` | — |
| `prerender.concurrency` | `number` | — |
| `prerender.filter` | `(page: Page) => unknown` | — |
| `prerender.failOnError` | `boolean` | — |
| `prerender.autoStaticPathsDiscovery` | `boolean` | — |
| `prerender.maxRedirects` | `number` (>= 0) | — |
| `prerender.outputPath` / `autoSubfolderIndex` / `crawlLinks` / `retryCount` / `retryDelay` / `onSuccess` / `headers` | shared page-prerender options | — |
| `dev.ssrStyles.enabled` | `boolean` | `true` |
| `dev.ssrStyles.basepath` | `string` | — |
| `spa.enabled` | `boolean` | `true` when `spa` is present |
| `spa.maskPath` | `string` | `'/'` |
| `spa.prerender` | page-prerender options | `{ outputPath: '/_shell', crawlLinks: false, retryCount: 0, enabled: true }` |
| `importProtection` | see below | enabled |
| `vite.installDevServerMiddleware` | `boolean` | — (dev only; preview always installs) |
| `rsc.enabled` | `boolean` | `false` |

`rsc.enabled` alone does not finish RSC setup — on Vite you must also register `@vitejs/plugin-rsc`'s `rsc()` in the plugins array. See the RSC section of `rendering-and-hydration.md` for the exact plugin order and version floors.

## Options that do not exist

Two layers behave differently, and conflating them sends you debugging in the wrong direction:

- **In a typed `vite.config.ts`**, every key below is a `TS2353` excess-property error, because the plugin's input type is derived from the Zod schema. This is the case you will normally hit.
- **In a `.js` config, or behind an `as any` / `satisfies` cast**, the Zod object is non-strict, so the same key is silently stripped instead — no error, the option just never takes effect.

| Key you may be tempted to write | Reality |
| --- | --- |
| `prerender.routes` | never existed in this schema; TS2353. Use `pages`, `crawlLinks`, or `autoStaticPathsDiscovery` |
| `target: 'netlify'` | omitted from the borrowed router config on purpose; TS2353 |
| `server.preset: 'node-server'` | no preset concept; TS2353. Presets belong to `nitro({ preset })` |
| `tsr: { appDirectory }` | `srcDirectory` plus `router.*` replaced it |
| `autoCodeSplitting` | omitted; Start manages splitting |

## Import protection

Experimental, and **on by default**. It fails builds when a `*.server.*` file (or a file marked with `import '@tanstack/react-start/server-only'`) is reachable from the client graph, or vice versa.

| Option | Type | Default |
| --- | --- | --- |
| `enabled` | `boolean` | `true` |
| `behavior` | `'error' \| 'mock' \| { dev?; build? }` | `{ dev: 'mock', build: 'error' }` |
| `mockAccess` | `'error' \| 'warn' \| 'off'` | `'error'` |
| `log` | `'once' \| 'always'` | `'once'` |
| `include` | `Array<string \| RegExp>` | Start's `srcDirectory` |
| `exclude` | `Array<string \| RegExp>` | `[]` |
| `ignoreImporters` | `Array<string \| RegExp>` | `[]` |
| `maxTraceDepth` | `number` | `20` |
| `client.files` | `Array<string \| RegExp>` | `['**/*.server.*']` |
| `client.specifiers` | `Array<string \| RegExp>` | additive to Start's built-in denylist |
| `client.excludeFiles` | `Array<string \| RegExp>` | `['**/node_modules/**']` |
| `server.files` | `Array<string \| RegExp>` | `['**/*.client.*']` |
| `server.specifiers` | `Array<string \| RegExp>` | `[]` (**not** additive) |
| `onViolation` | `(violation: unknown) => boolean \| void \| Promise<boolean \| void>` | — |

The dev/build asymmetry is the trap: in dev a violation is replaced with a recursive Proxy mock and the app keeps running, then the production build fails. Reproduce locally with `importProtection: { behavior: 'error' }`.

Both markers in one file is an error. Type-only imports are ignored because they erase at runtime.

```ts
// src/lib/secrets.ts — filename cannot be *.server.ts, so mark it instead
import '@tanstack/react-start/server-only'

export const apiKey = () => process.env.API_KEY
```

## Rsbuild

Rsbuild 2 is a first-class alternative bundler with its own plugin entry:

```ts
import { tanstackStart } from '@tanstack/react-start/plugin/rsbuild'
```

Same core schema minus the `vite.*` sub-object. Output is `dist/client` plus `dist/server/index.js`, which exports a `{ fetch }` server entry. Peer is `@rsbuild/core ^2.0.0`; the Vite peer is `>= 7.0.0`. RSC works on both.

## Environment variables

| Where | How |
| --- | --- |
| Server, per request | `process.env.X` inside `.handler()`, middleware `.server()`, or a route handler |
| Client | `import.meta.env.VITE_X` — only `VITE_`-prefixed vars are exposed |
| Cloudflare Workers, any scope | `import { env } from 'cloudflare:workers'` |
| Server value needed on the client | return it from a `GET` server function and read it from loader data |

Never read `process.env` at module scope. Two independent failures: the value can be inlined into the client bundle (secret leak), and on Workers env is injected per request so the module-load read is `undefined` even server-side — a bug that only appears after deploy. Never prefix a secret with `VITE_`.

## Cloudflare Workers

```bash
npm i -D @cloudflare/vite-plugin wrangler
```

```ts
import { cloudflare } from '@cloudflare/vite-plugin'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import viteReact from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    cloudflare({ viteEnvironment: { name: 'ssr' } }), // before tanstackStart()
    tanstackStart(),
    viteReact(),
  ],
})
```

```json
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "tanstack-start-app",
  "compatibility_date": "2025-09-02",
  "compatibility_flags": ["nodejs_compat"],
  "main": "@tanstack/react-start/server-entry"
}
```

Written to `wrangler.jsonc`. `nodejs_compat` is mandatory or Node APIs fail at runtime. Scripts become `"deploy": "npm run build && wrangler deploy"`; there is no `.output/server/index.mjs`, so delete the `start` script. Workers is the documented Cloudflare target — not Pages.

## Netlify

```bash
npm i -D @netlify/vite-plugin-tanstack-start
```

```ts
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import netlify from '@netlify/vite-plugin-tanstack-start'
import viteReact from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [tanstackStart(), netlify(), viteReact()],
})
```

Deploy with `npx netlify deploy`.

## Nitro: Vercel, Railway, Node, Docker, Bun

```bash
npm install nitro
```

Plain `nitro` — not `nitro@npm:nitro-nightly@latest`, which older guides still show.

```ts
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import { nitro } from 'nitro/vite'
import viteReact from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [tanstackStart(), nitro(), viteReact()],
})
```

`npm run build && node .output/server/index.mjs`. This is the only place a preset appears: `nitro({ preset: 'bun' })` for Bun-native output, which requires React 19 — on React 18 use the plain Node path.

Cloudflare, Netlify, and Railway are the official hosting partners.

## Devtools and lint tooling

`@tanstack/react-devtools` plus `@tanstack/react-router-devtools` cover the router and Start panels. `@tanstack/eslint-plugin-start` exists at an early `0.x`; its rule list is not documented, so check the package before wiring it into a shared config.

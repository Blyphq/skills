# Migrating from Consola to Blyp (Nuxt / Nitro)

Consola is the default logger in Nuxt 3 and Nitro. This guide covers replacing it with Blyp
while keeping Nuxt-compatible patterns.

## Mapping Consola APIs to Blyp

| Consola                       | Blyp                                           |
|-------------------------------|------------------------------------------------|
| `consola.info('msg')`         | `blyp.info('msg')`                            |
| `consola.error(err)`          | `blyp.error(err)`                             |
| `consola.withTag('tag')`      | `createStructuredLog({ tag: 'tag' })`         |
| `useLogger()` (H3/Nitro)      | `blyp.http()` middleware + `createStructuredLog()` |
| `consola.wrapAll()`           | Not needed — Blyp replaces console             |
| `defineNitroPlugin` reporter  | `@blyp/nitro` integration                     |

## Nuxt 3 Setup

```ts
// plugins/blyp.server.ts
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'

export default defineNitroPlugin(() => {
  blyp.use(createConnector())
})
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    plugins: ['~/plugins/blyp.server.ts'],
  },
})
```

## Replacing useLogger() in API Routes

```ts
// Before (Nuxt/H3 with consola)
export default defineEventHandler(async (event) => {
  const logger = useLogger(event)
  logger.info('handler called')
  // ...
})

// After (Blyp)
import { createStructuredLog } from '@blyp/core'

export default defineEventHandler(async (event) => {
  const log = createStructuredLog()
  log.set({ path: getRequestURL(event).pathname })
  // ... handler logic
  log.emit('api.handler')
})
```

## Removing Consola

Since consola is a Nuxt/Nitro peer dependency, you can't uninstall it fully. Instead,
silence it and let Blyp handle all logging:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    logLevel: 0, // silence Nitro's consola output
  },
})
```

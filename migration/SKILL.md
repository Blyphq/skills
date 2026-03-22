---
name: blyp-migration
description: >
  Use this skill when the user wants to migrate from an existing logger to Blyp. Trigger
  whenever the user mentions pino, winston, consola, bunyan, morgan, or console.log in a
  context where they're switching to or evaluating Blyp. Also trigger when the user asks
  "how do I replace X with Blyp", "how do I migrate my logging", or pastes existing logger
  code and asks how to convert it. This includes migrating transports (to connectors),
  log levels, child loggers, and existing log queries. Use this skill for any migration,
  replacement, or upgrade scenario involving Blyp.
---

# Blyp Migration

This skill covers migrating to Blyp from existing loggers: pino, winston, consola, morgan,
bunyan, and plain `console.log`. Each migration follows the same pattern: replace the logger
initialization, convert transport config to connectors, and upgrade log calls to structured
logs where appropriate.

## Migration Philosophy

Don't try to replicate your old logger with Blyp — take the migration as an opportunity to
adopt the structured log pattern. The goal is:

1. **Drop-in safety** — the app keeps working immediately after migration
2. **Incremental enrichment** — convert `logger.info('message')` calls to `.set()` + `.emit()`
   over time, not all at once
3. **Transport → Connector** — replace transport config with Blyp connectors

## Which Logger Are You Migrating From?

Read the relevant reference file for a complete migration guide:

- `references/migrate-pino.md` — pino, pino-http, pino-pretty
- `references/migrate-winston.md` — winston, winston-transport
- `references/migrate-consola.md` — consola (Nuxt default), H3, Nitro
- `references/migrate-morgan.md` — morgan HTTP middleware (Express)
- `references/migrate-console.md` — console.log / console.error throughout the codebase

## Universal Migration Steps

Regardless of source logger, follow these steps:

### Step 1: Install Blyp

```bash
bun add @blyp/core
# Plus connectors for your destinations
bun add @blyp/betterstack  # if you used Logtail/Better Stack
bun add @blyp/sentry       # if you used Sentry
```

### Step 2: Create a Blyp init file

```ts
// lib/logger.ts (replaces your existing logger init)
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'

blyp.use(createConnector())

// Export for backwards compatibility during migration
export const logger = {
  info: (msg: string, ctx?: object) => blyp.info(msg, ctx),
  warn: (msg: string, ctx?: object) => blyp.warn(msg, ctx),
  error: (msg: string | Error, ctx?: object) => blyp.error(msg, ctx),
  debug: (msg: string, ctx?: object) => blyp.debug(msg, ctx),
}

export { blyp }
```

The compatibility shim means you can replace the logger import and have everything work
immediately, then migrate individual call sites to structured logs over time.

### Step 3: Replace logger import

```ts
// Before
import logger from 'pino'()
import { createLogger } from 'winston'
import consola from 'consola'

// After (same variable name, swap the import)
import { logger } from './lib/logger'
```

### Step 4: Replace HTTP middleware

| Old middleware        | Blyp replacement          |
|-----------------------|---------------------------|
| `morgan('combined')`  | `blyp.http()`             |
| `pino-http`           | `blyp.http()`             |
| `express-winston`     | `blyp.http()`             |
| Manual request logs   | `blyp.http()` middleware  |

```ts
// Express
app.use(blyp.http())

// Hono
app.use(blyp.http())

// Fastify
await app.register(blyp.fastify())
```

### Step 5: Migrate transport config to connectors

Transport configs map directly to connectors. See `references/transport-mapping.md` for
a complete mapping table.

### Step 6: Incrementally upgrade to structured logs

Now that Blyp is installed and logs are flowing, convert high-value handlers to structured logs:

```ts
// Phase 1 (works immediately after install)
logger.info('checkout completed', { userId, orderId })

// Phase 2 (migrate when ready — much richer)
const log = createStructuredLog()
log.set({ user: { id: userId, plan: user.plan } })
log.set({ order: { id: orderId, total: order.total, items: order.items.length } })
log.emit('checkout.complete')
```

The Phase 1 form still works and flows to your connectors — you don't have to migrate
everything at once.

## Preserving Existing Log Queries

If your team has existing queries in Better Stack, Datadog, or similar tools, make sure
the field names in Blyp emit blocks match what your queries expect.

```ts
// Old pino log
logger.info({ userId, orderId, status: 'complete' }, 'checkout')
// → Produces: { userId: '1842', orderId: 'ord_x', status: 'complete' }

// Blyp equivalent that preserves field names for existing queries
log.set({ userId, orderId, status: 'complete' })
log.emit('checkout')
// → Emit block includes: { userId: '1842', orderId: 'ord_x', status: 'complete' }
```

Don't rename fields until you've updated your queries and alerts.

## Transport → Connector Mapping

| Old Transport                      | Blyp Connector                 |
|------------------------------------|--------------------------------|
| `pino-logtail` / `pino-betterstack`| `@blyp/betterstack`           |
| `winston-logtail`                  | `@blyp/betterstack`           |
| `@sentry/node` transport           | `@blyp/sentry`                |
| PostHog Node.js                    | `@blyp/posthog`               |
| `pino-datadog-transport`           | `@blyp/otlp` (Datadog OTLP)  |
| Any OTLP target                    | `@blyp/otlp`                  |
| Custom HTTP transport              | Custom connector               |

## Handling Child Loggers

Pino and winston use child loggers to add persistent context. Blyp's equivalent is
`createStructuredLog()` with initial context:

```ts
// Pino
const childLogger = logger.child({ requestId, userId })
childLogger.info('doing work')

// Blyp equivalent
const log = createStructuredLog()
log.set({ requestId, user: { id: userId } })
// Now all .set() calls accumulate on top of this base context
```

For module-level child loggers (static context, not per-request):

```ts
// Pino
const dbLogger = logger.child({ module: 'database' })

// Blyp equivalent
const dbMeta = { module: 'database', service: 'blyp-demo' }
// Pass to blyp.info() as context, or set on structured log at creation
const log = createStructuredLog(dbMeta)
```

## Removing the Old Logger

Once all call sites are migrated:

```bash
bun remove pino pino-http pino-pretty
bun remove winston winston-transport
bun remove consola
bun remove morgan
```

Remove any old logger config files (e.g., `logger.config.ts`, `pino.config.ts`).

## Reference Files

- `references/migrate-pino.md` — detailed pino migration with code examples
- `references/migrate-winston.md` — detailed winston migration
- `references/migrate-consola.md` — Nuxt/Nitro consola migration
- `references/migrate-morgan.md` — Express morgan HTTP middleware replacement
- `references/migrate-console.md` — bulk console.log → Blyp migration (codemod patterns)
- `references/transport-mapping.md` — complete transport-to-connector mapping table

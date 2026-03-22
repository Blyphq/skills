# Migrating from Pino to Blyp

## Mapping Pino APIs to Blyp

| Pino                              | Blyp                                           |
|-----------------------------------|------------------------------------------------|
| `pino()`                          | `import { blyp } from '@blyp/core'`           |
| `logger.info('msg')`              | `blyp.info('msg')`                            |
| `logger.error(err, 'msg')`        | `blyp.error(err, 'msg')`                      |
| `logger.child({ key: val })`      | `createStructuredLog({ key: val })`           |
| `pino-http` middleware            | `blyp.http()` middleware                      |
| `pino-pretty` (dev formatting)    | `bunx @blyp/cli studio` (Studio UI)           |
| `pino-logtail` transport          | `@blyp/betterstack` connector                 |
| `pino/file` transport             | Blyp file drain (if needed for agent access)  |

## Before and After

### Logger initialization

```ts
// Before (pino)
import pino from 'pino'
const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  transport: {
    target: 'pino-logtail',
    options: { sourceToken: process.env.BETTERSTACK_TOKEN },
  },
})

// After (Blyp)
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'
blyp.use(createConnector())
blyp.setLevel(process.env.LOG_LEVEL ?? 'info')
```

### HTTP middleware (pino-http)

```ts
// Before
import pinoHttp from 'pino-http'
app.use(pinoHttp({ logger }))

// After
app.use(blyp.http())
```

### Structured request logging

```ts
// Before (pino)
logger.info({ userId, cartId, status: 'checkout-started' }, 'checkout')
// Multiple logs per request, hard to correlate:
logger.info({ orderId, total }, 'order created')
logger.info({ chargeId }, 'payment processed')

// After (Blyp) — one emit with full context
const log = createStructuredLog()
log.set({ user: { id: userId }, cart: { id: cartId } })
// ... do work ...
log.set({ order: { id: orderId, total } })
// ... more work ...
log.set({ payment: { chargeId } })
log.emit('checkout')
```

### Child loggers

```ts
// Before (pino child logger)
const requestLogger = logger.child({
  requestId: req.id,
  userId: req.user?.id,
})
requestLogger.info('processing request')

// After (Blyp structured log)
const log = createStructuredLog()
log.set({ requestId: req.id, user: { id: req.user?.id } })
// log.set() accumulates — equivalent to child logger's bound fields
```

### Error logging

```ts
// Before (pino)
try {
  await doWork()
} catch (err) {
  logger.error(err, 'work failed')
}

// After (Blyp)
try {
  await doWork()
} catch (err) {
  blyp.error(err, 'work failed')
  // Or with structured context:
  log.set({ error: { message: err.message, code: err.code } })
  log.emit('work.failed', 'error')
}
```

## Removing Pino

```bash
bun remove pino pino-http pino-pretty pino-logtail pino-datadog-transport
```

Also remove:
- Any `pino.config.ts` or logger initialization files
- `pino-pretty` config in `package.json`

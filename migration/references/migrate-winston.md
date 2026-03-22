# Migrating from Winston to Blyp

## Mapping Winston APIs to Blyp

| Winston                              | Blyp                                          |
|--------------------------------------|-----------------------------------------------|
| `createLogger({ transports: [...] })` | `blyp.use(connector)`                        |
| `logger.info('msg', { key: val })`   | `blyp.info('msg', { key: val })`             |
| `logger.child({ key: val })`         | `createStructuredLog({ key: val })`          |
| `new winston.transports.Console()`   | Built-in (Blyp logs to stdout by default)    |
| `winston-logtail` / `winston-logtail`| `@blyp/betterstack` connector                |
| `winston.format.json()`              | Built-in (Blyp emits JSON by default)        |
| `winston.format.timestamp()`         | Built-in                                      |
| `winston.format.combine()`           | Not needed — Blyp handles formatting          |

## Before and After

### Logger initialization

```ts
// Before (winston) — a lot of boilerplate
import winston from 'winston'
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json(),
  ),
  transports: [
    new winston.transports.Console({
      format: winston.format.simple(),
    }),
    new (require('winston-logtail').Logtail)({
      sourceToken: process.env.BETTERSTACK_TOKEN,
    }),
  ],
})

// After (Blyp) — clean
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'
blyp.use(createConnector())
```

### Structured logging

```ts
// Before (winston)
logger.info('checkout completed', {
  userId,
  orderId,
  total: cart.total,
  timestamp: new Date().toISOString(), // manual
})

// After (Blyp) — timestamp automatic, one rich event
const log = createStructuredLog()
log.set({ user: { id: userId }, order: { id: orderId, total: cart.total } })
log.emit('checkout.complete')
```

### Transport → Connector

```ts
// Before (multiple winston transports)
const logger = winston.createLogger({
  transports: [
    new BetterStackTransport({ sourceToken: process.env.LOGTAIL_TOKEN }),
    new Sentry.Transports.Winston(),
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
  ],
})

// After (Blyp multi-connector)
blyp.use(createConnector({ /* betterstack */ }))
blyp.use(createSentryConnector(), { minLevel: 'error' })
// File drain available if needed for agent access
```

## Removing Winston

```bash
bun remove winston winston-transport winston-logtail @sentry/winston-transport
```

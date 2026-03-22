# Migrating from Morgan to Blyp (Express HTTP Logging)

Morgan is a simple HTTP request logger middleware for Express. Blyp replaces it with
`blyp.http()`, which captures the same HTTP metadata but integrates it into the structured
log pipeline.

## Mapping Morgan to Blyp

| Morgan                                  | Blyp                          |
|-----------------------------------------|-------------------------------|
| `morgan('combined')`                    | `blyp.http()`                 |
| `morgan('tiny')`                        | `blyp.http()`                 |
| `morgan('dev')`                         | `blyp.http()` + Studio        |
| `morgan(format, { stream: winstonStream })` | `blyp.http()` + connector |
| `morgan.token('custom', fn)`            | `blyp.http({ enrich: fn })`   |

## Before and After

### Basic HTTP logging

```ts
// Before (morgan)
import morgan from 'morgan'
app.use(morgan('combined'))

// After (Blyp)
import { blyp } from '@blyp/core'
app.use(blyp.http())
```

### Morgan piped to winston/logger

```ts
// Before — piping morgan into winston
import morgan from 'morgan'
import { stream } from './logger' // winston stream
app.use(morgan('combined', { stream }))

// After (Blyp) — no stream plumbing needed
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'
blyp.use(createConnector())
app.use(blyp.http()) // automatically flows to connector
```

### Custom token → enrich

```ts
// Before (morgan custom token)
morgan.token('user-id', (req) => req.user?.id)
app.use(morgan(':method :url :status :user-id'))

// After (Blyp http enricher)
app.use(blyp.http({
  enrich: (req) => ({
    user: { id: req.user?.id },
  }),
}))
```

### Skip certain routes

```ts
// Before (morgan skip)
app.use(morgan('combined', {
  skip: (req) => req.url === '/health',
}))

// After (Blyp)
app.use(blyp.http({
  skip: (req) => req.url === '/health',
}))
```

## What Blyp Captures vs Morgan

Morgan captures: method, url, status, content-length, response-time, referrer, user-agent.

Blyp captures all of the above, **plus**:
- Everything accumulated via `createStructuredLog().set()` in the handler
- Structured error context (why, fix, code)
- Any connector delivery metadata

The big win: with morgan, each request produces one log line. With Blyp, the emit block
contains the full context of the entire request lifecycle.

## Removing Morgan

```bash
bun remove morgan @types/morgan
```

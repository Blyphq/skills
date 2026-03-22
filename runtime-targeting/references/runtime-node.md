# Node.js / Bun Runtime

The default runtime — no special configuration required. This reference covers
Node-specific patterns: clustering, PM2, long-running processes, and file drains.

## Basic Setup

```ts
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'

blyp.use(createConnector())
// Done — blyp is ready for all server-side logging
```

## Graceful Shutdown (flush before exit)

In long-running servers, flush the log pipeline before shutting down to avoid losing
the last batch of events:

```ts
async function shutdown() {
  console.log('Shutting down...')
  await blyp.flush()        // wait for all pending events to deliver
  process.exit(0)
}

process.on('SIGTERM', shutdown)
process.on('SIGINT', shutdown)
```

## PM2 Cluster Mode

In PM2 cluster mode, each worker has its own Blyp instance. No special config needed —
each worker logs independently. Add a `worker` field to distinguish them:

```ts
// At process startup
blyp.meta({
  worker: {
    id: process.env.pm_id ?? 0,
    pid: process.pid,
  },
})
```

## File Drain (for AI agent access)

If you're using AI agents to read logs (Cursor, Claude Code, etc.), enable the file drain
to write NDJSON logs locally:

```ts
import { createFileDrain } from '@blyp/core/drains'

blyp.use(createFileDrain({
  path: '.blyp/logs',           // relative to project root
  filename: 'app.ndjson',
  maxSizeBytes: 10 * 1024 * 1024, // 10MB rolling
  keepFiles: 5,
}))
```

Agents can then read `.blyp/logs/app.ndjson` directly.

## Log Levels

```ts
blyp.setLevel('debug')   // show debug + all above
blyp.setLevel('info')    // show info + warn + error (default)
blyp.setLevel('warn')    // show warn + error only
blyp.setLevel('error')   // errors only
blyp.setLevel('silent')  // no output
```

Or via environment variable:
```env
BLYP_LOG_LEVEL=debug
```

## Multiple Services on Same Machine

When running multiple services locally, each should set a `service` field so Studio
can filter by service:

```ts
blyp.meta({ service: 'checkout-api', env: 'development' })
```

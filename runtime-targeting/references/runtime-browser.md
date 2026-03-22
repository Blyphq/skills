# Browser Runtime

## How Browser Logging Works

Browsers can't send directly to most log backends — they lack auth headers and hit CORS
restrictions. Blyp uses a **server-side ingestion proxy**: the browser sends events to your
own API route, which forwards them to the connector.

```
Browser → POST /api/_blyp/ingest → Your server → Better Stack / PostHog / etc.
```

## Setup

### 1. Client-side init

```ts
// lib/blyp-client.ts (browser only)
import { blyp } from '@blyp/core'
import { createBrowserDrain } from '@blyp/core/browser'

blyp.use(createBrowserDrain({
  endpoint: '/api/_blyp/ingest',
  batch: {
    size: 25,
    intervalMs: 2000,
  },
  retry: { maxAttempts: 2 },
  // Flush on page unload using sendBeacon
  flushOnHide: true,
}))
```

### 2. Ingestion proxy (server-side API route)

**Next.js App Router:**
```ts
// app/api/_blyp/ingest/route.ts
import { createIngestHandler } from '@blyp/core/ingest'
import { createConnector } from '@blyp/betterstack'

const handler = createIngestHandler({
  connector: createConnector(),
  // Validate events are from your origin
  allowedOrigins: [process.env.NEXT_PUBLIC_APP_URL!],
})

export const POST = handler
```

**Hono / Express:**
```ts
import { createIngestMiddleware } from '@blyp/core/ingest'

app.post('/api/_blyp/ingest', createIngestMiddleware({
  connector: createConnector(),
}))
```

## Tagging Browser vs Server Events

Add a `source` field so you can filter in your log tool:

```ts
// Browser init
blyp.meta({ source: 'browser', appVersion: APP_VERSION })

// Server init
blyp.meta({ source: 'server', region: process.env.VERCEL_REGION })
```

## Sensitive Data in Browser Logs

Never log raw user data from the browser — assume the payload is inspectable.
Log IDs, not PII:

```ts
// ❌ Bad
log.set({ user: { email: currentUser.email } })

// ✅ Good
log.set({ user: { id: currentUser.id } })
```

## Performance Budget

Browser logging should add <5ms to page interactions. If you see jank:
- Increase `batch.intervalMs` (default: 2000ms is usually fine)
- Reduce the number of `.set()` calls per interaction
- Check `flushOnHide` — `sendBeacon` is non-blocking, but the event queue shouldn't be large

## Runtime Capabilities

| Feature              | Browser       |
|----------------------|---------------|
| Direct connector     | ❌ (use proxy) |
| Structured logs      | ✅             |
| Plain logs           | ✅             |
| createStructuredLog  | ✅             |
| sendBeacon on unload | ✅             |
| File system drain    | ❌             |

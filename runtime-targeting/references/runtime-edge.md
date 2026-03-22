# Edge Runtime (Cloudflare Workers, Vercel Edge, Deno Deploy)

## The Core Problem

Edge/serverless runtimes kill the process as soon as the response is sent. Any async work
(like flushing a log batch) that starts *after* `return response` is silently dropped.

## The Solution: waitUntil

Every edge platform provides a `waitUntil()` method that extends the runtime's lifetime for
background work after the response ships.

### Cloudflare Workers

```ts
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext) {
    const log = createStructuredLog()

    try {
      log.set({ user: { id: env.userId } })
      const result = await handleRequest(request, env)
      log.set({ status: 'success' })
      return result
    } finally {
      log.emit('worker.request')
      ctx.waitUntil(blyp.flush()) // ← critical: extends lifetime for flush
    }
  }
}
```

### Vercel Edge Functions

```ts
import { waitUntil } from '@vercel/functions'

export default async function handler(req: Request) {
  const log = createStructuredLog()
  try {
    // ... handler logic
    return response
  } finally {
    log.emit('edge.request')
    waitUntil(blyp.flush())
  }
}

export const runtime = 'edge'
```

### Next.js Middleware (Edge)

```ts
// middleware.ts
import { NextResponse } from 'next/server'
import { blyp, createStructuredLog } from '@blyp/core'

export async function middleware(request: NextRequest) {
  const log = createStructuredLog()
  log.set({ path: request.nextUrl.pathname })

  const response = NextResponse.next()

  log.set({ status: response.status })
  log.emit('middleware.request')

  // next/server doesn't expose waitUntil — use a minimal sync connector
  // or accept that some edge events may be dropped in high-throughput scenarios
  await blyp.flush()

  return response
}
```

## Connector Recommendations for Edge

For edge runtimes, prefer connectors with:
- Small bundle size
- HTTP-based delivery (not TCP)
- Synchronous flush option

Recommended: **Better Stack** or **OTLP** (both are HTTP POST).

Avoid: connectors that use persistent TCP connections (some Datadog agents).

## Minimal Edge Config

```ts
// Optimized for edge: small, fast, synchronous-capable
blyp.use(createConnector({
  // Smaller batches — edge functions are short-lived
  batch: { size: 10, intervalMs: 500 },
  // Synchronous flush on demand
  syncFlush: true,
}))
```

## Environment Variables in Workers

CF Workers use `env` passed to the handler, not `process.env`:

```ts
export default {
  async fetch(request, env, ctx) {
    // ❌ Won't work in CF Workers
    const token = process.env.BETTERSTACK_TOKEN

    // ✅ Correct
    const token = env.BETTERSTACK_TOKEN
  }
}
```

Initialize Blyp connectors inside the handler or use `env` bindings:

```ts
export default {
  async fetch(request, env, ctx) {
    const blypInstance = createBlyp({
      connector: createConnector({ token: env.BETTERSTACK_TOKEN }),
    })
    // ...
  }
}
```

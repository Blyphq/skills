# Distributed Tracing with Blyp

How to correlate traces across multiple services so a single user request can be followed
end-to-end through your entire system.

## The Problem

Without trace propagation, a user's checkout flow looks like 3 separate disconnected events:
- `api-gateway`: `POST /checkout 402`
- `payment-service`: `charge declined`
- `inventory-service`: `stock rollback`

With trace propagation, all three are linked under `traceId: trace_84f2`.

## Trace Context Headers

Blyp uses a simple header convention (compatible with W3C Trace Context):

| Header            | Value                    | Purpose                              |
|-------------------|--------------------------|--------------------------------------|
| `traceparent`     | `00-{traceId}-{spanId}-01` | W3C standard trace context         |
| `X-Trace-Id`      | `trace_84f2`             | Blyp trace ID (simpler, searchable) |
| `X-Request-Id`    | `req_abc123`             | Original request ID                 |
| `X-Span-Id`       | `span_xyz789`            | Current span identifier             |

## Outgoing Requests

```ts
// shared/http-client.ts
import { blyp } from '@blyp/core'

export async function tracedFetch(url: string, options: RequestInit = {}) {
  return fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      // W3C traceparent (works with Datadog, Jaeger, etc.)
      'traceparent': blyp.getTraceparent(),
      // Blyp headers (searchable in Studio / log tools)
      'X-Trace-Id': blyp.currentTraceId() ?? '',
      'X-Request-Id': blyp.currentRequestId() ?? '',
    },
  })
}
```

## Receiving Trace Context

```ts
// In each downstream service — add to your request middleware
import { blyp, createStructuredLog } from '@blyp/core'

export function traceMiddleware(req: Request, log: ReturnType<typeof createStructuredLog>) {
  const parentTraceId = req.headers.get('X-Trace-Id')
  const parentRequestId = req.headers.get('X-Request-Id')
  const traceparent = req.headers.get('traceparent')

  if (parentTraceId) {
    log.set({
      trace: {
        parentId: parentTraceId,
        parentRequestId,
        service: process.env.SERVICE_NAME,
      },
    })

    // Continue the W3C trace context
    blyp.continueTrace(traceparent)
  }
}
```

## Service Map Example

For a checkout flow spanning 3 services:

```
api-gateway (trace_84f2, req_001)
    │ X-Trace-Id: trace_84f2
    ▼
payment-service (own req_002, parent: trace_84f2)
    │ X-Trace-Id: trace_84f2
    ▼
notification-service (own req_003, parent: trace_84f2)
```

Query in Better Stack / Datadog to get all three:
```
trace.parentId = "trace_84f2" OR requestId = "trace_84f2"
```

## Shared Trace Contract (multi-team setup)

If multiple teams/services need to share traces, define a contract in a shared package:

```ts
// @your-org/tracing (shared internal package)
export const TRACE_HEADERS = {
  TRACE_ID: 'X-Trace-Id',
  REQUEST_ID: 'X-Request-Id',
  SPAN_ID: 'X-Span-Id',
  SAMPLED: 'X-Trace-Sampled',
} as const

export function extractTrace(headers: Headers) {
  return {
    traceId: headers.get(TRACE_HEADERS.TRACE_ID),
    requestId: headers.get(TRACE_HEADERS.REQUEST_ID),
    spanId: headers.get(TRACE_HEADERS.SPAN_ID),
    sampled: headers.get(TRACE_HEADERS.SAMPLED) === '1',
  }
}

export function injectTrace(headers: Headers, ctx: Partial<ReturnType<typeof extractTrace>>) {
  if (ctx.traceId) headers.set(TRACE_HEADERS.TRACE_ID, ctx.traceId)
  if (ctx.requestId) headers.set(TRACE_HEADERS.REQUEST_ID, ctx.requestId)
  headers.set(TRACE_HEADERS.SPAN_ID, crypto.randomUUID())
}
```

## Queue / Job Trace Propagation

For async flows (queues, background jobs), include trace context in the job payload:

```ts
// Enqueueing a job
await queue.add('process-refund', {
  orderId,
  _trace: {
    traceId: blyp.currentTraceId(),
    requestId: blyp.currentRequestId(),
  },
})

// In the job worker
async function processRefund(job) {
  const log = createStructuredLog()
  log.set({
    job: { id: job.id, name: 'process-refund' },
    trace: {
      parentId: job.data._trace?.traceId,
      parentRequestId: job.data._trace?.requestId,
    },
  })
  // ... job logic
  log.emit('job.process-refund')
}
```

This connects the async job's trace back to the HTTP request that triggered it.

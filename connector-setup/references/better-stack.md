# Better Stack Connector

Better Stack (formerly Logtail) is a log management platform with structured search,
live tail, dashboards, and alerting. It's the best choice for teams who want to query
their Blyp emit blocks by field value.

## Installation

```bash
bun add @blyp/betterstack
```

## Environment Variables

```env
BETTERSTACK_SOURCE_TOKEN=your_token_here   # required
BETTERSTACK_ENDPOINT=https://in.logs.betterstack.com  # optional, default shown
```

Find your source token in Better Stack → Sources → [your source] → Source token.

## Basic Setup

```ts
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/betterstack'

blyp.use(createConnector())
// Reads BETTERSTACK_SOURCE_TOKEN from env automatically
```

## Advanced Config

```ts
blyp.use(createConnector({
  token: process.env.BETTERSTACK_SOURCE_TOKEN,
  endpoint: 'https://in.logs.betterstack.com',
  batch: {
    size: 100,
    intervalMs: 3000,
  },
  // Only send warn and above — skip info-level noise
  minLevel: 'warn',
  // Add static metadata to every event
  meta: {
    service: 'checkout-api',
    env: process.env.NODE_ENV,
    version: process.env.APP_VERSION,
  },
}))
```

## Querying in Better Stack

Blyp's structured emit blocks map directly to Better Stack's field search. Example queries:

```
user.plan = "pro"                         # All pro user requests
payment.status = "declined"               # Payment failures
duration > 1000                           # Slow requests (>1s)
level = "error" AND user.id = "1842"      # Errors for specific user
```

## Alerting

Set up alerts in Better Stack on:
- `level = "error"` — any error
- `payment.status = "declined"` — payment failures
- `duration > 2000` — p99 latency degradation

## Runtime Support

| Runtime   | Supported |
|-----------|-----------|
| Server    | ✅        |
| Browser   | ✅ (via ingestion proxy) |
| Edge      | ✅        |
| Expo      | ✅        |

---
name: blyp-connector-setup
description: >
  Use this skill when the user wants to connect Blyp to an external observability or analytics
  platform, asks "how do I send logs to X", mentions Better Stack, PostHog, Sentry, Datadog,
  Grafana, Honeycomb, OTLP, or any log drain/destination. Also trigger when the user asks
  about connector configuration, multi-destination fanout, connector errors, or forwarding
  structured events. Use this whenever a connector or drain destination is mentioned in any
  context — setup, debugging, or optimization.
---

# Blyp Connector Setup

Blyp connectors forward logs and structured events to external observability platforms.
Each connector supports auto mode (Blyp handles batching and delivery) and manual APIs
(you control flush timing). All connectors work across server, browser, and Expo runtimes
unless noted.

## Connector Overview

| Connector   | Best For                                        | Install                     |
|-------------|------------------------------------------------|------------------------------|
| Better Stack| Log storage, search, dashboards, alerting       | `bun add @blyp/betterstack`  |
| PostHog     | Product analytics + server-side event capture   | `bun add @blyp/posthog`      |
| Sentry      | Error tracking, performance, session replay     | `bun add @blyp/sentry`       |
| OTLP        | Datadog, Grafana Cloud, Honeycomb, any OTLP     | `bun add @blyp/otlp`         |

For connector-specific deep dives, read the reference file for that connector:
- `references/better-stack.md`
- `references/posthog.md`
- `references/sentry.md`
- `references/otlp.md`

## Choosing the Right Connector

Use this decision tree when the user isn't sure which connector to use:

**"I want to search and query my logs"** → Better Stack or Datadog via OTLP
**"I want to understand what users are doing"** → PostHog (combines logs + product analytics)
**"I want to track and alert on errors"** → Sentry (best error grouping + stack traces)
**"I already have Datadog/Grafana/Honeycomb"** → OTLP connector
**"I want multiple destinations"** → Multi-connector setup (see below)

If the user's company already has a contract with Datadog or Grafana Cloud, always recommend
OTLP — it avoids vendor lock-in and works with any OpenTelemetry-compatible backend.

## General Setup Pattern

All connectors follow the same pattern:

```ts
import { createConnector } from '@blyp/[connector-name]'

// 1. Create the connector (reads env vars by default)
const connector = createConnector({
  // connector-specific options
})

// 2. Register with Blyp core
import { blyp } from '@blyp/core'
blyp.use(connector)
```

Environment variables are always preferred over hardcoded values. Each connector section
lists the expected env vars.

## Multi-Connector Fanout

Send to multiple destinations simultaneously:

```ts
import { blyp } from '@blyp/core'
import { createConnector as betterStack } from '@blyp/betterstack'
import { createConnector as sentry } from '@blyp/sentry'

blyp.use([
  betterStack(), // all structured events → Better Stack
  sentry(),      // errors only → Sentry (connector handles filtering)
])
```

Blyp fans out to all registered connectors in parallel. One connector failing doesn't
block others — each has its own retry queue.

## Connector Delivery Guarantees

All connectors use:
- **Batching** — events are buffered and sent in batches (configurable size + interval)
- **Retry with backoff** — failed deliveries retry with exponential backoff + jitter
- **Non-blocking** — delivery happens in the background; response is never delayed

```ts
const connector = createConnector({
  batch: {
    size: 50,          // send when 50 events buffered
    intervalMs: 5000,  // or every 5s, whichever comes first
  },
  retry: {
    maxAttempts: 3,
    backoffMs: 1000,
  },
})
```

## Connector Debugging

If events aren't reaching the destination:

1. **Check env vars** — missing `BETTERSTACK_SOURCE_TOKEN` (or equivalent) is the #1 cause
2. **Enable connector debug mode** — `createConnector({ debug: true })` logs delivery
   attempts and errors to stdout
3. **Check Studio** — Studio shows connector delivery status in the sidebar
4. **Runtime mismatch** — some connectors don't support browser/edge runtimes. Check the
   connector's runtime compatibility table in its reference file.
5. **Flush on exit** — in serverless/short-lived runtimes, call `await blyp.flush()` before
   the function exits to ensure batched events are sent

## Serverless / Edge Considerations

In Cloudflare Workers, Vercel Edge, or similar short-lived runtimes:

```ts
// Always flush before returning
export default {
  async fetch(request, env, ctx) {
    const response = await handleRequest(request)
    ctx.waitUntil(blyp.flush()) // non-blocking flush after response
    return response
  }
}
```

Without `waitUntil`, the runtime may kill the process before the batch flushes.

## Per-Runtime Targeting

Send different events to different connectors based on runtime:

```ts
blyp.use(betterStack(), { runtime: 'server' })   // server only
blyp.use(posthog(), { runtime: ['browser', 'expo'] }) // client runtimes only
```

This avoids sending browser noise to a log platform sized for server events, and avoids
sending server internals to a product analytics tool.

## Reference Files

Read the relevant reference file for connector-specific config, env vars, filtering options,
and troubleshooting:
- `references/better-stack.md` — ingestion tokens, log levels, custom fields
- `references/posthog.md` — project API keys, event mapping, user identification
- `references/sentry.md` — DSN setup, error-only filtering, performance sampling
- `references/otlp.md` — endpoint config, Datadog vs Grafana vs Honeycomb specifics

# Sentry Connector

Sentry is the best choice for error tracking, grouping, and alerting. Blyp's Sentry connector
forwards errors with the full structured context from the emit block — far richer than a
bare stack trace.

## Installation

```bash
bun add @blyp/sentry
```

## Environment Variables

```env
SENTRY_DSN=https://your-dsn@sentry.io/project-id
SENTRY_ENVIRONMENT=production   # optional
SENTRY_RELEASE=1.2.3            # optional
```

## Basic Setup

```ts
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/sentry'

blyp.use(createConnector())
// By default: only error-level events are forwarded to Sentry
```

## What Gets Sent

When a Blyp error event fires, the connector sends to Sentry:
- The error message and stack trace
- All fields from the emit block as Sentry "extras"
- `user.id` mapped to Sentry's user context
- `requestId` mapped to Sentry's transaction name

```ts
// This Blyp error...
log.set({ user: { id: 1842, plan: 'pro' } })
log.set({ payment: { status: 'declined', provider: 'stripe' } })
blyp.error(new Error('Payment processing failed'))

// ...arrives in Sentry with extras:
// user: { id: '1842', plan: 'pro' }
// payment: { status: 'declined', provider: 'stripe' }
```

## Advanced Config

```ts
blyp.use(createConnector({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  release: process.env.APP_VERSION,

  // Also capture warnings (not just errors)
  minLevel: 'warn',

  // Sample rate for performance transactions
  tracesSampleRate: 0.1,

  // Scrub sensitive fields before sending
  beforeSend: (event) => {
    delete event.extra?.['user.email']
    return event
  },
}))
```

## Runtime Support

| Runtime   | Supported |
|-----------|-----------|
| Server    | ✅        |
| Browser   | ✅        |
| Edge      | ✅        |
| Expo      | ✅        |

## Pairing with Better Stack

Typical production setup — all logs to Better Stack, errors to Sentry:

```ts
blyp.use(betterStack())                              // all events
blyp.use(sentry(), { minLevel: 'error' })            // errors only → Sentry
```

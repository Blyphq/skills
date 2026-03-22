# PostHog Connector

PostHog combines product analytics, session replay, and feature flags. Use it when you want
your server-side Blyp events to appear alongside frontend product analytics.

## Installation

```bash
bun add @blyp/posthog
```

## Environment Variables

```env
POSTHOG_API_KEY=phc_your_project_api_key
POSTHOG_HOST=https://app.posthog.com   # or your self-hosted URL
```

## Basic Setup

```ts
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/posthog'

blyp.use(createConnector())
```

## User Identification

PostHog needs a `distinctId` to associate events with users. Blyp maps `user.id` to
PostHog's `distinctId` automatically, but you can override:

```ts
blyp.use(createConnector({
  getDistinctId: (event) => event.user?.id ?? event.sessionId ?? 'anonymous',
}))
```

## Event Mapping

Blyp emit blocks become PostHog events. The `msg` field (`.emit('checkout')`) becomes
the PostHog event name, and all `.set()` fields become properties:

```ts
// Blyp emit
log.set({ user: { id: 1842, plan: 'pro' }, order: { total: 9999 } })
log.emit('checkout.complete')

// PostHog event received
{
  event: 'checkout.complete',
  distinctId: '1842',
  properties: {
    'user.plan': 'pro',
    'order.total': 9999,
    // + Blyp metadata: $lib, timestamp, etc.
  }
}
```

## Filtering: Only Send Product Events

You probably don't want health checks and internal logs in PostHog. Filter to
business-relevant events only:

```ts
blyp.use(createConnector({
  filter: (event) => [
    'checkout.complete',
    'checkout.failed',
    'user.signup',
    'user.upgrade',
    'feature.used',
  ].includes(event.msg ?? ''),
}))
```

## Combining with Another Connector

Common pattern: PostHog for product analytics + Better Stack for all logs:

```ts
blyp.use(betterStack())  // everything
blyp.use(posthog(), {
  filter: (event) => event.level !== 'debug', // skip debug noise
})
```

## Runtime Support

| Runtime   | Supported |
|-----------|-----------|
| Server    | ✅        |
| Browser   | ✅ (via proxy — don't expose API key) |
| Edge      | ✅        |
| Expo      | ✅        |

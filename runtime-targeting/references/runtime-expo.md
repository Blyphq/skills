# Expo / React Native Runtime

Blyp runs on Expo with automatic offline queuing, background-safe flush, and React Native
compatible APIs (no Node.js dependencies).

## Installation

```bash
bun add @blyp/core @blyp/expo
```

## Basic Setup

```ts
// app/_layout.tsx (or App.tsx)
import { blyp } from '@blyp/core'
import { createExpoDrain } from '@blyp/expo'

blyp.use(createExpoDrain({
  endpoint: 'https://your-api.com/api/_blyp/ingest',
  // Offline queue: stores events in SQLite when network is unavailable
  offline: {
    enabled: true,
    maxQueueSize: 500,      // max events to queue offline
    flushOnForeground: true, // flush when app comes to foreground
  },
  batch: {
    size: 20,
    intervalMs: 5000,
  },
}))
```

## Offline Queuing

React Native apps may be offline. Blyp's Expo drain stores events in SQLite when the
network is unavailable and flushes automatically when connectivity is restored:

```ts
createExpoDrain({
  offline: {
    enabled: true,
    storage: 'sqlite',      // uses expo-sqlite internally
    maxQueueSize: 1000,
    retryOnForeground: true,
    retryOnConnectivity: true,
  },
})
```

## App Lifecycle Integration

Flush when the app goes to background (before iOS/Android suspends the process):

```ts
// app/_layout.tsx
import { AppState } from 'react-native'
import { blyp } from '@blyp/core'

AppState.addEventListener('change', async (nextState) => {
  if (nextState === 'background') {
    await blyp.flush() // don't lose events when app suspends
  }
})
```

## Logging User Actions

For Expo, structured logs are great for tracking user flows:

```ts
import { createStructuredLog } from '@blyp/core'

async function handleCheckout() {
  const log = createStructuredLog()
  log.set({ user: { id: currentUser.id, plan: currentUser.plan } })
  log.set({ cart: { items: cart.length, total: cartTotal } })

  try {
    const result = await processPayment()
    log.set({ payment: { status: 'success', orderId: result.orderId } })
    log.emit('checkout.complete')
  } catch (err) {
    log.set({ payment: { status: 'failed', error: err.message } })
    log.emit('checkout.failed', 'error')
  }
}
```

## Bundle Size

Blyp's core is tree-shakeable. The Expo drain adds ~12kB gzip. To minimize:

```ts
// Import only what you use
import { blyp } from '@blyp/core'       // core only
import { createExpoDrain } from '@blyp/expo' // expo drain
// Don't import server-side connectors in Expo code
```

## Environment Config

```ts
// app.config.ts
export default {
  extra: {
    blypEndpoint: process.env.BLYP_INGEST_ENDPOINT,
  },
}

// In app
import Constants from 'expo-constants'
const endpoint = Constants.expoConfig?.extra?.blypEndpoint
```

## Runtime Capabilities

| Feature              | Expo          |
|----------------------|---------------|
| createStructuredLog  | ✅            |
| Direct connector     | ❌ (use proxy) |
| Offline queue        | ✅ (SQLite)   |
| Background flush     | ✅            |
| File drain           | ❌            |
| Network-aware retry  | ✅            |

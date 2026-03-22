# Sampling Strategies

Control which traces Blyp keeps to reduce noise and cost without losing critical signal.

## Two-Tier Sampling

Blyp uses head sampling (decide early, reduce volume) and tail sampling (rescue critical
events after the fact).

```ts
blyp.configure({
  sampling: {
    // Head sampling: per-level keep rates (applied at emit time)
    rates: {
      debug: 0,    // drop all debug
      info:  10,   // keep 10% of info
      warn:  50,   // keep 50% of warn
      error: 100,  // always keep errors
    },
    // Tail sampling: force-keep if any field matches
    keep: [
      { 'user.plan': 'enterprise' },   // always keep enterprise users
      { 'payment.status': 'declined' }, // always keep payment failures
      { duration: { gte: 2000 } },     // always keep slow requests (>2s)
      { path: '/api/checkout' },        // always keep checkout path
    ],
  },
})
```

## Force-Keep a Specific Trace

Call `blyp.keepTrace()` anywhere in the request lifecycle to override sampling:

```ts
// In a request handler
if (user.plan === 'enterprise' || user.isVip) {
  blyp.keepTrace({ reason: 'high-value-user' })
}

// After detecting something interesting
if (response.status >= 500) {
  blyp.keepTrace({ reason: 'server-error' })
}
```

## Force-Drop a Trace

For noisy health checks or synthetic monitors:

```ts
// Health check endpoint
export async function GET() {
  blyp.dropTrace() // never store this
  return Response.json({ ok: true })
}
```

## Dynamic Sampling by Route

```ts
blyp.configure({
  sampling: {
    routes: {
      '/health':        { rate: 0 },     // never
      '/api/checkout':  { rate: 100 },   // always
      '/api/search':    { rate: 5 },     // 5%
      '/api/*':         { rate: 20 },    // default API: 20%
    },
  },
})
```

## Recommended Defaults by Traffic Volume

| Monthly requests | info rate | warn rate | error rate |
|-----------------|-----------|-----------|------------|
| < 100k          | 100%      | 100%      | 100%       |
| 100k – 1M       | 20%       | 100%      | 100%       |
| 1M – 10M        | 5%        | 50%       | 100%       |
| > 10M           | 1%        | 10%       | 100%       |

Always keep errors at 100%. The cost of missing an error far exceeds storage cost.

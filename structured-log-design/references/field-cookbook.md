# Field Cookbook

What to log for specific use cases. Copy these patterns into your handlers.

---

## Authentication / Session

```ts
// Login handler
log.set({ auth: {
  method: 'email',           // 'email' | 'oauth' | 'magic-link' | 'passkey'
  provider: 'github',        // for OAuth
  userId: user.id,
  isNewUser: wasCreated,
  mfaRequired: user.mfaEnabled,
} })

// Session validation middleware
log.set({ session: {
  id: session.id,
  userId: session.userId,
  expiresAt: session.expiresAt,
  isExpired: session.expiresAt < Date.now(),
} })
```

---

## Payments / Billing

```ts
log.set({ payment: {
  provider: 'stripe',
  intent: paymentIntent.id,
  amount: amountCents,       // always store in minor units (cents)
  currency: 'usd',
  status: charge.status,     // 'succeeded' | 'declined' | 'pending'
  declineCode: charge.declineCode ?? null,
  isRetryable: charge.isRetryable,
} })

// Subscription events
log.set({ subscription: {
  plan: 'pro',
  interval: 'monthly',
  trialEnd: sub.trialEnd ?? null,
  cancelAtPeriodEnd: sub.cancelAtPeriodEnd,
} })
```

---

## Database Queries

```ts
// Wrap slow queries
const dbStart = Date.now()
const results = await db.query(sql, params)
log.set({ db: {
  operation: 'select',       // 'select' | 'insert' | 'update' | 'delete'
  table: 'orders',
  durationMs: Date.now() - dbStart,
  rowCount: results.length,
  cached: results.fromCache ?? false,
} })
```

---

## External HTTP Calls

```ts
const start = Date.now()
const res = await fetch(externalUrl, options)
log.set({ http: {
  url: externalUrl,
  method: 'POST',
  status: res.status,
  durationMs: Date.now() - start,
  ok: res.ok,
} })
```

---

## AI / LLM Calls

```ts
// Use blyp.ai.wrap() for automatic tracking, but if manual:
log.set({ ai: {
  model: 'claude-sonnet-4-20250514',
  provider: 'anthropic',
  inputTokens: usage.inputTokens,
  outputTokens: usage.outputTokens,
  durationMs: Date.now() - aiStart,
  toolCalls: toolCalls.map(t => t.name),
  finishReason: response.finishReason,
  estimatedCostUsd: estimateCost(usage),
} })
```

---

## File Uploads

```ts
log.set({ upload: {
  filename: file.name,
  mimeType: file.type,
  sizeBytes: file.size,
  destination: 'r2',         // 's3' | 'r2' | 'gcs'
  key: uploadedKey,
  durationMs: Date.now() - uploadStart,
} })
```

---

## Email / Notifications

```ts
log.set({ notification: {
  channel: 'email',          // 'email' | 'sms' | 'push' | 'webhook'
  provider: 'resend',
  template: 'order-confirmation',
  recipientId: user.id,      // never log raw email
  messageId: result.id,
  durationMs: Date.now() - start,
} })
```

---

## Background Jobs / Queue Workers

```ts
// At job start
log.set({ job: {
  name: 'process-refund',
  queue: 'payments',
  attempt: job.attemptsMade + 1,
  maxAttempts: job.opts.attempts,
  jobId: job.id,
  payload: { orderId: job.data.orderId }, // log safe subset of payload
} })

// At job end
log.set({ job: { ...log.get('job'), status: 'completed', durationMs: elapsed } })
log.emit('job.process-refund')
```

---

## Feature Flags / A/B Tests

```ts
log.set({ flags: {
  checkoutV2: flagService.isEnabled('checkout-v2', user.id),
  newPricing: flagService.getVariant('pricing-experiment', user.id),
} })
```

---

## Rate Limiting

```ts
log.set({ rateLimit: {
  key: `user:${user.id}:api`,
  remaining: limit.remaining,
  limit: limit.total,
  resetAt: limit.resetAt,
  isLimited: limit.remaining <= 0,
} })
```

---

## Cache

```ts
log.set({ cache: {
  key: cacheKey,
  hit: result !== null,
  store: 'redis',            // 'redis' | 'memory' | 'cdn'
  ttl: TTL_SECONDS,
} })
```

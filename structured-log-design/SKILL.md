---
name: blyp-structured-log-design
description: >
  Use this skill when the user wants to design or improve their structured logging, asks how
  to use createStructuredLog(), .set(), or .emit(), wants to know what fields to log, is
  building a new request handler and wants it well-instrumented from the start, or asks about
  wide event design, context grouping, log schema, or what information to put in their logs.
  Also trigger when the user pastes a handler and asks "how should I log this?" or "what should
  I track here?" This is the core Blyp pattern — use this skill liberally whenever structured
  logging or emit design is involved.
---

# Blyp Structured Log Design

The core Blyp pattern is: accumulate context throughout a request lifecycle, emit one rich
event at the end. This skill teaches you to design effective structured logs — what to track,
when to set context, how to group fields, and how to make the emit block genuinely useful
for debugging and observability.

## The createStructuredLog Lifecycle

```ts
import { createStructuredLog } from '@blyp/core'

// 1. Create — once per request, at the top of the handler
const log = createStructuredLog()

// 2. Set — accumulate context as the request progresses
log.set({ user: { id: req.user.id, plan: req.user.plan } })
// ... do work ...
log.set({ cart: { items: cart.length, total: cart.total } })
// ... more work ...
log.set({ payment: { provider: 'stripe', status: charge.status } })

// 3. Emit — once, at the end (or in finally block)
log.emit('checkout') // "checkout" is the event name / msg field
```

The emit block captures the cumulative state of all `.set()` calls. The power is that
a single event tells the complete story of the request.

## Designing What to Track

When a user shows you a request handler and asks what to log, use this framework:

### 1. Identity Context (who)
Always set this first — it makes every log queryable by user:
```ts
log.set({ user: { id: user.id, plan: user.plan, role: user.role } })
```

### 2. Input Context (what was requested)
The data that drove the request:
```ts
log.set({ request: { cartId, couponCode, shippingMethod } })
```

### 3. State Context (what the system found)
What your data layer returned:
```ts
log.set({ cart: { items: cart.items.length, total: cart.totalCents, currency: 'USD' } })
```

### 4. Decision Context (what your code decided)
Business logic outcomes — invaluable for debugging edge cases:
```ts
log.set({ pricing: { discount: appliedDiscount, finalTotal: finalTotalCents } })
```

### 5. External Call Context (what you called)
Timing and results of external dependencies:
```ts
log.set({ stripe: { chargeId: charge.id, duration: Date.now() - stripeStart } })
```

### 6. Outcome Context (what happened)
Final result — set this right before emit:
```ts
log.set({ result: { orderId: order.id, status: 'fulfilled' } })
```

## Placement of .set() Calls

Place `.set()` calls **after** each significant operation completes. This way, if an error
is thrown partway through, the emit block captures how far the request got:

```ts
const log = createStructuredLog()

// ✅ Good — context accumulates progressively
log.set({ user: { id: userId } })
const user = await db.getUser(userId)
log.set({ user: { ...log.get('user'), plan: user.plan } }) // merge more fields

const cart = await db.getCart(cartId)
log.set({ cart: { items: cart.items.length, total: cart.total } })

const charge = await stripe.charge(cart.total)
log.set({ payment: { chargeId: charge.id, status: charge.status } })

log.emit('checkout')
```

If `stripe.charge()` throws, the emit block (captured in the error handler) will have
`user` and `cart` context — enough to know *who* hit the error and *what* they were doing.

## The try/finally Pattern

Always use `try/finally` to guarantee emit is called, even on error:

```ts
const log = createStructuredLog()
try {
  log.set({ user: { id: userId } })
  // ... handler logic
  log.set({ status: 'success' })
  return result
} catch (err) {
  log.set({ error: { message: err.message, code: err.code } })
  throw err // rethrow — Blyp error middleware will call emit
} finally {
  log.emit('checkout') // always runs
}
```

## Field Naming Conventions

Use these consistently across your codebase so logs are queryable:

| Pattern               | Example                              | Why                              |
|-----------------------|--------------------------------------|----------------------------------|
| Dot-grouped fields    | `user.id`, `cart.total`              | Queryable namespaces             |
| camelCase keys        | `inputTokens`, `chargeId`            | Consistent, JS-native            |
| Durations in ms       | `db.durationMs: 84`                  | Comparable across operations     |
| Counts as numbers     | `cart.items: 3`, not `"3 items"`     | Filterable/aggregatable          |
| Status as strings     | `payment.status: 'declined'`         | Human-readable, enumerable       |
| IDs as strings        | `user.id: '1842'` (not number)       | Safe for large IDs               |

## Anti-Patterns to Avoid

### ❌ Logging inside loops
```ts
// Bad — N log events for one request
for (const item of cart.items) {
  log.set({ item: item.id }) // overwrites each time!
  blyp.info('processing item', item)
}
```
```ts
// Good — accumulate, emit once
const processed = []
for (const item of cart.items) {
  const result = await processItem(item)
  processed.push({ id: item.id, status: result.status })
}
log.set({ items: { count: processed.length, results: processed } })
```

### ❌ Module-scoped structured log (context bleed)
```ts
// Bad — shared across requests!
const log = createStructuredLog() // at module top level
export async function handler(req) {
  log.set({ user: req.user }) // leaks into next request
}
```
```ts
// Good — fresh instance per request
export async function handler(req) {
  const log = createStructuredLog()
  log.set({ user: req.user })
}
```

### ❌ Stringifying context
```ts
// Bad — unqueryable
log.set({ context: JSON.stringify({ user, cart }) })
```
```ts
// Good — structured, queryable
log.set({ user: { id: user.id }, cart: { total: cart.total } })
```

### ❌ Logging PII unnecessarily
```ts
// Bad
log.set({ user: { email: user.email, password: user.hashedPassword } })
```
```ts
// Good
log.set({ user: { id: user.id, plan: user.plan } }) // ID is enough for correlation
```

## Designing for Downstream Queries

Think about the queries you'll want to run in Better Stack / Datadog / PostHog:

- "Show me all failed payments for pro users" → need `user.plan` + `payment.status`
- "What's the p99 latency for checkout?" → need `duration` (added by middleware)
- "Which cart sizes correlate with payment failure?" → need `cart.items` + `payment.status`
- "Which users are hitting errors?" → need `user.id` + `level: error`

For each query you'd want to run, verify the emit block has the required fields.

## emit() Arguments

```ts
log.emit()            // msg = undefined, level = 'info'
log.emit('checkout')  // msg = 'checkout', level = 'info'
log.emit('checkout', 'warn')  // msg = 'checkout', level = 'warn'
log.emit('checkout', 'error') // msg = 'checkout', level = 'error'
```

Use a consistent event name scheme across your codebase:
- Route handlers: use the route name — `'checkout'`, `'user.update'`
- Background jobs: use the job name — `'send-email'`, `'sync-inventory'`
- Webhooks: use `'webhook.[provider]'` — `'webhook.stripe'`

## Reference Files

- `references/schema-examples.md` — example emit blocks for 10 common handler patterns
- `references/field-cookbook.md` — what to log for specific use cases (auth, payments, AI, jobs)

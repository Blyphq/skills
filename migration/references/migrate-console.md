# Migrating from console.log to Blyp

For codebases with scattered `console.log` / `console.error` calls and no formal logger,
this guide covers both quick replacement and incremental enrichment.

## Quick Replace (Phase 1)

The fastest migration is a drop-in shim. Replace `console` calls with Blyp's plain API:

```ts
// lib/logger.ts
import { blyp } from '@blyp/core'

// Drop-in replacements
export const log = {
  info:  (msg: string, ...args: any[]) => blyp.info(msg, ...args),
  warn:  (msg: string, ...args: any[]) => blyp.warn(msg, ...args),
  error: (msg: string | Error, ...args: any[]) => blyp.error(msg, ...args),
  debug: (msg: string, ...args: any[]) => blyp.debug(msg, ...args),
}
```

Then do a global find-replace in your repo:
```
console.log(   →  log.info(
console.warn(  →  log.warn(
console.error( →  log.error(
```

This gets logs flowing to your connector immediately with zero behavior change.

## Identifying High-Value Upgrade Targets (Phase 2)

After Phase 1, look for `log.info()` calls in request handlers — these are the highest
ROI upgrade targets. Signs a call should become a structured log:

- It logs multiple related fields: `log.info('order created', { userId, orderId, total })`
- It's inside a try/catch
- It logs the result of an async operation
- There are 3+ log calls in the same function

## Codemod Pattern

For large codebases, use a find-replace pattern to convert scattered calls:

### Pattern: Object argument → .set()

```ts
// Before
console.log('checkout', { userId, orderId, total, status })

// After
const log = createStructuredLog()
log.set({ user: { id: userId }, order: { id: orderId, total }, status })
log.emit('checkout')
```

### Pattern: Multiple console.log in one function

```ts
// Before — 4 separate logs, impossible to correlate
async function processOrder(userId, cartId) {
  console.log('starting checkout', { userId })
  const cart = await db.getCart(cartId)
  console.log('cart loaded', { items: cart.items.length })
  const charge = await stripe.charge(cart.total)
  console.log('payment result', { chargeId: charge.id, status: charge.status })
  console.log('order complete')
}

// After — one structured emit
async function processOrder(userId, cartId) {
  const log = createStructuredLog()
  log.set({ user: { id: userId } })
  const cart = await db.getCart(cartId)
  log.set({ cart: { items: cart.items.length, total: cart.total } })
  const charge = await stripe.charge(cart.total)
  log.set({ payment: { chargeId: charge.id, status: charge.status } })
  log.emit('order.process')
}
```

## Removing console.log Permanently

To prevent console.log from sneaking back in, add an ESLint rule:

```json
// .eslintrc.json
{
  "rules": {
    "no-console": ["error", { "allow": [] }]
  }
}
```

Or a looser version during migration that warns instead of errors:
```json
{
  "rules": {
    "no-console": "warn"
  }
}
```

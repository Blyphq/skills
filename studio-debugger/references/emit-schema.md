# Emit Schema Reference

Conventions for naming and organizing fields in Blyp emit blocks.

## Top-Level Field Groups

Always group related fields under a namespace key. Prefer 2-level nesting max.

```ts
// ✅ Good
log.set({ user: { id: 1842, plan: 'pro' } })
log.set({ cart: { items: 3, total: 9999 } })
log.set({ payment: { provider: 'stripe', status: 'declined' } })

// ❌ Avoid
log.set({ userId: 1842, userPlan: 'pro', cartItems: 3 })
```

## Recommended Field Groups

| Group      | Fields                                              | Notes                              |
|------------|-----------------------------------------------------|------------------------------------|
| `user`     | `id`, `plan`, `email`, `role`                       | Always set early in handler        |
| `request`  | `id`, `ip`, `userAgent`                             | Set by middleware automatically     |
| `cart`     | `items`, `total`, `currency`                        | E-commerce context                 |
| `payment`  | `provider`, `status`, `chargeId`, `currency`        | Payment context                    |
| `db`       | `query`, `duration`, `rows`, `table`                | Per-query timing                   |
| `ai`       | `model`, `inputTokens`, `outputTokens`, `toolCalls` | AI call context                    |
| `job`      | `name`, `attempt`, `queue`, `duration`              | Background job context             |
| `error`    | `why`, `fix`, `code`, `retryable`                   | Structured error fields            |

## Reserved / Auto-Populated Fields

These are set by Blyp internals — don't override them:
- `level` — log level (info, warn, error)
- `msg` — the message string passed to `.emit(msg)`
- `timestamp` — ISO timestamp at emit time
- `requestId` — injected by HTTP middleware
- `duration` — request duration in ms (HTTP middleware)
- `method` — HTTP method
- `path` — request path
- `status` — HTTP status code

## Naming Conventions

- Use `camelCase` for field names: `inputTokens`, not `input_tokens`
- Use dot-notation grouping (2 levels): `user.id`, not `userId`
- Duration fields: always in milliseconds, suffix with `Ms` if ambiguous: `db.durationMs`
- Counts: suffix with `Count` if ambiguous: `cart.itemCount`
- Boolean flags: prefix with `is` or `has`: `payment.isRetryable`, `user.hasVerifiedEmail`

## Minimum Viable Emit Block

For any HTTP request handler, the emit block should at minimum contain:

```json
{
  "level": "info",
  "msg": "handler-name",
  "requestId": "req_xxx",
  "user": { "id": "..." },
  "status": 200,
  "duration": 84
}
```

Without `user.id` or equivalent identity, you can't correlate issues to specific users in
downstream observability tools.

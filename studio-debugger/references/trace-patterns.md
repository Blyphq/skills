# Trace Patterns Reference

A catalog of common Blyp Studio trace patterns, what they mean, and how to fix or improve them.

---

## Pattern 1: The Silent Gap

**Symptom:**
```
+0ms   http   POST /api/search
+8ms   struct  query parsed
+1240ms http  200
```
**Diagnosis:** 1.2s gap — a completely unobserved operation (usually a DB query or external API call).
**Fix:** Wrap the operation with `.set()` before and after, or use a timing helper:
```ts
log.set({ search: { query, started: Date.now() } })
const results = await db.search(query)
log.set({ search: { results: results.length, duration: Date.now() - started } })
```

---

## Pattern 2: Thin Emit Block

**Symptom:** 12 events in timeline, emit block has only `status` and `method`.
**Diagnosis:** User is using `blyp.info()` (plain logger) instead of `createStructuredLog().set()`.
**Fix:** Migrate to structured logging — replace `blyp.info('user loaded', user)` with
`log.set({ user: { id: user.id, plan: user.plan } })`.

---

## Pattern 3: Error With No Context

**Symptom:**
```
+312ms  error  UnhandledError: Cannot read property 'id' of undefined
```
Emit block has no user, no request context.
**Diagnosis:** Error thrown before any `.set()` calls, or thrown in a scope that doesn't have
the structured log instance.
**Fix:** Always set identity context at the top of the handler, before any operations that
could fail.

---

## Pattern 4: Duplicate Traces

**Symptom:** Two traces appear for one user action, ~1ms apart, with identical paths.
**Diagnosis:** Middleware registered twice, or framework calling the handler twice (e.g., React
Server Components double-invoking in dev mode).
**Fix:** Check middleware registration. For RSC, add `if (process.env.NODE_ENV === 'development')`
guard or use a deduplication key.

---

## Pattern 5: Missing Trace ID

**Symptom:** Emit block has no `requestId` or `traceId`.
**Diagnosis:** The Blyp middleware isn't injecting request IDs — either middleware not
registered, or custom handler bypassing it.
**Fix:** Ensure `blyp.http()` middleware is registered before route handlers. For custom
handlers: `log.set({ requestId: crypto.randomUUID() })`.

---

## Pattern 6: All Events Are "plain" Type

**Symptom:** Every timeline entry shows type `plain`, no `struct` events.
**Diagnosis:** `createStructuredLog()` was never initialized, or the user is only using
`blyp.info()` / `blyp.error()` (the plain API).
**Fix:** Introduce `createStructuredLog()` in the request handler and replace plain calls with
`.set()` + `.emit()`.

---

## Pattern 7: emit() Never Called

**Symptom:** Timeline has many `struct` events but no emit block at the bottom.
**Diagnosis:** `.emit()` was never called — usually because of an early return, unhandled
exception, or the developer forgot to call it.
**Fix:** Use a `try/finally` pattern:
```ts
const log = createStructuredLog()
try {
  // handler logic
  log.set({ status: 'success' })
  return result
} finally {
  log.emit() // always runs
}
```

---

## Pattern 8: Cascading Errors

**Symptom:**
```
+120ms  error  DB connection failed
+121ms  error  Cannot read cart: undefined
+122ms  error  Payment service unavailable
```
**Diagnosis:** One root failure causing downstream errors — each looks independent but they're all
caused by the DB connection drop.
**Fix:** Catch the root error, set it in the log context, and rethrow or handle early. Don't
let downstream errors pollute the trace:
```ts
try {
  const db = await connectDB()
} catch (err) {
  log.set({ db: { error: err.message, fatal: true } })
  throw err // single trace entry, not a cascade
}
```

---

## Pattern 9: High Token Count on AI Endpoints

**Symptom:** An `/api/chat` trace shows `duration: 4500ms` but no token breakdown.
**Diagnosis:** AI calls are not wrapped with Blyp's AI observability helpers.
**Fix:** Use `blyp.ai.wrap()` to instrument model calls — this surfaces `inputTokens`,
`outputTokens`, `msToFirstChunk`, and `toolCalls` in the emit block automatically.

---

## Pattern 10: Context Bleed Between Requests

**Symptom:** Emit blocks contain fields from the *previous* request.
**Diagnosis:** `createStructuredLog()` is being called at module scope (singleton) instead of
per-request scope.
**Fix:** Always create a new structured log instance *inside* the request handler, not outside it.

---

## Pattern 11: Browser Events Not Appearing

**Symptom:** Server traces look fine but client-side events are missing from Studio.
**Diagnosis:** Browser drain not configured, or the ingestion endpoint isn't reachable.
**Fix:** Verify `@blyp/core` browser setup and that the ingestion endpoint (`/api/_blyp/ingest`
or similar) is proxied correctly in the dev server config.

---

## Pattern 12: Structured Log Fields Are Nested Too Deep

**Symptom:** Emit block looks like `{ request: { context: { user: { profile: { id: 1842 } } } } }`.
**Diagnosis:** Over-nesting makes fields hard to query in downstream tools (Better Stack, Axiom).
**Fix:** Keep nesting to 2 levels max: `user.id`, `cart.total`, `payment.status`. Flatten
where possible.

---

## Pattern 13: Timestamps Out of Order

**Symptom:** `+243ms` appears before `+189ms` in the Studio timeline.
**Diagnosis:** Events from concurrent async operations are interleaving. The `+Nms` offset is
wall-clock from trace start, not execution order.
**Fix:** This is expected for concurrent code. Add a `parallel: true` or `span` field to
events that are intentionally concurrent so they read correctly.

---

## Pattern 14: Zero-Duration Traces

**Symptom:** `trace_X · 0ms · 1 event`
**Diagnosis:** `.emit()` was called immediately after `.set()` without any async operations —
usually a health check or ping endpoint.
**Fix:** Normal for health checks. If it's a real handler, the async work is happening outside
the structured log scope.

---

## Pattern 15: Plain Errors vs Structured Errors

**Symptom:**
```
error   Error: Payment failed
```
vs what it should look like:
```
error   payment.status=declined why="Card declined by issuer" fix="Try a different card"
```
**Diagnosis:** Using `throw new Error('Payment failed')` instead of Blyp's structured error.
**Fix:**
```ts
// Before
throw new Error('Payment failed')

// After
throw blyp.createError({
  status: 402,
  message: 'Payment failed',
  why: charge.decline_reason,
  fix: 'Try a different payment method',
})
```

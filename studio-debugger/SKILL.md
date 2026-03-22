---
name: blyp-studio-debugger
description: >
  Use this skill whenever the user is working with Blyp Studio, analyzing Studio output,
  interpreting trace timelines, debugging request traces, asking what a log means, trying to
  understand latency, correlating errors across a trace, or pasting any output that looks like
  a Blyp Studio stream (lines with +Nms, trace IDs, structured fields, emit blocks). Also
  trigger when the user says things like "Studio shows X", "my trace shows", "I see this in
  Studio", or "why is this slow in Studio". This is Blyp's killer feature — always use this
  skill when Studio output is involved.
---

# Blyp Studio Debugger

Blyp Studio is a local UI (`bunx @blyp/cli studio` → `localhost:3003`) that shows live log
streams, structured events, and request traces for the current project directory. This skill
teaches you to read Studio output deeply and help users diagnose issues, improve their
instrumentation, and understand what their application is actually doing.

## Reading a Studio Trace

A Studio trace looks like this in the timeline view:

```
workspace › checkout › trace_84f2                         live

+0ms    plain    [INFO] server booted
+84ms   http     GET /api/checkout 200 84ms   trace="req_84f2"
+142ms  struct   structuredLog.set user.id=1842 cart.total=9999
+189ms  struct   structuredLog.info payment authorized
+243ms  error    payment.status=declined why="Card declined by issuer"

emit
checkout
user.id=1842  user.plan=pro
cart.items=3  cart.total=9999
status=402

trace_84f2 · 243ms · 5 events · 1 error
```

**Anatomy of each line:**
- `+Nms` — offset from trace start. Gaps here reveal blocking operations.
- `plain / http / struct / error` — the log type. Plain = unstructured, struct = accumulated
  context from `createStructuredLog()`, http = middleware-captured HTTP, error = thrown/caught.
- The payload — fields set via `.set()`, plain message strings, or error metadata.
- The **emit block** at the bottom — the final wide event snapshot with all accumulated fields.

## Diagnosing Common Patterns

### Latency Spikes

When a user shows you a trace, check the `+Nms` offsets for large jumps. A gap of >100ms
between two events almost always means:
1. An unlogged async operation (DB query, external HTTP call, file I/O)
2. A blocking synchronous operation
3. Cold start / module initialization

**Ask the user:** "What's happening in your code between line X and line Y?" Then suggest
adding a `.set()` call around the suspected operation so future traces surface it.

**Example diagnosis prompt a user might give you:**
```
+0ms   http    POST /api/orders
+12ms  struct  user loaded
+847ms struct  order created   ← 835ms gap!
+849ms http    200
```
→ Response: the gap between "user loaded" and "order created" is 835ms. Suggest wrapping the
order creation call with timing context: `log.set({ db.query: 'insert_order', started: Date.now() })`.

### Missing Context in Emit Block

If the emit block is sparse (only `status`, `method`, `path`) but the trace has many `.set()`
calls, the context never reached the emit. Common causes:
- The `createStructuredLog()` instance was created *after* some `.set()` calls happened on a
  different instance
- The middleware wasn't registered (check for `blyp.http()` in the framework setup)
- Early return before `.emit()` was called

Walk the user through the `createStructuredLog() → .set() → .emit()` lifecycle and find
where the chain broke.

### Errors Without Context

An error log with just `message` and no surrounding fields means the error was thrown before
any `.set()` calls accumulated context. Suggest restructuring so user/session context is set
early in the request handler.

Good pattern:
```ts
const log = createStructuredLog()
log.set({ user: { id: req.user.id, plan: req.user.plan } }) // ← set context first
// ... rest of handler
```

### Multiple Traces for One Request

If Studio shows two or more traces with similar timestamps for a single user action, it often
means the client is double-submitting, a retry is happening, or there's a misconfigured
middleware that creates two log contexts. Ask the user to check for duplicate middleware
registration.

## Suggesting Instrumentation Improvements

When a user shows you their trace, proactively identify what's missing. Use this checklist:

- [ ] Is there a `user.id` or `session.id` in the emit block? (If not: can't correlate across requests)
- [ ] Are slow operations bracketed with timing context? (If not: latency is invisible)
- [ ] Does every error have `why` and ideally `fix` fields?
- [ ] Are external calls (DB, HTTP, queue) represented in the emit block?
- [ ] Is `trace_id` / `request_id` present for cross-service correlation?
- [ ] Does the emit block have enough business context to answer "who did what"?

For each missing item, suggest the exact `.set()` call to add.

## Launching and Configuring Studio

If the user hasn't launched Studio yet or is having trouble:

```bash
# Launch Studio for current project
bunx @blyp/cli studio

# Studio opens at localhost:3003
# It watches the current working directory — run from your project root
```

Studio requires `@blyp/core` to be installed and at least one `blyp.*` call in the
application. If Studio shows an empty stream, check:
1. Is the app running? Studio only shows live/recent events.
2. Is `@blyp/core` imported and initialized in the app?
3. Is the terminal running Studio in the same project directory as the app?

## Interpreting the Emit Block

The emit block is the final structured event — the single "wide event" that Blyp emits once
per request lifecycle. When analyzing it:

- **Fields present** = context that was successfully accumulated
- **Fields missing** = either never set, or set on a different log instance
- **`status`** = HTTP status code or custom status for non-HTTP flows
- **Nested objects** = prefer `user.id` over `userId` — group related fields

If the emit block looks like this:
```json
{
  "level": "info",
  "msg": "checkout",
  "user": { "id": 1842, "plan": "pro" },
  "status": 402
}
```
…but the trace had 8 events, ask the user why `cart`, `payment`, and other domain fields
aren't in the emit. They're probably being logged with `blyp.info()` (plain) instead of
`createStructuredLog().set()` (structured).

## Reference Files

- `references/trace-patterns.md` — catalog of 15+ trace patterns with diagnosis and fix
- `references/emit-schema.md` — field naming conventions and recommended emit structure
- `references/studio-cli.md` — Studio CLI flags, filtering, and export options

Read these references when the user's issue isn't covered by the patterns above, or when they
ask about Studio configuration options.

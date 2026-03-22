# Schema Examples

Example emit blocks for 10 common handler patterns. Use these as templates.

---

## 1. User Authentication (Login)

```json
{
  "level": "info",
  "msg": "auth.login",
  "requestId": "req_abc123",
  "duration": 142,
  "user": { "id": "1842", "plan": "pro" },
  "auth": {
    "method": "email",
    "isNewUser": false,
    "mfaUsed": false,
    "sessionId": "sess_xyz"
  },
  "status": 200
}
```

---

## 2. E-Commerce Checkout (Success)

```json
{
  "level": "info",
  "msg": "checkout",
  "requestId": "req_84f2",
  "duration": 843,
  "user": { "id": "1842", "plan": "pro" },
  "cart": { "items": 3, "total": 9999, "currency": "usd" },
  "pricing": { "subtotal": 9999, "discount": 0, "final": 9999 },
  "payment": { "provider": "stripe", "chargeId": "ch_xxx", "status": "succeeded" },
  "order": { "id": "ord_yyy", "status": "confirmed" },
  "status": 201
}
```

---

## 3. E-Commerce Checkout (Payment Failure)

```json
{
  "level": "error",
  "msg": "checkout",
  "requestId": "req_84f3",
  "duration": 234,
  "user": { "id": "1843", "plan": "free" },
  "cart": { "items": 1, "total": 2999 },
  "payment": {
    "provider": "stripe",
    "status": "declined",
    "declineCode": "insufficient_funds",
    "isRetryable": true
  },
  "error": {
    "why": "Card declined: insufficient funds",
    "fix": "Try a different payment method",
    "code": "payment_declined"
  },
  "status": 402
}
```

---

## 4. Database-Heavy Read (with timing)

```json
{
  "level": "info",
  "msg": "dashboard.load",
  "requestId": "req_dash01",
  "duration": 1240,
  "user": { "id": "55", "plan": "enterprise" },
  "db": {
    "userQuery": { "durationMs": 12, "rows": 1 },
    "metricsQuery": { "durationMs": 1180, "rows": 5420 },
    "settingsQuery": { "durationMs": 8, "rows": 1 }
  },
  "response": { "metricsCount": 5420, "cached": false },
  "status": 200
}
```

---

## 5. AI Chat Endpoint

```json
{
  "level": "info",
  "msg": "chat.message",
  "requestId": "req_chat01",
  "duration": 4500,
  "user": { "id": "99", "plan": "pro" },
  "ai": {
    "model": "claude-sonnet-4-20250514",
    "provider": "anthropic",
    "inputTokens": 3312,
    "outputTokens": 814,
    "reasoningTokens": 225,
    "toolCalls": ["searchWeb", "queryDB"],
    "steps": 3,
    "msToFirstChunk": 234,
    "tokensPerSecond": 180,
    "estimatedCostUsd": 0.0041
  },
  "status": 200
}
```

---

## 6. Background Job / Queue Worker

```json
{
  "level": "info",
  "msg": "job.process-refund",
  "job": {
    "id": "job_refund_001",
    "name": "process-refund",
    "queue": "payments",
    "attempt": 1,
    "maxAttempts": 3,
    "durationMs": 892
  },
  "trace": { "parentId": "trace_84f2", "parentRequestId": "req_84f2" },
  "refund": {
    "orderId": "ord_yyy",
    "amount": 9999,
    "provider": "stripe",
    "refundId": "re_xxx",
    "status": "succeeded"
  }
}
```

---

## 7. Webhook Receiver

```json
{
  "level": "info",
  "msg": "webhook.stripe",
  "requestId": "req_wh01",
  "duration": 84,
  "webhook": {
    "provider": "stripe",
    "event": "payment_intent.succeeded",
    "eventId": "evt_xxx",
    "signatureValid": true
  },
  "payment": { "intentId": "pi_xxx", "amount": 9999, "currency": "usd" },
  "order": { "id": "ord_yyy", "updatedStatus": "paid" },
  "status": 200
}
```

---

## 8. File Upload

```json
{
  "level": "info",
  "msg": "upload.avatar",
  "requestId": "req_upl01",
  "duration": 2100,
  "user": { "id": "1842" },
  "upload": {
    "filename": "profile.jpg",
    "mimeType": "image/jpeg",
    "sizeBytes": 204800,
    "destination": "r2",
    "key": "avatars/1842/profile.jpg",
    "durationMs": 2050
  },
  "status": 201
}
```

---

## 9. Search Endpoint

```json
{
  "level": "info",
  "msg": "search",
  "requestId": "req_srch01",
  "duration": 320,
  "user": { "id": "77" },
  "search": {
    "query": "typescript logging",
    "filters": { "plan": "pro" },
    "results": 142,
    "page": 1,
    "pageSize": 20,
    "durationMs": 290,
    "engine": "typesense"
  },
  "status": 200
}
```

---

## 10. Rate-Limited Request

```json
{
  "level": "warn",
  "msg": "api.request",
  "requestId": "req_rl01",
  "duration": 2,
  "user": { "id": "404", "plan": "free" },
  "rateLimit": {
    "key": "user:404:api",
    "limit": 100,
    "remaining": 0,
    "resetAt": "2024-01-15T12:00:00Z",
    "isLimited": true
  },
  "error": {
    "why": "Rate limit exceeded",
    "fix": "Retry after 2024-01-15T12:00:00Z or upgrade your plan"
  },
  "status": 429
}
```

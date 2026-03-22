---
name: blyp-runtime-targeting
description: >
  Use this skill when the user is working with Blyp across multiple runtimes — server, browser,
  Cloudflare Workers, Expo/React Native, or edge functions. Also trigger when the user asks
  about runtime-specific Blyp setup, asks why Blyp behaves differently in different environments,
  wants to configure different connectors per runtime, asks about browser ingestion, Expo
  logging, or edge/serverless setup. Trigger whenever multiple runtimes are mentioned, or when
  the user says "it works in server but not in browser" or similar cross-runtime issues. This
  is a Blyp differentiator — use it whenever runtime targeting or multi-environment config appears.
---

# Blyp Runtime Targeting

Blyp is designed to work identically across every runtime where TypeScript runs: Node.js
servers, Cloudflare Workers, browser clients, and React Native / Expo apps. Each runtime
has different constraints — this skill covers the right setup, common pitfalls, and
runtime-specific patterns.

## Runtime Overview

| Runtime           | Key Constraint                              | Reference                          |
|-------------------|---------------------------------------------|------------------------------------|
| Node.js / Bun     | Standard — no special setup                 | `references/runtime-node.md`       |
| Browser           | Can't write to filesystem; needs proxy      | `references/runtime-browser.md`    |
| Cloudflare Workers| No async after response without waitUntil   | `references/runtime-edge.md`       |
| Expo / React Native| No Node APIs; bundle size matters          | `references/runtime-expo.md`       |
| Vercel Edge       | Same as CF Workers, short-lived             | `references/runtime-edge.md`       |

Read the relevant runtime reference file for detailed setup. The rest of this SKILL.md
covers cross-runtime patterns.

## Detecting the Current Runtime

Blyp exposes `blyp.runtime` for conditional logic:

```ts
import { blyp } from '@blyp/core'

console.log(blyp.runtime)
// 'node' | 'browser' | 'edge' | 'expo'
```

Use this for conditional behavior, but prefer the per-runtime config pattern below.

## Per-Runtime Connector Config

Send different events to different destinations based on runtime:

```ts
import { blyp } from '@blyp/core'
import { createConnector as betterStack } from '@blyp/betterstack'
import { createConnector as posthog } from '@blyp/posthog'
import { createConnector as sentry } from '@blyp/sentry'

// Server: all events → Better Stack + errors → Sentry
blyp.use(betterStack(), { runtime: 'node' })
blyp.use(sentry(), { runtime: 'node', minLevel: 'error' })

// Browser: user events → PostHog only
blyp.use(posthog(), { runtime: 'browser' })

// Edge: errors only → Sentry (minimize latency overhead)
blyp.use(sentry(), { runtime: 'edge', minLevel: 'error' })
```

## Shared vs Runtime-Specific Init

In a Next.js or SvelteKit monorepo, create a central `lib/blyp.ts` that handles all runtimes:

```ts
// lib/blyp.ts
import { blyp } from '@blyp/core'
import { createConnector as betterStack } from '@blyp/betterstack'
import { createConnector as posthog } from '@blyp/posthog'

// This module is imported by server, edge, and client code
// Blyp detects the runtime automatically

if (typeof window === 'undefined') {
  // Server / edge — not in browser bundle
  blyp.use(betterStack())
} else {
  // Browser — lightweight
  blyp.use(posthog())
}

export { blyp }
```

Or use the cleaner runtime targeting API (no `typeof window` checks):

```ts
blyp.use(betterStack(), { runtime: ['node', 'edge'] })
blyp.use(posthog(), { runtime: 'browser' })
```

## Environment Variable Management

Each runtime may have different env access:

| Runtime       | Env access pattern                              |
|---------------|------------------------------------------------|
| Node.js / Bun | `process.env.MY_VAR`                           |
| Browser       | `import.meta.env.VITE_MY_VAR` (public only)    |
| Next.js       | `process.env.NEXT_PUBLIC_MY_VAR` (browser)     |
| CF Workers    | `env.MY_VAR` (passed to handler, not global)   |
| Expo          | `Constants.expoConfig.extra.MY_VAR`            |

**Never expose secret keys to browser bundles.** For browser logging, use a proxy endpoint
that adds the auth token server-side. See `references/runtime-browser.md` for the ingestion
proxy pattern.

## Cross-Runtime Structured Logging

`createStructuredLog()` works identically on all runtimes. The difference is where the
emit block ends up:

- **Server/edge**: sent directly to connector
- **Browser**: sent to your ingestion proxy, which forwards to connector
- **Expo**: batched and sent when network is available

```ts
// This code works on all runtimes unchanged
import { createStructuredLog } from '@blyp/core'

const log = createStructuredLog()
log.set({ user: { id: userId } })
// ... handler logic ...
log.emit('my-event')
```

## Common Cross-Runtime Issues

### "Logs work in dev, not in production"
Production often means edge/serverless. The most common cause is forgetting to flush before
the runtime exits. Add `await blyp.flush()` or `ctx.waitUntil(blyp.flush())` at the end of
edge handlers.

### "Browser events aren't appearing in my log tool"
Browser can't send directly to most log backends (CORS, auth). Set up the ingestion proxy
endpoint — see `references/runtime-browser.md`.

### "My bundle size increased significantly after adding Blyp"
Tree-shake: import only what you need. Don't import server-side connectors in browser code.
Use the `{ runtime }` targeting to ensure connectors are only bundled for their target runtime.

### "Expo app logs are lost when the app goes to background"
The Expo runtime reference covers persistence strategies — SQLite-backed queue that flushes
when the app comes to foreground.

## Reference Files

Read the runtime-specific reference for detailed setup:
- `references/runtime-node.md` — Node.js and Bun setup, clustering, PM2
- `references/runtime-browser.md` — Browser setup, ingestion proxy, CORS, batching
- `references/runtime-edge.md` — Cloudflare Workers, Vercel Edge, Deno Deploy
- `references/runtime-expo.md` — Expo/React Native, offline queuing, background flush

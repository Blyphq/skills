# Blyp Skills

Blyp Skills are specialized instruction sets that help users with specific tasks when working with Blyp, a structured logging library.

## Available Skills

Docs-aligned presets mirror the installable skills published on `blyp.dev/docs/skills`.

### Specific Installable Presets

- **core** — Baseline Blyp integration: install `@blyp/core`, choose runtime exports, configure `blyp.config.*`, and align `/inngest` ingestion
- **client-expo** — Enable browser and Expo logging with `@blyp/core/client` and `@blyp/core/expo`
- **nextjs** — Add Blyp to Next.js App Router with `@blyp/core/nextjs`, `withLogger(...)`, and `clientLogHandler`
- **express** — Add Blyp middleware and error logging to Express with `@blyp/core/express`
- **hono** — Run Blyp in Hono with `@blyp/core/hono`, `context.get("blypLog")`, and automatic client ingestion interception
- **elysia** — Add Blyp to Elysia with `@blyp/core/elysia` and `ctx.log`
- **workers** — Use Blyp in Cloudflare Workers with `@blyp/core/workers`
- **betterstack** — Configure the Better Stack connector with `connectors.betterstack`
- **posthog** — Configure the PostHog connector with `connectors.posthog`
- **sentry** — Configure the Sentry connector with `connectors.sentry`
- **otlp** — Configure named OTLP connectors with `connectors.otlp`

### Broad Guidance Skills

- **migration** — Migrate from existing loggers (pino, winston, consola, morgan) to Blyp
- **connector-setup** — Configure Blyp connectors for log destinations (Sentry, PostHog, Better Stack, OTLP)
- **structured-log-design** — Design and implement structured log schemas with Blyp
- **trace-annotation** — Add tracing and annotation to logs
- **runtime-targeting** — Target specific runtimes (Node.js, browser, edge, Expo)
- **studio-debugger** — Use Blyp Studio for debugging and log visualization

## Installation

Install skills using the Blyp CLI:

```bash
@blyp/cli skills install
```

This will prompt you to select which skills to install.

## Usage

Once installed, the skills will automatically activate when you ask questions or work on tasks matching their description. Each skill contains detailed guidance, code examples, and reference documentation for its specific domain.

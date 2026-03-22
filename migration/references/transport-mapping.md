# Transport → Connector Mapping

Complete mapping from legacy logger transports and destinations to Blyp connectors.

## Better Stack / Logtail

| Old Package                     | Blyp Connector         |
|---------------------------------|------------------------|
| `pino-logtail`                  | `@blyp/betterstack`   |
| `winston-logtail`               | `@blyp/betterstack`   |
| `@logtail/node`                 | `@blyp/betterstack`   |
| `@logtail/browser`              | `@blyp/betterstack`   |
| Direct HTTP to `in.logs.betterstack.com` | `@blyp/betterstack` |

## Sentry

| Old Package                     | Blyp Connector    |
|---------------------------------|-------------------|
| `@sentry/node`                  | `@blyp/sentry`   |
| `@sentry/browser`               | `@blyp/sentry`   |
| `@sentry/winston-transport`     | `@blyp/sentry`   |
| `@sentry/pino-transport`        | `@blyp/sentry`   |

## PostHog

| Old Package                     | Blyp Connector     |
|---------------------------------|--------------------|
| `posthog-node`                  | `@blyp/posthog`   |
| `posthog-js`                    | `@blyp/posthog`   |
| Manual PostHog HTTP API         | `@blyp/posthog`   |

## Datadog

| Old Package                     | Blyp Connector                        |
|---------------------------------|---------------------------------------|
| `pino-datadog-transport`        | `@blyp/otlp` with Datadog OTLP endpoint |
| `winston-datadog`               | `@blyp/otlp` with Datadog OTLP endpoint |
| `dd-trace`                      | `@blyp/otlp` (traces) + `@blyp/sentry` (errors) |
| Datadog Agent HTTP intake       | `@blyp/otlp` |

## Grafana / Loki

| Old Package                     | Blyp Connector                          |
|---------------------------------|-----------------------------------------|
| `winston-loki`                  | `@blyp/otlp` with Grafana Cloud OTLP   |
| `pino-loki`                     | `@blyp/otlp` with Grafana Cloud OTLP   |
| Direct Loki push API            | `@blyp/otlp` with Grafana Cloud OTLP   |

## Honeycomb

| Old Package                     | Blyp Connector                    |
|---------------------------------|-----------------------------------|
| `@honeycombio/opentelemetry-node`| `@blyp/otlp` with Honeycomb endpoint |
| Direct Honeycomb Events API     | `@blyp/otlp` with Honeycomb endpoint |

## Axiom

| Old Package                     | Blyp Connector                  |
|---------------------------------|---------------------------------|
| `@axiomhq/pino`                 | `@blyp/otlp` (Axiom OTLP endpoint) |
| `@axiomhq/winston`              | `@blyp/otlp`                   |
| Direct Axiom ingest API         | `@blyp/otlp`                   |

## New Relic

| Old Package                     | Blyp Connector  |
|---------------------------------|-----------------|
| `@newrelic/winston-enricher`    | `@blyp/otlp`   |
| `newrelic` agent                | `@blyp/otlp`   |

## File / Stdout (local only)

| Old Pattern                     | Blyp Equivalent                          |
|---------------------------------|------------------------------------------|
| `winston.transports.File`       | Blyp file drain (for agent NDJSON access)|
| `pino/file`                     | Blyp file drain                          |
| `console.log` (stdout)          | Built-in (Blyp logs to stdout by default)|
| Custom stream                   | Custom connector                          |

## Custom / Unknown Transport

If the old transport doesn't appear here, write a custom Blyp connector:

```ts
import { createCustomConnector } from '@blyp/core'

const myConnector = createCustomConnector({
  async send(events) {
    await fetch('https://my-custom-endpoint.com/ingest', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(events),
    })
  },
})

blyp.use(myConnector)
```

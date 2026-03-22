# OTLP Connector

The OTLP connector sends logs to any OpenTelemetry-compatible backend: Datadog, Grafana Cloud,
Honeycomb, New Relic, Jaeger, and more. Use this when the team already has an OTLP target.

## Installation

```bash
bun add @blyp/otlp
```

## Environment Variables

```env
OTLP_ENDPOINT=https://your-otlp-endpoint/v1/logs   # required
OTLP_HEADERS=Authorization=Bearer your-token        # optional, comma-separated key=value
```

## Basic Setup

```ts
import { blyp } from '@blyp/core'
import { createConnector } from '@blyp/otlp'

blyp.use(createConnector())
```

## Per-Platform Config

### Datadog

```ts
blyp.use(createConnector({
  endpoint: 'https://http-intake.logs.datadoghq.com/api/v2/logs',
  headers: {
    'DD-API-KEY': process.env.DD_API_KEY,
  },
  meta: {
    service: 'my-service',
    env: process.env.NODE_ENV,
  },
}))
```

### Grafana Cloud (Loki)

```ts
blyp.use(createConnector({
  endpoint: process.env.GRAFANA_OTLP_ENDPOINT, // from Grafana Cloud → OTLP config
  headers: {
    Authorization: `Basic ${Buffer.from(
      `${process.env.GRAFANA_INSTANCE_ID}:${process.env.GRAFANA_API_KEY}`
    ).toString('base64')}`,
  },
}))
```

### Honeycomb

```ts
blyp.use(createConnector({
  endpoint: 'https://api.honeycomb.io/v1/logs',
  headers: {
    'X-Honeycomb-Team': process.env.HONEYCOMB_API_KEY,
    'X-Honeycomb-Dataset': process.env.HONEYCOMB_DATASET,
  },
}))
```

## Runtime Support

| Runtime   | Supported |
|-----------|-----------|
| Server    | ✅        |
| Edge      | ✅ (with `waitUntil` flush) |
| Browser   | ⚠️ CORS headers required on OTLP endpoint |
| Expo      | ✅        |

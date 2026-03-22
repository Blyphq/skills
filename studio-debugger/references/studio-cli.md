# Studio CLI Reference

## Launch Studio

```bash
# Launch for current directory
bunx @blyp/cli studio

# Launch on a custom port
bunx @blyp/cli studio --port 3004

# Launch for a specific project path
bunx @blyp/cli studio --cwd /path/to/project
```

Studio opens at `http://localhost:3003` (or the specified port).

## Studio Interface

### Timeline View
The main view showing log events in chronological order with `+Nms` offsets. Each event
shows its type (plain / http / struct / error) and payload.

### Trace Grouping
Events are grouped by `requestId` / `traceId`. Click a trace header to expand all events
in that trace and see the emit block.

### Sidebar Filters
- Filter by log level (info / warn / error)
- Filter by runtime (server / browser / edge)
- Filter by service name
- Filter by trace ID or request ID
- Full-text search across all event fields

### Emit Block Viewer
Click any trace to see the accumulated emit block — the structured JSON snapshot of all
`.set()` calls. This is the canonical view of "what happened" in a request.

## Keyboard Shortcuts

| Key         | Action                        |
|-------------|-------------------------------|
| `F`         | Focus filter / search         |
| `C`         | Clear all events              |
| `P`         | Pause live stream             |
| `E`         | Export current view as NDJSON |
| `↑` / `↓`  | Navigate events               |
| `Enter`     | Expand selected trace         |
| `Esc`       | Close trace detail / clear filter |

## Exporting Events

```bash
# Export all events from current session to NDJSON
bunx @blyp/cli studio export --output ./logs/session.ndjson

# Export only errors
bunx @blyp/cli studio export --level error --output ./logs/errors.ndjson
```

## Studio CLI Flags

| Flag              | Default         | Description                              |
|-------------------|-----------------|------------------------------------------|
| `--port`          | `3003`          | Port to run Studio on                    |
| `--cwd`           | `process.cwd()` | Project directory to watch               |
| `--no-open`       | false           | Don't auto-open browser                  |
| `--level`         | `debug`         | Minimum log level to show in Studio      |
| `--filter`        | none            | JQ-style filter expression               |

## Adding Studio to package.json

```json
{
  "scripts": {
    "dev": "bun run --watch src/index.ts",
    "studio": "bunx @blyp/cli studio",
    "dev:full": "concurrently \"bun run dev\" \"bun run studio\""
  }
}
```

## Troubleshooting Studio

**Studio shows "No events yet"**
- Is the app running? Studio only shows live events.
- Is `@blyp/core` imported and initialized?
- Is there at least one `blyp.*` call in the running code?
- Check that Studio's `--cwd` matches the app's working directory.

**Studio shows events but they're all "plain" type**
- The app is using `blyp.info()` (plain API) instead of `createStructuredLog()`.
- See the Structured Log Design skill.

**Studio port already in use**
```bash
bunx @blyp/cli studio --port 3004
```

**Studio isn't grouping events into traces**
- Events need a shared `requestId` field to be grouped as a trace.
- Ensure `blyp.http()` middleware is registered — it auto-injects `requestId`.

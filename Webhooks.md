# Webhooks

Knightwatch can POST process and system events to one or more HTTP endpoints. Useful for integrating with external orchestration, alerting, or logging pipelines.

## Usage

Enable webhooks with `--with-webhook` and provide one or more targets via `--webhook`:

```bash
knightwatch --pid <PID> --with-webhook --webhook https://example.com/hook --webhook https://other.com/hook
```

Webhook URLs can also be stored in persistent config and are merged with any `--webhook` flags at runtime (deduplicated). See [Persistent Configuration](Persistent-Configuration).

### Including Tick Events

Tick events are excluded from webhook delivery by default. Append `?webhook_events=tick` to a webhook URL to also receive them:

```bash
knightwatch --pid <PID> --with-webhook --webhook "https://example.com/hook?webhook_events=tick"
```

## Payload Format

```json
{
  "version": "1.0.0",
  "event": "process.children_exited",
  "timestamp": "2025-01-01T00:00:00Z",
  "data": {
    "pids": [5678, 5679]
  }
}
```

Failed deliveries are retried up to 3 times with exponential backoff.

## Events

Webhooks deliver the same set of events, with the same payload shapes, as the [SSE streams](API-Reference#sse-streams) on the API. See [Events](Events) for the full list of process, system resources, Docker, and systemd events, along with their `data` fields.
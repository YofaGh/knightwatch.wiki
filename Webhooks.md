# Webhooks

Knightwatch can POST every event to one or more HTTP endpoints — for alerting, logging pipelines, or your own automation.

## Turning them on

Pass one or more URLs:

```bash
knightwatch --pid <PID> --webhook https://example.com/hook --webhook https://other.com/hook
```

Or store URLs once and start with `--with-webhook`:

```bash
knightwatch config set webhook-urls --add https://example.com/hook
knightwatch --pid <PID> --with-webhook
```

Stored URLs and `--webhook` URLs are merged without duplicates. See [Configuration](Configuration#stored-settings).

## Delivery

Each event is sent as a `POST` with a JSON body — the [event payload](Events#payload):

```json
{
  "version": "1.0.25",
  "event": "process.children_exited",
  "timestamp": "2025-01-01T00:00:00Z",
  "data": { "pid": 1234, "children": [5678, 5679] }
}
```

Any `2xx` answer counts as delivered. Otherwise Knightwatch tries again after 2 seconds, then after 4 seconds — 3 attempts in all — and then drops the event. Each URL is delivered to independently.

## Tick events

[Tick events](Events#tick-events) are left out by default. Add `webhook_events=tick` to a URL's query to receive them; Knightwatch removes that parameter before posting:

```bash
knightwatch --webhook "https://example.com/hook?webhook_events=tick"
```

## Which events

All of them, from every monitor that is on. See [Events](Events) for the list and their `data` fields.

> Webhook URLs often carry a secret (Slack and Discord incoming-webhook URLs do). `config get webhook-urls` prints them, and a failed delivery logs the URL it failed on.

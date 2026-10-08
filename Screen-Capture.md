# Screen Capture

> **Requires the `screenshot` build feature.** Without it, screen capture is compiled out and the endpoints return nothing.

Screen capture is on by default. Knightwatch periodically captures every connected monitor as a PNG and keeps the most recent capture of each in memory. Pass `--blind` to disable it entirely.

```bash
knightwatch --pid <PID>            # screen capture enabled
knightwatch --pid <PID> --blind    # screen capture disabled
```

Captures are taken every 5 seconds by default. Only the latest capture per monitor is kept, and older ones are discarded.

---

## Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /api/screenshot` | Latest screenshot of every monitor |
| `GET /api/screen/poll/status` | Returns the capture interval and whether polling is paused |

### Screenshot Response

```http
GET /api/screenshot
```

```json
{
  "count": 1,
  "screens": [
    {
      "data": "<base64 image data>",
      "mime": "image/png",
      "monitor_name": "DP-1",
      "monitor_id": 1,
      "width": 1920,
      "height": 1080,
      "timestamp": "2025-01-01T00:00:00Z"
    }
  ]
}
```

Returns `500` with `No screens found` if no screenshots are available. This happens when capture is disabled with `--blind`, when the build lacks the `screenshot` feature, or when no monitor could be captured. `GET /api/screen/poll/status` returns `404` with `Screen capture is not running` if capture was never started.

---

## Screen Commands

When the server is started with `--allow-screen-commands`, the following write endpoints become available. These control the capture loop only; they don't touch any other process.

> **Authentication required.** All screen command endpoints always require authentication, regardless of whether `--enable-auth` is set.

```bash
knightwatch --pid <PID> --allow-screen-commands
```

### Command Endpoints

| Endpoint | Description |
| --- | --- |
| `POST /api/screen/poll/pause` | Pause the capture loop |
| `POST /api/screen/poll/resume` | Resume the capture loop |
| `POST /api/screen/poll/interval` | Change the capture interval |

### Controlling the Capture Loop

Pause capturing (the last screenshots stay available, and queries and commands still work):

```http
POST /api/screen/poll/pause
```

Resume at the current interval:

```http
POST /api/screen/poll/resume
```

Change the capture interval (takes effect immediately):

```http
POST /api/screen/poll/interval
Content-Type: application/json

{ "interval_ms": 2000 }
```

---

## Events

| Event | Description | Key `data` fields |
| --- | --- | --- |
| `screen.command_executed` | A poll-control command was run | `user`, `action`, `action_detail`, `success`, `error` |

`action` is one of `set_poll_interval`, `pause_poll`, or `resume_poll`. `action_detail` carries the full parameters (e.g. the new interval). `error` is `null` when `success` is `true`. Only emitted when started with `--allow-screen-commands`.

Screen capture emits no events for the captures themselves, so there is no per-tick webhook.

---

## Telegram Commands

When `--allow-screen-commands` is enabled, the Telegram bot also supports poll control for the capture loop. Authentication is always required for these commands, even via Telegram.
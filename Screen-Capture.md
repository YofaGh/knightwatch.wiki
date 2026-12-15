# Screen Capture

Knightwatch captures every connected monitor as a PNG and keeps only the latest capture of each, in memory.

Screen capture is **on by default**. Turn it off with `--blind`:

```bash
knightwatch --pid <PID>            # screen capture on
knightwatch --pid <PID> --blind    # screen capture off
```

| | |
| --- | --- |
| Default interval | 5 seconds |
| Kept | The latest capture per monitor |
| Build | Needs the `screenshot` feature. The [headless Linux build](https://github.com/YofaGh/knightwatch#linux-servers-headless) leaves it out, and has no `--blind` or `--allow-screen-commands` flags |

Some platforms need a permission before capture works (for example, Screen Recording on macOS). If no monitor can be captured, `GET /api/screenshot` answers `500 No screens found`.

## Reading screenshots

| Endpoint | Returns |
| --- | --- |
| [`GET /api/screenshot`](API-Reference#screen-capture) | The latest capture of every monitor, base64-encoded |
| [`GET /api/screen/poll/status`](API-Reference#poll-control) | The capture interval and whether capture is paused |

The [dashboard](Dashboard) and [TUI](Knightwatch-tui) show captures on their **Screens** page. `kwctl screenshot` saves them as files. The bots send them with `/screenshot` (Telegram) or `/kw screenshot` (Slack).

## Commands

Start the server with `--allow-screen-commands` to pace the capture loop. Commands always need a [login](Authentication).

| Command | Endpoint |
| --- | --- |
| Pause capturing (the last captures stay available) | `POST /api/screen/poll/pause` |
| Resume capturing | `POST /api/screen/poll/resume` |
| Change the interval | `POST /api/screen/poll/interval` |

## Events

Captures themselves emit no events. Commands emit `screen.command_executed`. See [Events](Events#screen-capture).

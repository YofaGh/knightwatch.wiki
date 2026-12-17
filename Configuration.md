# Configuration

Knightwatch is configured in three places:

1. **Flags** on the command line — what runs, where it listens, what is allowed.
2. **Stored settings** (`knightwatch config …`) — bot tokens, webhook URLs and the update check, kept between runs.
3. **Users** (`knightwatch users …`) — who can log in. See [Authentication](Authentication).

## Server flags

```bash
knightwatch [FLAGS]
knightwatch config <set|get> <FIELD> …
knightwatch users <add|remove|list|clear|token> …
```

### Network

| Flag | Default | Description |
| --- | --- | --- |
| `--host <HOST>` | `127.0.0.1` | API and dashboard address. Use `0.0.0.0` to listen on every interface |
| `--port <PORT>`, `-p` | `8083` | API and dashboard port |
| `--no-api` | off | Don't start the HTTP API (sockets and bots still work) |
| `--no-dashboard` | off | Serve the API without the web dashboard |
| `--tcp-socket` | off | Start the [TCP socket](Socket) server |
| `--tcp-host <HOST>` | `127.0.0.1` | TCP socket address |
| `--tcp-port <PORT>` | `8084` | TCP socket port |
| `--ws-socket` | off | Start the [WebSocket](Socket) server |
| `--ws-host <HOST>` | `127.0.0.1` | WebSocket address |
| `--ws-port <PORT>` | `8085` | WebSocket port |

> **Exposing Knightwatch:** everything listens on localhost by default. Before you bind to `0.0.0.0`, add a user and pass `--enable-auth`. Traffic is not encrypted, so put it behind a TLS proxy or VPN on untrusted networks.

### Monitors

| Flag | Default | Description |
| --- | --- | --- |
| `--blind` | off | Turn off [screen capture](Screen-Capture) (only in builds with screen capture) |
| `--pid <PID>` | — | Track a [process tree](Process-Tracker). Repeat for more |
| `--top-processes` | off | Track the busiest processes |
| `--limit-processes <N>` | `5` | How many top processes to track |
| `--system-resources` | off | Start the [system resources](System-Resources-Monitor) monitor |
| `--systemd` | off | Start the [systemd](Systemd-Monitor) monitor (flag exists on Linux only) |
| `--docker` | off | Start the [Docker](Docker-Tracker) tracker |

### Commands

Each flag turns on the commands for one monitor. Commands **always** need a login, with or without `--enable-auth`.

| Flag | Allows | Needs |
| --- | --- | --- |
| `--allow-process-commands` | Kill, signal, track, untrack, poll control | — (starts the process tracker itself) |
| `--allow-screen-commands` | Poll control | screen capture on (not `--blind`) |
| `--allow-system-resources-commands` | Thresholds, refresh mask, poll control | `--system-resources` |
| `--allow-systemd-commands` | Start, stop, restart, reload units, poll control | `--systemd` |
| `--allow-docker-commands` | Stop, kill, start, restart, pause, unpause, poll control | `--docker` |
| `--enable-shutdown` | Shutting the server down remotely | — |

A command flag whose monitor is off does nothing; the server logs a warning at startup.

### Authentication

| Flag | Default | Description |
| --- | --- | --- |
| `--enable-auth` | off | Require a login for reads too: snapshots, history, events and bot menus |
| `--session-idle-timeout-mins <N>` | `30` | Log a session out after this many idle minutes. `0` turns it off |
| `--session-ttl-hours <N>` | `12` | Log a session out this many hours after login, active or not. `0` turns it off |

### Bots and webhooks

| Flag | Default | Description |
| --- | --- | --- |
| `--telegram` | off | Start the [Telegram bot](Telegram-Bot) |
| `--slack` | off | Start the [Slack bot](Slack-Bot) |
| `--webhook <URL>` | — | Send events to this [webhook](Webhooks) URL. Repeat for more |
| `--with-webhook` | off | Start webhooks using only the stored URLs |

### Logging

Set `RUST_LOG` to change verbosity:

```bash
RUST_LOG=debug knightwatch --pid <PID>
```

## Stored settings

`knightwatch config` saves settings to `config.json` so you don't pass secrets on every run.

| Field | Used by |
| --- | --- |
| `telegram-token` | [Telegram bot](Telegram-Bot) |
| `slack-bot-token` | [Slack bot](Slack-Bot) (`xoxb-…`) |
| `slack-app-token` | [Slack bot](Slack-Bot) (`xapp-…`) |
| `webhook-urls` | [Webhooks](Webhooks) |
| `update-check` | [Updating](#updating) |

**Tokens** (`telegram-token`, `slack-bot-token`, `slack-app-token`):

```bash
knightwatch config set telegram-token <TOKEN>    # save
knightwatch config set telegram-token --clear    # remove
knightwatch config get telegram-token            # show
```

**Webhook URLs**:

```bash
knightwatch config set webhook-urls --add https://example.com/hook --add https://other.com/hook
knightwatch config set webhook-urls --remove https://example.com/hook
knightwatch config set webhook-urls --clear
knightwatch config get webhook-urls
```

Invalid URLs are refused when added. Stored URLs are merged with any `--webhook` flags at startup, without duplicates.

**Update check** (on unless turned off):

```bash
knightwatch config set update-check false
knightwatch config get update-check
```

> `config get` prints tokens in plain text. Don't run it where others can see your screen or logs.

## Updating

```bash
knightwatch update
```

Downloads the latest release, checks it against the release's `.sha256`, and replaces the binary. On Linux, `kw-systemd-helper` is replaced too when it sits next to `knightwatch`. The new version runs after you restart knightwatch (or its service). If knightwatch is installed somewhere you can't write, the error says so; run it with `sudo`. Homebrew installs are refused with a hint to run `brew upgrade YofaGh/tap/knightwatch` instead.

The same update can be started from the [dashboard](Dashboard#updates) by a signed-in user, which needs the server started with `--enable-auth` (or a command flag) so there is a login.

While the server runs it checks GitHub once a day and, when a newer release is out, logs one line saying so. It never installs on its own. Turn the check off with `knightwatch config set update-check false` or from the dashboard's Settings page; a change from the dashboard takes effect at once. See [`/api/update`](API-Reference#updates).

## File locations

Knightwatch keeps its files in your OS's standard per-user directories:

| File | Linux | macOS | Windows |
| --- | --- | --- | --- |
| `config.json` | `~/.config/knightwatch/` | `~/Library/Application Support/com.knightwatch/` | `%APPDATA%\knightwatch\config\` |
| `users.json` | `~/.local/share/knightwatch/` | `~/Library/Application Support/com.knightwatch/` | `%LOCALAPPDATA%\knightwatch\data\` |
| Event history (`logs/`) | `~/.local/share/knightwatch/logs/` | `~/Library/Application Support/com.knightwatch/logs/` | `%LOCALAPPDATA%\knightwatch\data\logs\` |

`users.json` is watched while the server runs: adding or removing a user takes effect within a couple of seconds, without a restart.

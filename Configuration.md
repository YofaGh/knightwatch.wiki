# Configuration

Knightwatch is configured in four places:

1. **Flags** on the command line — what runs, where it listens, what is allowed.
2. **[Config file](#config-file)** (`config.toml`) — the same settings as the flags, plus the update check, so you don't type them on every run.
3. **[Secrets](#secrets)** (`knightwatch config …`) — bot tokens and webhook URLs, kept in `secrets.json`.
4. **Users** (`knightwatch users …`) — who can log in. See [Authentication](Authentication).

## Server flags

```bash
knightwatch [--config <PATH>] [FLAGS]
knightwatch config <set|get> <FIELD> …
knightwatch users <add|remove|list|clear|token> …
```

`--config <PATH>` reads the [config file](#config-file) from `PATH` instead of the config directory; the file must exist.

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

> **Exposing Knightwatch:** everything listens on localhost by default. Before you bind to `0.0.0.0`, add a user and pass `--enable-auth`. Traffic is not encrypted, so put it behind a [TLS proxy](Reverse-Proxy) or VPN on untrusted networks.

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

## Config file

Every setting a flag sets can live in `config.toml` instead, along with a few that have no flag. The server reads it from the config directory (see [File locations](#file-locations)), or from `--config <PATH>`. With no file, the defaults apply, exactly as with no flags.

```toml
update_check = true

[api]
host = "0.0.0.0"
port = 8083
enable_auth = true

[trackers]
pids = [1234, 5678]
system_resources = true
docker = true

[commands]
docker = true

[sockets.tcp]
enabled = true
```

A commented copy listing every key and its default is [`config.example.toml`](https://github.com/YofaGh/knightwatch/blob/master/crates/knightwatch/config.example.toml). It's also in the release archives; copy it to `config.toml` and uncomment what you change.

- **Flags win.** A flag you type overrides the file; anything you leave off the command line comes from the file, then the default. Switches only turn things on (or off, for `--no-api`, `--no-dashboard` and `--blind`): `--no-api` can't be undone by the file, and a file `enabled = true` can't be undone by a flag.
- **Typos stop the server.** An unknown key, a wrong type or broken TOML is an error naming the file, line and key, so nothing is silently ignored. Only `knightwatch update`, `config` and `users` fall back to the defaults (with a warning) so a broken file can't block them.
- **Feature keys are accepted everywhere.** `screen_capture` and `commands.screen` on a build without screen capture, and `systemd` keys off Linux, parse fine and are treated as off.
- **The server only edits `update_check`.** `knightwatch config set update-check` and the dashboard change that one line and keep your comments and everything else. If the file is read-only (a read-only Docker mount, say) they fail with a message to edit it by hand.

| Key | Flag |
| --- | --- |
| `update_check` | `config set update-check` |
| `api.enabled` | `--no-api` (sets it to `false`) |
| `api.host`, `api.port` | `--host`, `--port` |
| `api.enable_auth` | `--enable-auth` |
| `api.trusted_proxies` | none; see [Reverse Proxy](Reverse-Proxy#trusted-proxies) |
| `api.enable_shutdown` | `--enable-shutdown` |
| `api.dashboard` | `--no-dashboard` (sets it to `false`) |
| `api.session_idle_timeout_mins` | `--session-idle-timeout-mins` |
| `api.session_ttl_hours` | `--session-ttl-hours` |
| `trackers.pids` | `--pid` |
| `trackers.system_resources` | `--system-resources` |
| `trackers.top_processes`, `trackers.limit_processes` | `--top-processes`, `--limit-processes` |
| `trackers.systemd` | `--systemd` |
| `trackers.docker` | `--docker` |
| `trackers.screen_capture` | `--blind` (sets it to `false`) |
| `commands.process`, `commands.screen`, `commands.system_resources`, `commands.systemd`, `commands.docker` | `--allow-<name>-commands` |
| `sockets.tcp.enabled`, `.host`, `.port` | `--tcp-socket`, `--tcp-host`, `--tcp-port` |
| `sockets.ws.enabled`, `.host`, `.port` | `--ws-socket`, `--ws-host`, `--ws-port` |
| `bots.telegram`, `bots.slack` | `--telegram`, `--slack` |
| `webhooks.enabled` | `--with-webhook` (or any `--webhook`) |

`--webhook <URL>` stays a flag only; stored URLs are [secrets](#secrets).

## Secrets

`knightwatch config` saves bot tokens and webhook URLs to `secrets.json`, readable only by you on Linux and macOS, so you don't pass them on every run and they stay out of `config.toml`.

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

**Update check** (on unless turned off). This one is saved to `update_check` in [`config.toml`](#config-file), not to `secrets.json`:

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

The [Docker image](Docker-Image#updating) has the updater turned off: `knightwatch update`, `config set update-check` and the dashboard refuse with "running in a container: pull a new image instead". Update it with `docker compose pull && docker compose up -d`.

## File locations

Knightwatch keeps its files in your OS's standard per-user directories:

| File | Linux | macOS | Windows |
| --- | --- | --- | --- |
| `config.toml` | `~/.config/knightwatch/` | `~/Library/Application Support/com.knightwatch/` | `%APPDATA%\knightwatch\config\` |
| `secrets.json` | `~/.config/knightwatch/` | `~/Library/Application Support/com.knightwatch/` | `%APPDATA%\knightwatch\config\` |
| `users.json` | `~/.local/share/knightwatch/` | `~/Library/Application Support/com.knightwatch/` | `%LOCALAPPDATA%\knightwatch\data\` |
| Event history (`logs/`) | `~/.local/share/knightwatch/logs/` | `~/Library/Application Support/com.knightwatch/logs/` | `%LOCALAPPDATA%\knightwatch\data\logs\` |

On Linux, `~/.config` is `$XDG_CONFIG_HOME` when that is set.

In the [Docker image](Docker-Image), `config.toml` and `secrets.json` are in `/etc/knightwatch`, and `users.json` and `logs/` in `/var/lib/knightwatch`. The compose file mounts those as `./config` and `./data`.

**Upgrading from `config.json`:** older versions kept everything in `config.json`. On first start the server moves its tokens and webhook URLs to `secrets.json` and, if the update check was off, writes `update_check = false` to `config.toml`, then deletes `config.json`. If that fails, `config.json` stays, its tokens are still used for that run, and the move is tried again next start. If `secrets.json` already exists, `config.json` is left alone with a warning.

`users.json` is watched while the server runs: adding or removing a user takes effect within a couple of seconds, without a restart.

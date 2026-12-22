# Knightwatch Wiki

Knightwatch is a lightweight, real-time monitor for a local or remote machine. One Rust server collects the data; you read it and act on it through a web dashboard, terminal clients, an HTTP API, sockets, webhooks, and Telegram or Slack.

New here? Install it from the [README](https://github.com/YofaGh/knightwatch#installation), then read [Configuration](Configuration).

## How it fits together

```
 Monitors     Screen Capture · Process Tracker · System Resources · Systemd · Docker
                                     │
                         snapshots (query) + events (push)
                                     │
 Ways out     REST API · SSE · TCP/WebSocket · Webhooks · Telegram · Slack · History log
                                     │
 Clients            Dashboard  ·  kwtui (TUI)  ·  kwctl (CLI)  ·  your own code
```

- Every monitor is off until you turn it on. Screen capture is the exception: it runs unless you pass `--blind`.
- Each monitor keeps a **snapshot** of its current state, which you query, and emits **events** when something changes, which are pushed to you. One [event catalogue](Events) is shared by every way out.
- Commands that change anything (kill a process, restart a container, …) are off until you allow them, and always need a login. See [Authentication](Authentication).

## Pages

### Getting started
| Page | What's in it |
| --- | --- |
| [Configuration](Configuration) | Every server flag, the config file, secrets, and where files live |
| [Docker Image](Docker-Image) | Running the server in Docker to monitor a Linux host |
| [Authentication](Authentication) | Users, logins, sessions, link tokens, and what needs a login |
| [Reverse Proxy (HTTPS)](Reverse-Proxy) | Putting the server behind nginx or Caddy |

### Monitors
| Page | What's in it |
| --- | --- |
| [Screen Capture](Screen-Capture) | Screenshots of every monitor, and pacing the capture loop |
| [Process Tracker](Process-Tracker) | Root processes and their child trees, top processes, signals and kills |
| [System Resources](System-Resources-Monitor) | CPU, memory, disks, networks, GPUs, battery, thermals, health and alarms |
| [Systemd](Systemd-Monitor) | Unit states and unit control (Linux only) |
| [Docker](Docker-Tracker) | Containers, their health and resource use, and container control |

### Interfaces
| Page | What's in it |
| --- | --- |
| [API Reference](API-Reference) | Every HTTP endpoint with request and response shapes |
| [Events](Events) | The event catalogue shared by SSE, sockets, webhooks, bots and history |
| [Event History](Event-History) | How events are stored on disk and queried later |
| [Socket](Socket) | The TCP and WebSocket protocol |
| [Webhooks](Webhooks) | Posting events to your own URLs |

### Clients and bots
| Page | What's in it |
| --- | --- |
| [Dashboard](Dashboard) | The built-in web UI |
| [TUI (`kwtui`)](Knightwatch-tui) | The full-screen terminal dashboard and its keys |
| [CLI (`kwctl`)](Knightwatch-cli) | One-shot commands, live events and the interactive shell |
| [Telegram Bot](Telegram-Bot) | Setup, menus, commands and notifications |
| [Slack Bot](Slack-Bot) | Setup, `/kw` commands and notifications |

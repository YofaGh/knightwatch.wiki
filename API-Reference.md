# API Reference

The server's HTTP API is served under `/api` on the same address as the dashboard (`127.0.0.1:8083` by default). Requests and responses are JSON.

Contents: [Conventions](#conventions) · [General](#general) · [Authentication](#authentication) · [Server-Sent Events](#server-sent-events) · [History](#get-apihistory) · [Screen Capture](#screen-capture) · [Process Tracker](#process-tracker) · [System Resources](#system-resources) · [Systemd](#systemd) · [Docker](#docker) · [Poll control](#poll-control)

## Conventions

- **Auth.** Send `Authorization: Bearer <token>` from [`POST /api/auth/login`](#authentication). Which routes need it is in [Authentication](Authentication#what-needs-a-login): every `POST` command and shutdown always, reads only with `--enable-auth`.
- **Route availability.** A command route exists only when its `--allow-*-commands` flag (and its monitor) is on; otherwise it answers `404`. A read route for a monitor that is off answers `404` or an empty result.
- **Errors.** Error bodies are plain text.

| Status | Meaning |
| --- | --- |
| `200` | OK |
| `400` | Bad input — an unsupported signal, a zero poll interval, a threshold outside 0–100 |
| `401` | No token, a wrong one, or an expired session |
| `404` | Not found — an unknown PID, unit or container, a monitor that isn't running, or a route that isn't enabled |
| `408` | The request took longer than 30 seconds |
| `413` | The body is larger than 10 MiB |
| `429` | Too many failed logins |
| `500` | The monitor reported an error; the body says what |

## General

| Endpoint | Description |
| --- | --- |
| `GET /api/health` | Status, version and uptime. Never needs a login |
| `GET /api/info` | Which monitors and commands are on. Never needs a login |
| `POST /api/shutdown` | Shut the server down. Needs `--enable-shutdown` and a login |
| `GET /api/update` | Running version and newest release. Never needs a login. See [Updates](#updates) |

### `GET /api/health`

```json
{
  "status": "healthy",
  "timestamp": "2025-01-01T00:00:00Z",
  "version": "1.0.25",
  "uptime": "1h 2m 5s"
}
```

### `GET /api/info`

Clients use this to decide what to show. The `allow_*` fields are `true` only when the command is actually usable (its monitor is on too).

```json
{
  "auth_enabled": false,
  "shutdown_enabled": false,
  "blind": false,
  "pid": [1234],
  "top_processes": false,
  "limit_processes": 5,
  "telegram_bot": false,
  "slack_bot": false,
  "system_resources": true,
  "systemd": false,
  "docker": false,
  "allow_process_commands": false,
  "allow_screen_commands": false,
  "allow_system_resources_commands": false,
  "allow_systemd_commands": false,
  "allow_docker_commands": false
}
```

## Updates

| Endpoint | Body | Description |
| --- | --- | --- |
| `GET /api/update` | — | Version status, below. Never needs a login |
| `POST /api/update` | — | Install the newest release, like `knightwatch update`. Needs a login. `200` with a message; `409` while an update is already running; `500` with the reason |
| `PUT /api/update/check` | `{ "enabled": false }` | Turn the daily update check on or off and save it to `update_check` in `config.toml`. Needs a login. `204` |

```json
{
  "current": "2.0.0",
  "latest": "2.1.0",
  "installed": null,
  "check_enabled": true
}
```

`latest` is the newest release found by the last check, or `null` when none is newer or the check hasn't run. `installed` is the version put on disk by `POST /api/update` since the server started; it runs after a restart. An install keeps going if the request times out (`408`); read `GET /api/update` to see when it is done.

## Authentication

Available whenever a login can be used (`--enable-auth`, any command flag, or `--enable-shutdown`). See [Authentication](Authentication#logging-in-over-http) for status codes and sessions.

| Endpoint | Description |
| --- | --- |
| `POST /api/auth/login` | `{ "username", "password" }` → `{ "token" }` |
| `POST /api/auth/logout` | End the session of the bearer token |

## Server-Sent Events

| Endpoint | Streams |
| --- | --- |
| `GET /api/sse` | Every event |
| `GET /api/sse/screen-capture` | Screen capture events |
| `GET /api/sse/process-tracker` | Process tracker events |
| `GET /api/sse/system-resources` | System resources events |
| `GET /api/sse/systemd` | Systemd events |
| `GET /api/sse/docker-tracker` | Docker events |

Each message's `event` field is the event name and its `data` field is the [event payload](Events#payload). Add `?ticks=true` to include [tick events](Events#tick-events). With `--enable-auth`, the streams need a bearer token.

```
event: systemd.unit_failed
data: {"version":"1.0.25","event":"systemd.unit_failed","timestamp":"…","data":{"unit_name":"nginx.service","previous_state":"active"}}
```

## `GET /api/history`

Saved events, oldest first. See [Event History](Event-History#querying) for how `limit` picks events.

| Query parameter | Meaning |
| --- | --- |
| `since`, `until` | RFC 3339 bounds, inclusive |
| `event` | One event name |
| `source` | `ScreenCapture`, `ProcessTracker`, `SystemResources`, `Systemd` or `DockerTracker` |
| `limit` | At most this many (the newest ones) |

```http
GET /api/history?source=Systemd&since=2025-01-01T00:00:00Z&limit=50
```

```json
[
  {
    "event": "systemd.unit_failed",
    "timestamp": "2025-01-01T03:12:44Z",
    "source": "Systemd",
    "data": { "unit_name": "backup.service", "previous_state": "activating" }
  }
]
```

## Screen Capture

See [Screen Capture](Screen-Capture).

| Endpoint | Description |
| --- | --- |
| `GET /api/screenshot` | The latest capture of every monitor |
| `GET /api/screen/poll/status` | [Poll status](#poll-control) |
| `POST /api/screen/poll/{pause,resume,interval}` | [Poll control](#poll-control) — `--allow-screen-commands` |

### `GET /api/screenshot`

```json
{
  "count": 1,
  "screens": [
    {
      "data": "<base64 PNG>",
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

`500 No screens found` when nothing has been captured (`--blind`, a build without capture, or no monitor could be captured).

## Process Tracker

See [Process Tracker](Process-Tracker).

### Reads

| Endpoint | Description |
| --- | --- |
| `GET /api/root_pids` | Tracked root PIDs, e.g. `[1234, 5678]` |
| `GET /api/process/trees` | Every tracked tree |
| `GET /api/process/<PID>` | One tree |
| `GET /api/process/root/<PID>` | The root's snapshot, or `404` once it has exited |
| `GET /api/process/children/<PID>` | The root's live children |
| `GET /api/process/status/<PID>` | A small summary |
| `GET /api/process/is-done/<PID>` | `true` once every child has exited |
| `GET /api/top-processes?sort=<cpu\|memory\|disk>&limit=<N>` | The busiest processes. `sort` is required; no `limit` returns them all (needs `--top-processes`) |
| `GET /api/supported-signals` | Signals this platform accepts, e.g. `["kill","int","stop","cont","term"]` |
| `GET /api/process/poll/status` | [Poll status](#poll-control) |

### Commands — `--allow-process-commands`

| Endpoint | Body | Description |
| --- | --- | --- |
| `POST /api/process/kill/<PID>` | `{ "signal": "term" }` | Send a [signal](Process-Tracker#signals). `400` if unsupported here |
| `POST /api/process/kill-tree/<PID>` | — | Kill the root and its subtree. Returns the PIDs signalled, e.g. `[1234, 1235]` |
| `POST /api/process/track/<PID>` | — | Start tracking a root (no-op if already tracked) |
| `POST /api/process/untrack/<PID>` | — | Stop tracking a root |
| `POST /api/process/poll/{pause,resume,interval}` | see [Poll control](#poll-control) | |

### Tree — `GET /api/process/<PID>`

```json
{
  "root_pid": 1234,
  "root": {
    "pid": 1234,
    "name": "my-app",
    "state": "running",
    "cpu_usage": 12.5,
    "memory_bytes": 134217728,
    "disk_usage": 0
  },
  "children": [ { "pid": 1235, "name": "worker", "state": "sleeping", "cpu_usage": 0.4, "memory_bytes": 8388608, "disk_usage": 0 } ],
  "child_count": 1,
  "work_done": false,
  "timestamp": "2025-01-01T00:00:00Z"
}
```

`root` is `null` once the root has exited. On Linux a process may also carry `cwd`, `cmdline`, `open_files` and `io_stats`; they are left out when empty. `state` is `running`, `sleeping`, `gone`, or any other string the OS reports. `GET /api/process/root/<PID>`, `children` and `top-processes` return processes of the same shape.

### Status — `GET /api/process/status/<PID>`

```json
{
  "root_alive": true,
  "root_pid": 1234,
  "root_name": "my-app",
  "child_count": 1,
  "work_done": false,
  "timestamp": "2025-01-01T00:00:00Z"
}
```

## System Resources

See [System Resources Monitor](System-Resources-Monitor).

### Reads

| Endpoint | Description |
| --- | --- |
| `GET /api/system` | The full snapshot |
| `GET /api/cpu` | CPU only |
| `GET /api/memory` | Memory and swap only |
| `GET /api/disks` | Disks |
| `GET /api/networks` | Network interfaces |
| `GET /api/gpus` | GPUs (empty when none is found) |
| `GET /api/battery` | Battery, or `404` when there is none |
| `GET /api/host-info` | Hostname, OS, kernel, architecture, uptime, process count |
| `GET /api/temperatures` | Temperature sensors (Windows: run as administrator) |
| `GET /api/alarms` | Every alarm's state |
| `GET /api/resources/thresholds` | Current thresholds |
| `GET /api/resources/refresh-mask` | Current refresh mask |
| `GET /api/resources/poll/status` | [Poll status](#poll-control) |

### Commands — `--allow-system-resources-commands`

| Endpoint | Body |
| --- | --- |
| `POST /api/resources/thresholds` | All four fields, each 0–100: `{ "cpu_warn": 85, "memory_warn": 90, "disk_warn": 95, "battery_low": 20 }` |
| `POST /api/resources/refresh-mask` | All six fields: `{ "cpu": true, "memory": true, "disks": true, "networks": true, "temperatures": false, "gpus": false }` |
| `POST /api/resources/poll/{pause,resume,interval}` | see [Poll control](#poll-control) |

`GET` on the same two paths returns the same shapes.

### `GET /api/system`

`health` is `Healthy`, `Warning` or `Critical`. The single-part endpoints return the matching field on its own.

```json
{
  "timestamp": "2025-01-01T00:00:00Z",
  "health": "Healthy",
  "cpu": {
    "usage_percent": 14.2,
    "brand": "Intel(R) Core(TM) i9-13900K",
    "frequency_mhz": 3200,
    "physical_core_count": 24,
    "cores": [{ "name": "cpu0", "usage_percent": 12.1, "frequency_mhz": 3200 }],
    "load_avg": { "one": 0.45, "five": 0.6, "fifteen": 0.72 }
  },
  "memory": {
    "total_bytes": 34359738368,
    "used_bytes": 12884901888,
    "available_bytes": 21474836480,
    "free_bytes": 18253611008,
    "used_percent": 37.5,
    "swap_total_bytes": 4294967296,
    "swap_used_bytes": 0,
    "swap_free_bytes": 4294967296,
    "swap_used_percent": 0.0
  },
  "disks": [
    {
      "name": "/dev/sda1",
      "mount_point": "/",
      "file_system": "ext4",
      "kind": "Ssd",
      "is_removable": false,
      "total_bytes": 500107862016,
      "used_bytes": 120259084288,
      "available_bytes": 379848777728,
      "used_percent": 24.0
    }
  ],
  "networks": [
    {
      "interface": "eth0",
      "rx_bytes_per_sec": 2048,
      "tx_bytes_per_sec": 512,
      "rx_total_bytes": 1073741824,
      "tx_total_bytes": 536870912,
      "rx_packets_per_sec": 4,
      "tx_packets_per_sec": 2,
      "rx_errors": 0,
      "tx_errors": 0
    }
  ],
  "gpus": [],
  "battery": null,
  "temperatures": [
    {
      "label": "coretemp Package id 0",
      "temperature_celsius": 52.0,
      "temperature_max_celsius": 71.0,
      "temperature_critical_celsius": 100.0
    }
  ],
  "host": {
    "hostname": "my-machine",
    "os_name": "Ubuntu 24.04.1 LTS",
    "kernel_version": "6.8.0-40-generic",
    "cpu_arch": "x86_64",
    "uptime_secs": 86400,
    "process_count": 312
  }
}
```

### `GET /api/alarms`

`since` is when the alarm last tripped, and `null` while it isn't active. `disks` is a list of `[mount_point, status]` pairs in a stable order.

```json
{
  "cpu": { "active": false, "since": null },
  "memory": { "active": false, "since": null },
  "disks": [
    ["/", { "active": false, "since": null }],
    ["/data", { "active": true, "since": "2025-01-01T00:00:00Z" }]
  ],
  "battery_low": { "active": false, "since": null }
}
```

## Systemd

Linux only. See [Systemd Monitor](Systemd-Monitor).

### Reads

| Endpoint | Description |
| --- | --- |
| `GET /api/systemd` | Every unit, with counts |
| `GET /api/unit/<name>` | One unit, or `404` |
| `GET /api/units/<state>` | Units in one active state: `active`, `reloading`, `inactive`, `failed`, `activating`, `deactivating`, `maintenance`, `refreshing` |
| `GET /api/failed_units` | Failed units |
| `GET /api/systemd/poll/status` | [Poll status](#poll-control) |

### Commands — `--allow-systemd-commands`

| Endpoint | Body |
| --- | --- |
| `POST /api/systemd/control-unit` | `{ "unit_name": "nginx.service", "action": "restart" }` — `action` is `start`, `stop`, `restart` or `reload` |
| `POST /api/systemd/poll/{pause,resume,interval}` | see [Poll control](#poll-control) |

`control-unit` answers `200` when systemd reports the job done, or `500` if it fails, is replaced or takes over 30 seconds.

### `GET /api/systemd`

```json
{
  "timestamp": "2025-01-01T00:00:00Z",
  "units": [
    {
      "unit_name": "nginx.service",
      "unit_type": "service",
      "load_state": "loaded",
      "active_state": "active",
      "sub_state": "running",
      "description": "A high performance web server and a reverse proxy server",
      "main_pid": 1234,
      "memory_bytes": 10485760,
      "cpu_usage_ns": 500000000,
      "restart_count": 0,
      "since": "2025-01-01T00:00:00Z",
      "fragment_path": "/lib/systemd/system/nginx.service"
    }
  ],
  "failed_count": 0,
  "active_count": 42,
  "inactive_count": 10
}
```

`unit_type` is `service`, `socket`, `target`, `timer`, `mount`, `device` or `other`. `load_state` is `loaded`, `not_found`, `bad_setting`, `error` or `masked`. The other unit endpoints return units of this shape.

## Docker

See [Docker Tracker](Docker-Tracker). `<id_or_name>` is a full ID, a name or a unique ID prefix.

### Reads

| Endpoint | Description |
| --- | --- |
| `GET /api/docker-containers` | Every container |
| `GET /api/container/<id_or_name>` | One container, or `404` |
| `GET /api/top-containers?sort=<cpu\|memory>&limit=<N>` | Sorted containers. `sort` is required; no `limit` returns them all |
| `GET /api/docker/poll/status` | [Poll status](#poll-control) |

### Commands — `--allow-docker-commands`

| Endpoint | Body |
| --- | --- |
| `POST /api/docker/stop-container` | `{ "id_or_name": "web", "timeout_secs": 10 }` (timeout optional) |
| `POST /api/docker/kill-container` | `{ "id_or_name": "web", "signal": "SIGKILL" }` (signal optional) |
| `POST /api/docker/start-container` | `{ "id_or_name": "web" }` |
| `POST /api/docker/restart-container` | `{ "id_or_name": "web", "timeout_secs": 5 }` (timeout optional) |
| `POST /api/docker/pause-container` | `{ "id_or_name": "web" }` |
| `POST /api/docker/unpause-container` | `{ "id_or_name": "web" }` |
| `POST /api/docker/poll/{pause,resume,interval}` | see [Poll control](#poll-control) |

### `GET /api/docker-containers`

```json
[
  {
    "id": "c6016895b3972516ac6188fe1a1e08903be7d6c4ae7ad5824cd730e6a14bee4c",
    "short_id": "c6016895b397",
    "name": "web",
    "image": "nginx:latest",
    "status": "running",
    "health": "none",
    "stats": {
      "cpu_percent": 0.0,
      "memory_bytes": 13758464,
      "memory_limit_bytes": 8127688704,
      "memory_percent": 0.17,
      "net_rx_bytes": 1568,
      "net_tx_bytes": 126,
      "block_read_bytes": 12599296,
      "block_write_bytes": 0,
      "pid_count": 1
    }
  }
]
```

## Poll control

Every monitor has the same four routes, under its own prefix:

| Monitor | Prefix | Command flag |
| --- | --- | --- |
| Screen Capture | `/api/screen/poll` | `--allow-screen-commands` |
| Process Tracker | `/api/process/poll` | `--allow-process-commands` |
| System Resources | `/api/resources/poll` | `--allow-system-resources-commands` |
| Systemd | `/api/systemd/poll` | `--allow-systemd-commands` |
| Docker | `/api/docker/poll` | `--allow-docker-commands` |

| Route | Body | Description |
| --- | --- | --- |
| `GET <prefix>/status` | — | `{ "interval": 2000, "paused": false }` (interval in ms). `404` when the monitor isn't running |
| `POST <prefix>/pause` | — | Stop polling. Queries keep answering from the last snapshot |
| `POST <prefix>/resume` | — | Start polling again |
| `POST <prefix>/interval` | `{ "interval_ms": 2000 }` | Change the interval at once. `0` is refused with `400` |

`status` is a read; the `POST` routes are commands.

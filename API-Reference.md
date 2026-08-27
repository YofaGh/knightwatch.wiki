# API Reference
 
The Rust backend exposes a small HTTP API (served by Axum) that the frontend polls every 2 seconds. All endpoints are prefixed with `/api`.
 
## Endpoints
 
### General
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/health` | GET | Returns server status, version, and uptime |
| `GET /api/info` | GET | Returns server info |
| `POST /api/shutdown` | POST | Gracefully shuts down the server |
 
### SSE Streams
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/sse` | GET | Streams all events |
| `GET /api/sse/process-tracker` | GET | Streams only process events |
| `GET /api/sse/system-resources` | GET | Streams only system resources events |
| `GET /api/sse/systemd` | GET | Streams only systemd events |
| `GET /api/sse/docker-tracker` | GET | Streams only Docker events |
 
Each stream accepts an optional `ticks` query parameter (`?ticks=true`) to include tick events. Ticks are **excluded by default**.
 
Each stream sends `text/event-stream` messages whose `event` field is the event name and whose `data` field is the JSON payload — the same events and payload shapes used by [Webhooks](Webhooks). See [Events](Events) for the full list of events and their `data` fields.
 
### Screenshots
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/screenshot` | GET | Returns a JSON array of base64-encoded PNG screen captures |
| `GET /api/screen/poll/status` | GET | Returns the screen capture poll interval and whether polling is paused |
 
### Process Tracking
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/root_pids` | GET | Returns a list of PIDs being tracked |
| `GET /api/process/<PID>` | GET | Returns root process info, child processes, CPU/memory stats, and `work_done` flag |
| `GET /api/process/trees` | GET | Returns all process trees currently being tracked |
| `GET /api/process/root/<PID>` | GET | Returns only the root process snapshot, or 404 if it has exited |
| `GET /api/process/children/<PID>` | GET | Returns snapshots of all currently live child processes |
| `GET /api/process/status/<PID>` | GET | Lightweight summary — root alive/dead, child count, and `work_done` flag |
| `GET /api/process/is-done/<PID>` | GET | Returns whether all children have exited for a given root PID, or 404 if not tracked |
| `GET /api/top-processes` | GET | Returns the top N processes sorted by the given key |
| `GET /api/supported-signals` | GET | Returns a list of signals supported on the current platform |
| `GET /api/process/poll/status` | GET | Returns the process tracker poll interval and whether polling is paused |
 
### System Resources
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/system` | GET | Returns the full system snapshot (CPU, memory, disks, network, battery, thermals, health) |
| `GET /api/cpu` | GET | Returns the current CPU snapshot only |
| `GET /api/memory` | GET | Returns the current memory snapshot only |
| `GET /api/disks` | GET | Returns per-disk snapshots |
| `GET /api/networks` | GET | Returns per-network-interface snapshots |
| `GET /api/gpus` | GET | Returns GPU snapshots (empty if no supported GPU detected) |
| `GET /api/battery` | GET | Returns the battery snapshot, or 404 if no battery present |
| `GET /api/host-info` | GET | Returns static host information (hostname, OS, kernel, arch, uptime) |
| `GET /api/temperatures` | GET | Returns thermal sensor readings |
| `GET /api/alarms` | GET | Returns the current alarm snapshot (CPU, memory, disks, battery), or 404 if unavailable |
| `GET /api/resources/thresholds` | GET | Returns the currently configured alert thresholds, or 404 if unavailable |
| `GET /api/resources/refresh-mask` | GET | Returns which subsystems are currently collected on each tick, or 404 if unavailable |
| `GET /api/resources/poll/status` | GET | Returns the system resources poll interval and whether polling is paused |
 
### Docker
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/docker-containers` | GET | Returns snapshots of all tracked Docker containers (requires `--docker`) |
| `GET /api/container/<id_or_name>` | GET | Returns a snapshot for a specific container by ID or name, or 404 if not found |
| `GET /api/top-containers` | GET | Returns the top N containers sorted by CPU or memory (requires `--docker`) |
| `GET /api/docker/poll/status` | GET | Returns the Docker tracker poll interval and whether polling is paused |
 
### Systemd
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `GET /api/systemd` | GET | Returns the full systemd snapshot (units, counts) — Linux only |
| `GET /api/unit/<unit_name>` | GET | Returns a snapshot for a specific unit by name, or 404 if not found |
| `GET /api/units/<unit_state>` | GET | Returns all units matching the given active state |
| `GET /api/failed_units` | GET | Returns all units currently in a failed state |
| `GET /api/systemd/poll/status` | GET | Returns the systemd poll interval and whether polling is paused |
 
---
 
### Auth Endpoints
 
Available when auth is enabled (see [Authentication](#authentication)).
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `POST /api/auth/login` | POST | Authenticates a user and returns a session token |
| `POST /api/auth/logout` | POST | Invalidates the current session token |
 
---
 
### Process Command Endpoints
 
Only available when started with `--allow-process-commands`. **Always require authentication**, regardless of whether `--enable-auth` is set.
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `POST /api/process/kill/<PID>` | POST | Send a signal to a specific process |
| `POST /api/process/kill-tree/<PID>` | POST | Send SIGKILL to a root process and its entire descendant subtree |
| `POST /api/process/track/<PID>` | POST | Begin tracking a new root PID |
| `POST /api/process/untrack/<PID>` | POST | Stop tracking a root PID and discard its state |
| `POST /api/process/poll/pause` | POST | Pause the process polling loop |
| `POST /api/process/poll/resume` | POST | Resume the process polling loop |
| `POST /api/process/poll/interval` | POST | Change the polling interval |
 
### Screen Capture Command Endpoints
 
Only available when started with `--allow-screen-commands` (and without `--blind`). **Always require authentication**.
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `POST /api/screen/poll/pause` | POST | Pause the screen capture polling loop |
| `POST /api/screen/poll/resume` | POST | Resume the screen capture polling loop |
| `POST /api/screen/poll/interval` | POST | Change the screen capture polling interval |
 
### System Resources Command Endpoints
 
Only available when started with `--allow-system-resources-commands`. **Always require authentication**.
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `POST /api/resources/thresholds` | POST | Update alert thresholds for CPU, memory, disk, and battery |
| `POST /api/resources/refresh-mask` | POST | Update which subsystems are collected on each tick |
| `POST /api/resources/poll/pause` | POST | Pause the system resources polling loop |
| `POST /api/resources/poll/resume` | POST | Resume the system resources polling loop |
| `POST /api/resources/poll/interval` | POST | Change the system resources polling interval |
 
### Systemd Command Endpoints
 
Only available when started with `--allow-systemd-commands`. **Always require authentication**.
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `POST /api/systemd/poll/pause` | POST | Pause the systemd polling loop |
| `POST /api/systemd/poll/resume` | POST | Resume the systemd polling loop |
| `POST /api/systemd/poll/interval` | POST | Change the systemd polling interval |
 
### Docker Command Endpoints
 
Only available when started with `--allow-docker-commands`. **Always require authentication**.
 
| Endpoint | Method | Description |
| --- | --- | --- |
| `POST /api/docker/stop-container` | POST | Stop a container by ID or name, with an optional timeout before killing it |
| `POST /api/docker/kill-container` | POST | Send a signal to a container by ID or name |
| `POST /api/docker/start-container` | POST | Start a container by ID or name |
| `POST /api/docker/restart-container` | POST | Restart a container by ID or name, with an optional timeout |
| `POST /api/docker/pause-container` | POST | Pause (freeze) a container by ID or name |
| `POST /api/docker/unpause-container` | POST | Resume a paused container by ID or name |
| `POST /api/docker/poll/pause` | POST | Pause the Docker polling loop |
| `POST /api/docker/poll/resume` | POST | Resume the Docker polling loop |
| `POST /api/docker/poll/interval` | POST | Change the Docker polling interval |
 
---
 
## Authentication
 
Auth is automatically enabled when any of the following flags are set: `--enable-auth`, `--allow-process-commands`, `--allow-screen-commands`, `--allow-system-resources-commands`, `--allow-systemd-commands`, `--allow-docker-commands`.
 
### `POST /api/auth/login`
 
Request body:
 
```json
{ "username": "admin", "password": "secret" }
```
 
Response:
 
```json
{ "token": "550e8400-e29b-41d4-a716-446655440000" }
```
 
Returns `401 Unauthorized` if credentials are invalid, or `404 Not Found` if no users are configured.
 
### `POST /api/auth/logout`
 
Requires a `Bearer` token in the `Authorization` header. Returns `200 OK` on success.
 
---
 
## Response Shapes
 
### `GET /api/screenshot`
 
```json
{
  "screens": [
    {
      "mime": "image/png",
      "data": "<base64>",
      "monitor_name": "Built-in Display",
      "monitor_id": 0,
      "width": 1920,
      "height": 1080,
      "timestamp": "2025-01-01T00:00:00Z"
    }
  ],
  "count": 1
}
```
 
### `GET /api/root_pids`
 
```json
[123, 12345]
```
 
### `GET /api/process/<PID>`
 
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
  "children": [...],
  "child_count": 2,
  "work_done": false,
  "timestamp": "2025-01-01T00:00:00Z"
}
```
 
### `GET /api/process/trees`
 
Returns an array of `ProcessTree` objects (same shape as `GET /api/process/<PID>`).
 
### `GET /api/process/root/<PID>`
 
Returns a single `ProcessSnapshot` object, or `404` if the root process has exited.
 
```json
{
  "pid": 1234,
  "name": "my-app",
  "state": "running",
  "cpu_usage": 12.5,
  "memory_bytes": 134217728,
  "disk_usage": 0
}
```
 
> **Note (Linux only):** `ProcessSnapshot` may also include `cwd` (string or null), `cmdline` (array of strings), `open_files` (array of file descriptor info), and `io_stats` (object or null).
 
Process `state` can be `running`, `sleeping`, `gone`, or any other string (rendered as a warning-colored pill).
 
### `GET /api/process/status/<PID>`
 
```json
{
  "root_alive": true,
  "root_pid": 1234,
  "root_name": "my-app",
  "child_count": 2,
  "work_done": false,
  "timestamp": "2025-01-01T00:00:00Z"
}
```
 
### `GET /api/process/is-done/<PID>`
 
Returns a JSON boolean. `404` if the root PID is not tracked.
 
```json
false
```
 
### `GET /api/health`
 
```json
{
  "status": "healthy",
  "timestamp": "2025-01-01T00:00:00Z",
  "version": "0.1.0",
  "uptime": "3600s"
}
```
 
### `GET /api/info`
 
```json
{
  "auth_enabled": false,
  "shutdown_enabled": false,
  "blind": false,
  "pid": [],
  "top_processes": false,
  "limit_processes": 5,
  "telegram_bot": false,
  "system_resources": false,
  "systemd": false,
  "docker": false,
  "allow_process_commands": false,
  "allow_screen_commands": false,
  "allow_system_resources_commands": false,
  "allow_systemd_commands": false,
  "allow_docker_commands": false
}
```
 
### `GET /api/supported-signals`
 
Returns a list of signal names supported on the current platform. On Windows only `kill` is supported; on all other platforms all five signals are available.
 
```json
["kill", "int", "stop", "cont", "term"]
```
 
### `GET /api/top-processes?sort=cpu&limit=1`
 
Query parameters:
- `sort`: `cpu`, `memory`, or `disk`
- `limit`: number of results (default: all)
```json
[
  {
    "pid": 1234,
    "name": "my-app",
    "state": "running",
    "cpu_usage": 12.5,
    "memory_bytes": 134217728,
    "disk_usage": 0
  }
]
```
 
### `POST /api/process/kill/<PID>`
 
Request body:
 
```json
{ "signal": "term" }
```
 
Valid signal values: `kill`, `int`, `stop`, `cont`, `term`. On Windows only `kill` is supported. Returns `200 OK` on success, `400` if the signal is invalid/unsupported, or `500` on failure.
 
### `POST /api/process/kill-tree/<PID>`
 
No request body required. Sends SIGKILL to the root process and every process in its descendant subtree. Returns the list of PIDs that were successfully signalled:
 
```json
[1234, 1235, 1236]
```
 
### `POST /api/process/track/<PID>`
 
No request body required. Begins tracking a new root PID. A no-op if the PID is already tracked. Returns `200 OK`.
 
### `POST /api/process/untrack/<PID>`
 
No request body required. Stops tracking a root PID and discards its accumulated state. Returns `200 OK`.
 
### `POST /api/process/poll/pause`
 
No request body required. Pauses the polling loop. The tracker continues to handle queries and commands, but will not refresh process snapshots until resumed. Returns `200 OK`.
 
### `POST /api/process/poll/resume`
 
No request body required. Resumes polling at the current poll interval. Returns `200 OK`.
 
### `POST /api/process/poll/interval`
 
```json
{ "interval_ms": 2000 }
```
 
Changes the polling interval and restarts the tick timer immediately. Returns `200 OK`.
 
### Poll Status Endpoints
 
`GET /api/screen/poll/status`, `GET /api/process/poll/status`, `GET /api/resources/poll/status`, `GET /api/systemd/poll/status`, and `GET /api/docker/poll/status` all return the same `PollStatus` shape for their respective subsystem: the current polling interval in milliseconds and whether polling is currently paused.
 
```json
{
  "interval": 2000,
  "paused": false
}
```
 
Returns `404 Not Found` if the corresponding subsystem is not running (e.g. `GET /api/systemd/poll/status` on a build without systemd tracking active, or `GET /api/docker/poll/status` when started without `--docker`).
 
### `GET /api/alarms`
 
Returns the current alarm snapshot. Each subsystem alarm reports whether it is currently active and, if it has ever fired, the timestamp of its most recent transition into `active`. `since` is `null` if the alarm has never fired. Returns `404` if no snapshot is available yet.
 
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
 
`disks` is a stably-ordered list of `[mount_point, status]` pairs, one per tracked disk.
 
### `GET /api/resources/thresholds`
 
Returns the currently configured alert thresholds. Returns `404` if no thresholds are available yet.
 
```json
{
  "cpu_warn": 85.0,
  "memory_warn": 90.0,
  "disk_warn": 95.0,
  "battery_low": 20.0
}
```
 
### `POST /api/resources/thresholds`
 
```json
{
  "cpu_warn": 85.0,
  "memory_warn": 90.0,
  "disk_warn": 95.0,
  "battery_low": 20.0
}
```
 
All fields are optional. Returns `200 OK` on success.
 
### `GET /api/resources/refresh-mask`
 
Returns which subsystems are currently collected on each polling tick. Returns `404` if no refresh mask is available yet.
 
```json
{
  "cpu": true,
  "memory": true,
  "disks": true,
  "networks": true,
  "temperatures": false,
  "gpus": false
}
```
 
### `POST /api/resources/refresh-mask`
 
```json
{
  "cpu": true,
  "memory": true,
  "disks": true,
  "networks": true,
  "temperatures": false,
  "gpus": false
}
```
 
Controls which subsystems are collected on each polling tick. Returns `200 OK` on success.
 
### `POST /api/resources/poll/pause` / `POST /api/resources/poll/resume`
 
No request body required. Returns `200 OK`.
 
### `POST /api/resources/poll/interval`
 
```json
{ "interval_ms": 2000 }
```
 
Returns `200 OK`.
 
### `POST /api/screen/poll/pause` / `POST /api/screen/poll/resume`
 
No request body required. Returns `200 OK`.
 
### `POST /api/screen/poll/interval`
 
```json
{ "interval_ms": 2000 }
```
 
Returns `200 OK`.
 
### `GET /api/docker-containers`
 
```json
[
  {
    "id": "c6016895b3972516ac6188fe1a1e08903be7d6c4ae7ad5824cd730e6a14bee4c",
    "short_id": "c6016895b397",
    "name": "heuristic_lichterman",
    "image": "ubuntu",
    "status": "running",
    "health": "none",
    "stats": {
      "cpu_percent": 0.0,
      "memory_bytes": 13758464,
      "memory_limit_bytes": 8127688704,
      "memory_percent": 0.0016927892419438804,
      "net_rx_bytes": 1568,
      "net_tx_bytes": 126,
      "block_read_bytes": 12599296,
      "block_write_bytes": 0,
      "pid_count": 1
    }
  }
]
```
 
### `GET /api/container/<id_or_name>`
 
Returns a single `ContainerSnapshot` object (same shape as array elements above), or `404` if not found.
 
### `GET /api/top-containers?sort=cpu&limit=5`
 
Returns an array of `ContainerSnapshot` objects. The `sort` parameter accepts `cpu` or `memory`. `limit` defaults to all containers if omitted.
 
### `POST /api/docker/stop-container`
 
```json
{ "id_or_name": "my-container", "timeout_secs": 10 }
```
 
`timeout_secs` is optional. Returns `200 OK` on success, or `500` on failure.
 
### `POST /api/docker/kill-container`
 
```json
{ "id_or_name": "my-container", "signal": "SIGKILL" }
```
 
Returns `200 OK` on success, or `500` on failure.
 
### `POST /api/docker/start-container`
 
```json
{ "id_or_name": "my-container" }
```
 
Returns `200 OK` on success, or `500` on failure.
 
### `POST /api/docker/restart-container`
 
```json
{ "id_or_name": "my-container", "timeout_secs": 5 }
```
 
`timeout_secs` is optional. Returns `200 OK` on success, or `500` on failure.
 
### `POST /api/docker/pause-container`
 
```json
{ "id_or_name": "my-container" }
```
 
Returns `200 OK` on success, or `500` on failure.
 
### `POST /api/docker/unpause-container`
 
```json
{ "id_or_name": "my-container" }
```
 
Returns `200 OK` on success, or `500` on failure.
 
### `POST /api/docker/poll/pause` / `POST /api/docker/poll/resume`
 
No request body required. Returns `200 OK`.
 
### `POST /api/docker/poll/interval`
 
```json
{ "interval_ms": 2000 }
```
 
Changes the Docker polling interval and restarts the tick timer immediately. Returns `200 OK`.
 
### `POST /api/systemd/poll/pause` / `POST /api/systemd/poll/resume`
 
No request body required. Returns `200 OK`.
 
### `POST /api/systemd/poll/interval`
 
```json
{ "interval_ms": 2000 }
```
 
Returns `200 OK`.
 
### `GET /api/system`
 
`health` can be `healthy`, `warning`, or `critical`. Individual sub-endpoints (`/api/cpu`, `/api/memory`, `/api/disks`, `/api/networks`, `/api/gpus`, `/api/battery`, `/api/host-info`, `/api/temperatures`) return their respective nested objects directly.
 
> **Note:** On Windows, the `/api/temperatures` endpoint requires running the app as administrator.
 
```json
{
  "timestamp": "2025-01-01T00:00:00Z",
  "health": "healthy",
  "cpu": {
    "usage_percent": 14.2,
    "brand": "Intel(R) Core(TM) i9-13900K",
    "frequency_mhz": 3200,
    "physical_core_count": 24,
    "cores": [{ "name": "cpu0", "usage_percent": 12.1, "frequency_mhz": 3200 }],
    "load_avg": { "one": 0.45, "five": 0.60, "fifteen": 0.72 }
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
 
### `GET /api/systemd`
 
> **Linux only.** Returns `404` on non-Linux platforms.
 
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
 
`unit_type` can be `service`, `socket`, `target`, `timer`, `mount`, `device`, or `other`.
`load_state` can be `loaded`, `not_found`, `bad_setting`, `error`, or `masked`.
 
### `GET /api/unit/<unit_name>`
 
Returns a single `UnitSnapshot` object (same shape as array elements above), or `404` if not found.
 
### `GET /api/units/<unit_state>`
 
Returns an array of `UnitSnapshot` objects matching the given `active_state`. Valid states: `active`, `reloading`, `inactive`, `failed`, `activating`, `deactivating`.
 
### `GET /api/failed_units`
 
Returns an array of `UnitSnapshot` objects whose `active_state` is `failed`.

# System Resources Monitor
 
When enabled with `--system-resources`, Knightwatch polls hardware metrics every second and exposes them via the `/system` family of endpoints. It also emits threshold-based events to the Telegram bot and webhook dispatcher.
 
```bash
knightwatch --pid <PID> --system-resources
```
 
## Default Thresholds
 
| Metric | Warning Threshold |
| --- | --- |
| CPU usage | ≥ 90% |
| Memory usage | ≥ 90% |
| Disk usage (per mount) | ≥ 90% |
| Battery charge | ≤ 15% (discharging only) |
 
## Endpoints
 
| Endpoint | Description |
| --- | --- |
| `GET /api/system` | Full snapshot — CPU, memory, disks, networks, GPUs, battery, thermals, health |
| `GET /api/cpu` | Current CPU snapshot only |
| `GET /api/memory` | Current memory snapshot only |
| `GET /api/disks` | Per-disk snapshots |
| `GET /api/networks` | Per-network-interface snapshots |
| `GET /api/gpus` | GPU snapshots (empty if no supported GPU detected) |
| `GET /api/battery` | Battery snapshot, or `404` if no battery present |
| `GET /api/host-info` | Static host information (hostname, OS, kernel, arch, uptime) |
| `GET /api/temperatures` | Thermal sensor readings |
| `GET /api/alarms` | Current alarm snapshot — which thresholds are actively tripped, and when each last fired |
| `GET /api/resources/thresholds` | Currently configured alert thresholds |
| `GET /api/resources/refresh-mask` | Which subsystems are currently collected on each tick |
| `GET /api/resources/poll/status` | GET | Returns the system resources poll interval and whether polling is paused |
 
> **Note:** On Windows, `/api/temperatures` requires running the app as administrator.
 
The `health` field on `/api/system` can be `healthy`, `warning`, or `critical`.
 
## Alarms
 
`GET /api/alarms` returns a stateful snapshot of every threshold alarm, independent of the next tick's webhook/Telegram events. Each metric reports whether it's currently `active` and, if it has ever fired, the timestamp it most recently transitioned into `active`. `since` is `null` if the alarm has never fired.
 
```http
GET /api/alarms
```
 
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
 
`disks` is a stably-ordered list of `[mount_point, status]` pairs, one per tracked disk. Returns `404` if no snapshot is available yet.
 
This is useful for polling current alarm state directly (e.g. to render a status badge), rather than reconstructing it from the `resources.*_threshold_exceeded` webhook events below.
 
## System Resources Commands
 
When the server is started with `--allow-system-resources-commands`, the following write endpoints become available.
 
> **Authentication required.** All system resources command endpoints always require authentication, regardless of whether `--enable-auth` is set.
 
```bash
knightwatch --system-resources --allow-system-resources-commands
```
 
### Command Endpoints
 
| Endpoint | Description |
| --- | --- |
| `POST /api/resources/thresholds` | Update alert thresholds for CPU, memory, disk, and battery |
| `POST /api/resources/refresh-mask` | Update which subsystems are collected on each tick |
| `POST /api/resources/poll/pause` | Pause the polling loop |
| `POST /api/resources/poll/resume` | Resume the polling loop |
| `POST /api/resources/poll/interval` | Change the polling interval |
 
### Reading Current Configuration
 
Both the thresholds and the refresh mask can be read back at any time — no special flags required, since these are plain `GET` endpoints.
 
```http
GET /api/resources/thresholds
```
 
```json
{
  "cpu_warn": 85.0,
  "memory_warn": 90.0,
  "disk_warn": 95.0,
  "battery_low": 20.0
}
```
 
```http
GET /api/resources/refresh-mask
```
 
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
 
Both return `404` if no configuration has been established yet.
 
### Updating Thresholds
 
Override the default warning thresholds at runtime:
 
```http
POST /api/resources/thresholds
Content-Type: application/json
 
{
  "cpu_warn": 85.0,
  "memory_warn": 90.0,
  "disk_warn": 95.0,
  "battery_low": 20.0
}
```
 
All fields are optional — omit any you don't want to change. Returns `200 OK`.
 
### Updating the Refresh Mask
 
Control which subsystems are collected on each polling tick:
 
```http
POST /api/resources/refresh-mask
Content-Type: application/json
 
{
  "cpu": true,
  "memory": true,
  "disks": true,
  "networks": true,
  "temperatures": false,
  "gpus": false
}
```
 
Returns `200 OK`.
 
### Controlling the Poll Loop
 
Pause snapshot collection:
 
```http
POST /api/resources/poll/pause
```
 
Resume at the current interval:
 
```http
POST /api/resources/poll/resume
```
 
Change the polling interval (takes effect immediately):
 
```http
POST /api/resources/poll/interval
Content-Type: application/json
 
{ "interval_ms": 2000 }
```
 
---
 
## Webhook Events
 
| Event | Description | Key `data` fields |
| --- | --- | --- |
| `resources.initial_snapshot` | First hardware snapshot after startup | `snapshot` |
| `resources.tick` | Periodic hardware snapshot | `snapshot` |
| `resources.cpu_threshold_exceeded` | CPU crossed warning threshold | `usage_percent`, `threshold` |
| `resources.memory_threshold_exceeded` | Memory crossed warning threshold | `usage_percent`, `threshold` |
| `resources.disk_threshold_exceeded` | Disk crossed warning threshold | `mount_point`, `usage_percent`, `threshold` |
| `resources.battery_low` | Battery charge below threshold | `charge_percent`, `threshold` |
| `resources.battery_state_changed` | Battery state changed | `state` |
| `resources.command_executed` | A mutating command was run (config change or poll control) | `user`, `action`, `action_detail`, `success`, `error` |

`action` is one of `set_thresholds`, `set_refresh_mask`, `set_poll_interval`, `pause_poll`, or `resume_poll`. `action_detail` carries the full parameters (the new thresholds, mask, or interval). `error` is `null` when `success` is `true`. Only emitted when started with `--allow-system-resources-commands`.
 
## Telegram Notifications
 
When both `--system-resources` and `--telegram` are enabled, the bot sends alerts for:
 
- ⚠️ **CPU threshold exceeded** — aggregate CPU usage above 90%
- ⚠️ **Memory threshold exceeded** — memory usage above 90%
- ⚠️ **Disk threshold exceeded** — a mount point usage above 90%
- 🔋 **Battery low** — charge below 15% while discharging
- 🔌 **Battery state changed** — plugged in, unplugged, or full
 
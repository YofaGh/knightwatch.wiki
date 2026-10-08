# Systemd Monitor
 
> **Linux only.** On any other OS, passing `--systemd` prints a warning and the flag is ignored.
 
When enabled with `--systemd`, Knightwatch polls systemd over D-Bus every second and exposes unit state via the `/systemd` family of endpoints. It also emits unit change events to the Telegram bot and webhook dispatcher.
 
```bash
knightwatch --pid <PID> --systemd
```
 
## Endpoints
 
| Endpoint | Description |
| --- | --- |
| `GET /api/systemd` | Full snapshot — all units with counts |
| `GET /api/unit/<unit_name>` | Single unit by name (e.g. `nginx.service`), or `404` |
| `GET /api/units/<unit_state>` | All units matching an active state (`active`, `failed`, etc.) |
| `GET /api/failed_units` | Shorthand for all units in the `failed` state |
| `GET /api/systemd/poll/status` | GET | Returns the systemd poll interval and whether polling is paused |
 
## Systemd Commands
 
When the server is started with `--allow-systemd-commands`, the following write endpoints become available.
 
> **Authentication required.** All systemd command endpoints always require authentication, regardless of whether `--enable-auth` is set.
 
```bash
knightwatch --systemd --allow-systemd-commands
```
 
### Command Endpoints
 
| Endpoint | Description |
| --- | --- |
| `POST /api/systemd/control-unit` | Start, stop, restart, or reload a unit |
| `POST /api/systemd/poll/pause` | Pause the polling loop |
| `POST /api/systemd/poll/resume` | Resume the polling loop |
| `POST /api/systemd/poll/interval` | Change the polling interval |
 
### Controlling a Unit
 
Start, stop, restart, or reload a specific unit:
 
```http
POST /api/systemd/control-unit
Content-Type: application/json
 
{ "unit_name": "nginx.service", "action": "restart" }
```
 
`action` is one of `start`, `stop`, `restart`, `reload`. Returns `200 OK` once systemd reports the job as `done`, or a `500` with an error message if the job fails, is superseded, or times out (30s).
 
#### How this works under the hood
 
Systemd unit control requires root, but Knightwatch itself runs unprivileged. To bridge that gap without running the whole server as root, `--allow-systemd-commands` spawns a second binary, `kw-systemd-helper`, elevated via `pkexec` (or `sudo` under WSL) the first time a command is needed:
 
- The helper is the *only* privileged process — it does nothing but relay a small set of D-Bus calls (`StartUnit`, `StopUnit`, `RestartUnit`, `ReloadUnit`) to systemd.
- Server and helper talk over a Unix domain socket (`$XDG_RUNTIME_DIR/knightwatch/systemd-helper-<pid>.sock`, mode `0600`), using a newline-delimited JSON protocol.
- The helper checks the connecting peer's UID via `SO_PEERCRED` and rejects anyone but the server that spawned it.
- The helper watches the server's PID and shuts itself down (removing its socket) if the server dies, so an elevated process never outlives its parent.
- Authentication happens once per server run, at the polkit/sudo prompt when the helper is first spawned — not on every command.
If the user cancels or denies the polkit prompt, command endpoints stay disabled and return an error rather than the server failing to start.
 
### Controlling the Poll Loop
 
Pause snapshot collection (the tracker still responds to queries):
 
```http
POST /api/systemd/poll/pause
```
 
Resume at the current interval:
 
```http
POST /api/systemd/poll/resume
```
 
Change the polling interval (takes effect immediately):
 
```http
POST /api/systemd/poll/interval
Content-Type: application/json
 
{ "interval_ms": 2000 }
```
 
---
 
## Events
 
| Event | Description | Key `data` fields |
| --- | --- | --- |
| `systemd.initial_snapshot` | First unit snapshot after startup | `timestamp`, `unit_count`, `failed_count`, `active_count`, `inactive_count` |
| `systemd.tick` | Periodic unit snapshot | `timestamp`, `unit_count`, `failed_count`, `active_count`, `inactive_count` |
| `systemd.unit_failed` | A unit transitioned to `failed` | `unit_name`, `previous_state` |
| `systemd.unit_recovered` | A previously failed unit recovered | `unit_name` |
| `systemd.unit_appeared` | A new unit became visible | `unit_name`, `active_state`, `sub_state`, `description` |
| `systemd.unit_disappeared` | A unit is no longer present | `unit_name` |
| `systemd.command_executed` | A mutating command was run (unit control or poll control) | `user`, `action`, `action_detail`, `success`, `error` |

`action` is one of `control`, `set_poll_interval`, `pause_poll`, or `resume_poll`. For `control`, `action_detail` includes the `unit_name` and the requested `action` (`start`, `stop`, `restart`, `reload`). `error` is `null` when `success` is `true`. Only emitted when started with `--allow-systemd-commands`.
 
## Telegram Notifications
 
When both `--systemd` and `--telegram` are enabled, the bot sends alerts for:
 
- 🔴 **Unit failed** — a unit transitioned to `failed`
- 🟢 **Unit recovered** — a previously failed unit is active again
- 🆕 **Unit appeared** — a new unit became visible to systemd
- 💨 **Unit disappeared** — a tracked unit is no longer present
 
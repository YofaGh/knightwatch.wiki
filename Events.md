# Events
 
This page documents every event Knightwatch can emit. It's the shared reference for both [Webhooks](Webhooks) (HTTP POST delivery) and the [API](API-Reference)'s SSE streams (`/sse/*`) — the two delivery mechanisms carry the exact same event set and payload shapes.
 
## Payload Format
 
```json
{
  "version": "1.0.0",
  "event": "process.children_exited",
  "timestamp": "2025-01-01T00:00:00Z",
  "data": {
    "pid": 1234,
    "children": [5678, 5679]
  }
}
```
 
## Process Events
 
| Event | Description |
| --- | --- |
| `process.initial_snapshot` | First capture after startup |
| `process.children_appeared` | New child processes detected |
| `process.children_exited` | One or more children exited |
| `process.all_children_gone` | All children have exited |
| `process.root_exited` | Root process exited |
| `process.work_complete` | Work-done condition met |
| `process.process_killed` | A process was killed via a kill or kill-tree command |
| `process.command_executed` | A mutating command was run (process action or poll control) |

## Screen Capture Events

Requires `--allow-screen-commands`. Screen capture emits no events for the captures themselves, only for commands that control the capture loop.

| Event | Description | Key `data` fields |
| --- | --- | --- |
| `screen.command_executed` | A poll-control command was run | `user`, `action`, `action_detail`, `success`, `error` |
 
## System Resources Events
 
Requires `--system-resources`.
 
| Event | Description | Key `data` fields |
| --- | --- | --- |
| `resources.initial_snapshot` | First hardware snapshot | `snapshot` |
| `resources.tick` | Periodic hardware snapshot | `snapshot` |
| `resources.cpu_threshold_exceeded` | CPU crossed warning threshold | `usage_percent`, `threshold` |
| `resources.memory_threshold_exceeded` | Memory crossed warning threshold | `usage_percent`, `threshold` |
| `resources.disk_threshold_exceeded` | Disk crossed warning threshold | `mount_point`, `usage_percent`, `threshold` |
| `resources.battery_low` | Battery charge below threshold | `charge_percent`, `threshold` |
| `resources.battery_state_changed` | Battery state changed | `state` |
| `resources.command_executed` | A mutating command was run (config change or poll control) | `user`, `action`, `action_detail`, `success`, `error` |
 
## Docker Events
 
Requires `--docker`.
 
| Event | Description | Key `data` fields |
| --- | --- | --- |
| `docker.initial_snapshot` | First capture after startup | `container_count`, `containers` |
| `docker.containers_appeared` | New containers detected | `container_count`, `containers` |
| `docker.containers_disappeared` | Containers no longer visible | `container_count`, `containers` |
| `docker.container_status_changed` | A container's status changed | `id`, `name`, `image`, `status`, `previous_status` |
| `docker.container_health_changed` | A container's health status changed | `id`, `name`, `image`, `health`, `previous_health` |
| `docker.container_oom_killed` | A container was killed by the OOM killer | `id`, `name` |
| `docker.container_action_result` | Result of a stop/kill/start/restart/pause/unpause command | `id`, `name`, `action`, `success` |
| `docker.command_executed` | A mutating command was run (container action or poll control) | `user`, `action`, `action_detail`, `id_or_name`, `container_name`, `success`, `error` |
 
## Systemd Events
 
Requires `--systemd` (Linux only).
 
| Event | Description | Key `data` fields |
| --- | --- | --- |
| `systemd.initial_snapshot` | First unit snapshot after startup | `timestamp`, `unit_count`, `failed_count`, `active_count`, `inactive_count` |
| `systemd.tick` | Periodic unit snapshot | `timestamp`, `unit_count`, `failed_count`, `active_count`, `inactive_count` |
| `systemd.unit_failed` | A unit transitioned to `failed` | `unit_name`, `previous_state` |
| `systemd.unit_recovered` | A previously failed unit recovered | `unit_name` |
| `systemd.unit_appeared` | A new unit became visible | `unit_name`, `active_state`, `sub_state`, `description` |
| `systemd.unit_disappeared` | A unit is no longer present | `unit_name` |
| `systemd.command_executed` | A mutating command was run (unit control or poll control) | `user`, `action`, `action_detail`, `success`, `error` |

## Command Executed Events

Every monitor emits a `*.command_executed` event whenever a mutating command runs, whether it succeeded or failed. These are only emitted when the matching `--allow-*-commands` flag is enabled.

| Field | Description |
| --- | --- |
| `user` | The user who issued the command |
| `action` | Short action name (see below) |
| `action_detail` | Full action with its parameters (e.g. PID and signal, or the new interval) |
| `success` | `true` if the command succeeded |
| `error` | Error message, or `null` when `success` is `true` |

| Event | `action` values |
| --- | --- |
| `process.command_executed` | `kill_process`, `kill_tree`, `track_pid`, `untrack_pid`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `resources.command_executed` | `set_thresholds`, `set_refresh_mask`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `docker.command_executed` | `stop`, `kill`, `start`, `restart`, `pause`, `unpause`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `systemd.command_executed` | `control`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `screen.command_executed` | `set_poll_interval`, `pause_poll`, `resume_poll` |

`docker.command_executed` also carries `id_or_name` (the target the user supplied) and `container_name` (the resolved name, if known). Both are `null` for poll-control actions.
 
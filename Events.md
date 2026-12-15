# Events

Every monitor emits events when something changes. This page is the one catalogue of them. The same events, with the same payload, reach you through:

| Channel | Page |
| --- | --- |
| Server-Sent Events (`/api/sse/*`) | [API Reference](API-Reference#server-sent-events) |
| TCP and WebSocket sockets | [Socket](Socket#events) |
| Webhooks | [Webhooks](Webhooks) |
| Telegram and Slack | [Telegram Bot](Telegram-Bot), [Slack Bot](Slack-Bot) (as formatted messages) |
| Event history on disk | [Event History](Event-History) |

## Payload

```json
{
  "version": "1.0.25",
  "event": "process.children_exited",
  "timestamp": "2025-01-01T00:00:00Z",
  "data": { "pid": 1234, "children": [5678, 5679] }
}
```

| Field | Meaning |
| --- | --- |
| `version` | The server's version |
| `event` | The event name, `<monitor>.<what>` |
| `timestamp` | When it happened, RFC 3339 in UTC |
| `data` | The event's fields, listed below |

## Tick events

`resources.tick` and `systemd.tick` carry a full snapshot on every poll. They are frequent, so every channel leaves them out unless you ask:

| Channel | How to get ticks |
| --- | --- |
| SSE | `?ticks=true` |
| Socket | `SetEventPreferences { ticks_enabled: true }` |
| Webhooks | `?webhook_events=tick` on the URL |
| Bots, history | Never |

## Screen Capture

| Event | When | `data` |
| --- | --- | --- |
| `screen.command_executed` | A screen command ran | [command fields](#command-events) |

Captures themselves emit no events.

## Process Tracker

| Event | When | `data` |
| --- | --- | --- |
| `process.initial_snapshot` | A tree is first read | `root_pid`, `child_count` |
| `process.children_appeared` | New children started | `pid` (root), `children` |
| `process.children_exited` | Children exited | `pid` (root), `children` |
| `process.all_children_gone` | The last child exited | `pid` (root) |
| `process.work_complete` | The tree's `work_done` turned true | `pid` (root) |
| `process.root_exited` | The root process exited | `pid` |
| `process.process_killed` | A kill or kill-tree command signalled a process | `pid`, `success` |
| `process.command_executed` | A process command ran | [command fields](#command-events) |

## System Resources

| Event | When | `data` |
| --- | --- | --- |
| `resources.initial_snapshot` | The first reading | `snapshot` |
| `resources.tick` | Every reading ([tick](#tick-events)) | `snapshot` |
| `resources.cpu_threshold_exceeded` | CPU alarm tripped (repeats every 5 min while tripped) | `usage_percent`, `threshold` |
| `resources.memory_threshold_exceeded` | Memory alarm tripped (repeats likewise) | `usage_percent`, `threshold` |
| `resources.disk_threshold_exceeded` | A disk's alarm tripped (repeats likewise) | `mount_point`, `usage_percent`, `threshold` |
| `resources.battery_low` | Battery alarm tripped (repeats likewise) | `charge_percent`, `threshold` |
| `resources.battery_state_changed` | Charging, discharging or full changed | `state` |
| `resources.command_executed` | A system resources command ran | [command fields](#command-events) |

`snapshot` has the shape of [`GET /api/system`](API-Reference#get-apisystem).

## Systemd

| Event | When | `data` |
| --- | --- | --- |
| `systemd.initial_snapshot` | The first reading | `timestamp`, `unit_count`, `failed_count`, `active_count`, `inactive_count` |
| `systemd.tick` | Every reading ([tick](#tick-events)) | same as above |
| `systemd.unit_failed` | A unit entered `failed` | `unit_name`, `previous_state` |
| `systemd.unit_recovered` | A failed unit left `failed` | `unit_name` |
| `systemd.unit_appeared` | A new unit showed up | `unit_name`, `active_state`, `sub_state`, `description` |
| `systemd.unit_disappeared` | A unit went away | `unit_name` |
| `systemd.command_executed` | A systemd command ran | [command fields](#command-events) |

## Docker

| Event | When | `data` |
| --- | --- | --- |
| `docker.initial_snapshot` | The first reading | `container_count`, `containers` |
| `docker.containers_appeared` | New containers showed up | `container_count`, `containers` |
| `docker.containers_disappeared` | Containers went away | `container_count`, `containers` (last known) |
| `docker.container_status_changed` | Status changed, e.g. running → exited | `id`, `name`, `image`, `status`, `previous_status` |
| `docker.container_health_changed` | Health check result changed | `id`, `name`, `image`, `health`, `previous_health` |
| `docker.container_oom_killed` | The kernel OOM-killed a container | `id`, `name` |
| `docker.command_executed` | A Docker command ran | [command fields](#command-events), plus `id_or_name`, `container_name` |

`containers` items have the shape of [`GET /api/docker-containers`](API-Reference#get-apidocker-containers).

## Command events

Every command that changes something emits `<monitor>.command_executed`, whether it worked or not. This gives you an audit trail of who did what.

| Field | Meaning |
| --- | --- |
| `user` | Who ran it |
| `action` | The command, from the table below |
| `action_detail` | The command with its arguments (e.g. PID and signal, or the new interval) |
| `success` | Whether it worked |
| `error` | Why it failed, or `null` |

| Event | `action` values |
| --- | --- |
| `screen.command_executed` | `set_poll_interval`, `pause_poll`, `resume_poll` |
| `process.command_executed` | `kill_process`, `kill_tree`, `track_pid`, `untrack_pid`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `resources.command_executed` | `set_thresholds`, `set_refresh_mask`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `systemd.command_executed` | `control`, `set_poll_interval`, `pause_poll`, `resume_poll` |
| `docker.command_executed` | `stop`, `kill`, `start`, `restart`, `pause`, `unpause`, `set_poll_interval`, `pause_poll`, `resume_poll` |

On `docker.command_executed`, `id_or_name` is what the user asked for and `container_name` is the container it matched. Both are `null` for poll commands.

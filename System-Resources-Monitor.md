# System Resources Monitor

The system resources monitor collects hardware telemetry: CPU (overall and per core, load average), memory and swap, disks, networks, GPUs, battery, temperatures, and static host info. From these it derives an overall **health** (`healthy`, `warning` or `critical`) and a set of **threshold alarms**.

```bash
knightwatch --system-resources
```

| | |
| --- | --- |
| Default interval | 1 second |
| GPUs | NVIDIA GPUs through NVML; empty when none is found |
| Temperatures | On Windows, need the server to run as administrator |

## Alarms and thresholds

An alarm trips when a reading crosses its threshold, and clears when it drops back.

| Alarm | Default threshold | Trips when |
| --- | --- | --- |
| CPU | 90% | Overall CPU usage ≥ threshold |
| Memory | 90% | Memory usage ≥ threshold |
| Disk (each mount) | 90% | Disk usage ≥ threshold |
| Battery low | 15% | Charge ≤ threshold while discharging |

An alarm emits its event (`resources.cpu_threshold_exceeded`, …) when it trips, then again every 5 minutes while it stays tripped. `GET /api/alarms` gives the current state of every alarm and when it last tripped, so you don't have to rebuild it from events.

## Refresh mask

The refresh mask picks which parts are collected on each tick: `cpu`, `memory`, `disks`, `networks`, `temperatures`, `gpus`. Turning off the parts you don't need makes each tick cheaper.

## Reading

See [API Reference → System Resources](API-Reference#system-resources) for every endpoint and response. The main ones:

| Endpoint | Returns |
| --- | --- |
| `GET /api/system` | The full snapshot, with health |
| `GET /api/alarms` | Every alarm's state |
| `GET /api/resources/thresholds` | The current thresholds |
| `GET /api/resources/refresh-mask` | The current refresh mask |

`/api/cpu`, `/api/memory`, `/api/disks`, `/api/networks`, `/api/gpus`, `/api/battery`, `/api/host-info` and `/api/temperatures` return one part each.

## Commands

Start the server with `--system-resources --allow-system-resources-commands`. Commands always need a [login](Authentication).

| Command | Endpoint |
| --- | --- |
| Set the alarm thresholds | `POST /api/resources/thresholds` |
| Set the refresh mask | `POST /api/resources/refresh-mask` |
| Pause, resume or re-pace polling | `POST /api/resources/poll/{pause,resume,interval}` |

Thresholds are percentages. Values outside 0–100 are refused with `400`.

## Events

`resources.initial_snapshot`, `resources.tick`, `resources.cpu_threshold_exceeded`, `resources.memory_threshold_exceeded`, `resources.disk_threshold_exceeded`, `resources.battery_low`, `resources.battery_state_changed`, `resources.command_executed`. See [Events](Events#system-resources) for their fields.

# Process Tracker

The process tracker watches one or more **root processes** and their whole child tree: what each process is, its state, CPU, memory and disk use. It can also keep a list of the machine's busiest processes.

```bash
knightwatch --pid <PID>                      # track one tree
knightwatch --pid <PID1> --pid <PID2>        # track several
knightwatch --top-processes                  # the 5 busiest processes
knightwatch --top-processes --limit-processes 10
```

| | |
| --- | --- |
| Default interval | 2 seconds |
| Started by | `--pid`, `--top-processes`, or `--allow-process-commands` (which lets you add trees at runtime) |

## What it reports

- **Trees** — for each root: the root process, its live children, the child count, and a `work_done` flag.
- **Process state** — `running`, `sleeping`, `gone`, or any other string the OS reports.
- **Linux extras** — working directory, command line, open file descriptors and I/O stats.
- **Top processes** — the busiest processes on the machine, sorted by `cpu`, `memory` or `disk`.

### Work-done detection

`work_done` turns `true` once every child of a tracked root has exited. The root itself may still be running. This is handy for "tell me when the build finishes" — watch for the `process.work_complete` event, or poll `GET /api/process/is-done/<PID>`.

## Reading

See [API Reference → Process Tracker](API-Reference#process-tracker) for every endpoint and response. The main ones:

| Endpoint | Returns |
| --- | --- |
| `GET /api/root_pids` | Tracked root PIDs |
| `GET /api/process/trees` | Every tracked tree |
| `GET /api/process/<PID>` | One tree |
| `GET /api/process/status/<PID>` | A small summary: root alive, child count, `work_done` |
| `GET /api/top-processes?sort=cpu&limit=5` | The busiest processes |

## Commands

Start the server with `--allow-process-commands`. These act on real processes, and always need a [login](Authentication).

| Command | Endpoint |
| --- | --- |
| Send a signal to a process | `POST /api/process/kill/<PID>` |
| Kill a root and its whole subtree | `POST /api/process/kill-tree/<PID>` |
| Start tracking a root | `POST /api/process/track/<PID>` |
| Stop tracking a root | `POST /api/process/untrack/<PID>` |
| Pause, resume or re-pace polling | `POST /api/process/poll/{pause,resume,interval}` |

### Signals

| Signal | Value | Platforms |
| --- | --- | --- |
| Kill | `kill` | All |
| Interrupt | `int` | Unix |
| Stop (pause) | `stop` | Unix |
| Continue | `cont` | Unix |
| Terminate | `term` | Unix |

On Windows only `kill` is supported; other signals answer `400`. `GET /api/supported-signals` lists what the server's platform accepts. Kill-tree always sends `kill`.

## Events

`process.initial_snapshot`, `process.children_appeared`, `process.children_exited`, `process.all_children_gone`, `process.root_exited`, `process.work_complete`, `process.process_killed`, `process.command_executed`. See [Events](Events#process-tracker) for their fields.

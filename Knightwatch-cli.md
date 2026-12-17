# knightwatch-cli (`kwctl`)

`kwctl` is a command-line client for a Knightwatch server, local or remote. It talks to the [HTTP API](API-Reference), so every read and command the server offers is one `kwctl` subcommand away — handy for scripts and quick checks.

## Install

See [Installation](https://github.com/YofaGh/knightwatch#installation) and pass `--package knightwatch-cli` (shell) or `-Package knightwatch-cli` (PowerShell).

## Connecting

```bash
kwctl health                                   # the local server
kwctl --url http://192.168.1.10:8083 system    # a remote one
```

| Option | Env var | Default |
| --- | --- | --- |
| `--url`, `-u` | `KW_URL` | `http://127.0.0.1:8083` |
| `--token`, `-t` | `KW_TOKEN` | none |

### Signing in

Commands always need a login; reads need one only when the server runs with `--enable-auth`. See [Authentication](Authentication).

```bash
kwctl login -u alice -p secret     # prints a session token
export KW_TOKEN=<token>
kwctl kill-process 1234
kwctl logout
```

A wrong password says so, and too many failures say to wait (the server locks the address out for 15 minutes). Any other `401` means you aren't signed in or the session expired: log in again and pass the new token.

## Interactive mode

```bash
kwctl interactive
```

A shell that runs the same commands without the `kwctl` prefix, with tab completion and history hints. `login` inside it keeps the token for the rest of the session. `help` or `?` lists commands; `exit`, `quit` or `q` leaves.

## Live events

```bash
kwctl watch                 # every stream
kwctl watch docker          # one stream: screen, process, resources, systemd, docker
kwctl watch resources --ticks
```

Prints [events](Events) as they happen, until Ctrl+C. `--ticks` includes [tick events](Events#tick-events).

## Updating

`kwctl update` downloads the latest kwctl release, checks it against the release's `.sha256`, and replaces the binary. It also works inside interactive mode. Homebrew installs are refused with a hint to run `brew upgrade YofaGh/tap/knightwatch-cli`.

At most once a day kwctl checks GitHub in the background while a command runs, and prints one line to stderr when a newer kwctl is out. It stays quiet when stderr isn't a terminal (scripts, pipes) and never installs on its own. Set `KW_NO_UPDATE_CHECK` to turn the check off.

## Commands

Each command maps to one [API endpoint](API-Reference). A command that belongs to a monitor fails if the monitor is off, and control commands fail unless their `--allow-*-commands` flag is on (see [Configuration → Commands](Configuration#commands)). `kwctl <command> --help` shows every argument.

### General

| Command | Does |
| --- | --- |
| `health` | Server health |
| `info` | Version and which monitors are on |
| `shutdown` | Stop the server (needs `--enable-shutdown`) |
| `login -u <user> -p <password>` | Sign in and print the token |
| `logout` | End the session |
| `update` | Update kwctl itself to the latest release (not the server) |

### Screen capture

| Command | Does |
| --- | --- |
| `screenshot` | Save a PNG per monitor to the current folder (`screenshot_<monitor>_<timestamp>.png`) |
| `screen-capture-poll-status` | Poll state |
| `screen-poll-pause`, `screen-poll-resume`, `screen-poll-interval <ms>` | Poll control |

### Process tracker

| Command | Does |
| --- | --- |
| `root-pids` | Tracked root PIDs |
| `process-trees` | Every tracked tree |
| `process-tree <root_pid>` | One tree |
| `process-root <root_pid>`, `process-children <root_pid>` | A tree's root or children |
| `process-status <root_pid>`, `process-is-done <root_pid>` | Whether a tree is still working |
| `top-processes [--sort cpu\|memory\|disk] [--limit N]` | Top processes |
| `supported-signals` | Signals this server accepts |
| `process-tracker-poll-status` | Poll state |
| `kill-process <pid> [--signal term]` | Send a [signal](Process-Tracker#signals) |
| `kill-tree <root_pid>` | Kill a whole tree |
| `track-pid <pid>`, `untrack-pid <pid>` | Start or stop tracking |
| `process-poll-pause`, `process-poll-resume`, `process-poll-interval <ms>` | Poll control |

### System resources

| Command | Does |
| --- | --- |
| `system` | Full snapshot |
| `cpu`, `memory`, `disks`, `networks`, `gpus`, `battery`, `temperatures`, `host-info` | One part |
| `alarms` | Active alarms |
| `system-resources-thresholds`, `system-resources-refresh-mask` | Current settings |
| `system-resources-poll-status` | Poll state |
| `set-thresholds --cpu-warn N --memory-warn N --disk-warn N --battery-low N` | Set all four thresholds (0–100) |
| `set-refresh-mask [--cpu] [--memory] [--disks] [--networks] [--temperatures] [--gpus]` | Choose what to collect; parts you leave out are turned off |
| `resources-poll-pause`, `resources-poll-resume`, `resources-poll-interval <ms>` | Poll control |

### Systemd

Linux only.

| Command | Does |
| --- | --- |
| `systemd` | Every unit |
| `unit <name>` | One unit |
| `units-by-state <state>` | Units in an active state, e.g. `active`, `failed` |
| `failed-units` | Failed units |
| `systemd-poll-status` | Poll state |
| `control-unit <name> [--action start\|stop\|restart\|reload]` | Control a unit (default `start`) |
| `systemd-poll-pause`, `systemd-poll-resume`, `systemd-poll-interval <ms>` | Poll control |

### Docker

`<container>` is a full ID, a name, or a unique ID prefix.

| Command | Does |
| --- | --- |
| `docker-containers` | Every container |
| `container <container>` | One container |
| `top-containers [--sort cpu\|memory] [--limit N]` | Top containers |
| `docker-tracker-poll-status` | Poll state |
| `start-container`, `pause-container`, `unpause-container` `<container>` | Container actions |
| `stop-container <container> [--timeout-secs N]`, `restart-container <container> [--timeout-secs N]` | Stop or restart, with a grace period |
| `kill-container <container> [--signal SIG]` | Send a signal |
| `docker-poll-pause`, `docker-poll-resume`, `docker-poll-interval <ms>` | Poll control |

There is no history command yet; use [`GET /api/history`](API-Reference#get-apihistory), the [dashboard](Dashboard#events) or the [TUI](Knightwatch-tui#events).

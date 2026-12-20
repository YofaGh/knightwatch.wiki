# knightwatch-tui (`kwtui`)

`kwtui` is a full-screen terminal client for a Knightwatch server, local or remote. It shows the same pages as the [dashboard](Dashboard) — overview, machine, workloads, screens, events and settings — and runs commands from the keyboard or mouse. It talks to the [HTTP API](API-Reference).

## Install

See [Installation](https://github.com/YofaGh/knightwatch#installation) and pass `--package knightwatch-tui` (shell) or `-Package knightwatch-tui` (PowerShell).

## Starting

```bash
kwtui
KW_URL=http://192.168.1.10:8083 kwtui
```

| Env var | Meaning | Default |
| --- | --- | --- |
| `KW_URL` | The server address shown on the connect screen | `http://127.0.0.1:8083` |
| `KW_TOKEN` | A session token from `kwctl login` or `POST /api/login` | none |
| `KW_NO_UPDATE_CHECK` | Set to anything to skip the update check at startup | unset |

`kwtui` opens on a **connect** screen with the URL filled in: edit it if needed and press Enter. Besides `--version` (`-V`), `kwtui update` updates kwtui itself to the latest release (checked against the release's `.sha256`) and exits; it doesn't update the server. Homebrew installs are refused with a hint to run `brew upgrade YofaGh/tap/knightwatch-tui`.

At startup kwtui checks GitHub once for a newer kwtui. When there is one, the top line shows `kwtui 2.1.0 available` and the Settings page's **Update kwtui** row shows both versions. Nothing is installed until you ask.

If the server runs with `--enable-auth`, a **sign-in** screen follows. Without it you can browse straight away, and sign in later with Ctrl+L when you want to run a command (commands always need a login — see [Authentication](Authentication)). If your session expires, the sign-in screen comes back.

## Pages

Pages for monitors that are off are hidden.

| # | Page | Shows | Needs |
| --- | --- | --- | --- |
| 1 | **Overview** | CPU, memory, disk and network figures, a *Needs attention* list, the latest events and a summary of this machine | |
| 2 | **Machine** | Host, CPU, memory, disks, network, battery and thermals, with history sparklines and active alarms | `--system-resources` |
| 3 | **Workloads** | Containers, services and processes, one list at a time, with a detail panel and actions | `--docker`, `--systemd`, or the process tracker |
| 4 | **Screens** | A large view of one monitor plus the others beside it | not `--blind` |
| 5 | **Events** | [Event history](Event-History), newest first, loading more as you scroll | |
| 6 | **Settings** | Poll pause and interval per monitor, thresholds, refresh mask, sign in or out, shutdown | |

Screenshots use your terminal's graphics protocol when it has one, and Unicode half-blocks otherwise.

## Keys

The mouse works too: click tabs, rows and monitors, and scroll lists. Press `?` on any page for its keys.

### Everywhere

| Key | Action |
| --- | --- |
| `1`–`6`, Tab, Shift+Tab | Change page |
| Esc | Go back or close |
| `?` | Help |
| Ctrl+L | Sign in |
| Ctrl+O | Sign out |
| `q`, Ctrl+C | Quit |

### Overview

| Key | Action |
| --- | --- |
| ↑ ↓, `j` `k` | Move through *Needs attention* |
| Enter | Open the item |

### Machine

| Key | Action |
| --- | --- |
| ↑ ↓, `j` `k` | Scroll |
| PgUp, PgDn, Home, End | Scroll further |

### Workloads

| Key | Action |
| --- | --- |
| ← → | Switch between containers, services and processes |
| ↑ ↓, `j` `k` | Move |
| `/` | Search; Enter keeps the filter, Esc clears it |
| `f`, `u` | Services: filter by state, by type |
| `t` | Processes: switch between Tracked and Top |
| `w` | Tracked processes: track a process by its PID |
| `c` `m` `d` | Top processes: sort by CPU, memory or disk |
| `[` `]`, `0` | Top processes: fewer or more rows, or all |
| Enter | Open the item |

In an open item, pick an action with ↑ ↓ and Enter, or press its letter. Stop, kill and restart ask for confirmation. PgUp and PgDn scroll long details; Esc goes back.

### Screens

| Key | Action |
| --- | --- |
| ← →, click | Change the large monitor |

### Events

| Key | Action |
| --- | --- |
| ← → | Change the source |
| `r` | Change the range: 1 hour, 24 hours, 7 days, 30 days |
| `/` | Search |
| Enter | Show an event's details |
| PgUp, PgDn | Page |

### Settings

| Key | Action |
| --- | --- |
| ↑ ↓, `j` `k`, PgUp, PgDn | Move |
| Space | Pause or resume a monitor, or toggle a refresh-mask item |
| `+` `-` | Change a poll interval by 500 ms |
| Enter | Edit a threshold, sign in or out, shut down, or update kwtui |
| Esc | Cancel a threshold edit |

Changing settings needs a login and the monitor's `--allow-*-commands` flag (see [Configuration → Commands](Configuration#commands)); shutdown needs `--enable-shutdown`. **Update kwtui** needs nothing; restart kwtui afterwards to run the new version.

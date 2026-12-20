# Dashboard

Knightwatch serves a web dashboard on the same address as the API: open <http://localhost:8083> once the server is running. It needs nothing else installed — the dashboard is built into the release binary.

```bash
knightwatch --system-resources --docker
# then open http://localhost:8083
```

`--no-dashboard` turns it off and leaves the API. With `--host 0.0.0.0` it is reachable from other machines; see [Configuration → Network](Configuration#network) and use `--enable-auth` if you do.

## Signing in

If the server runs with `--enable-auth`, the dashboard opens on a sign-in page. Without it you can browse straight away and sign in from **Settings** when you want to run a command (commands always need a login — see [Authentication](Authentication)). The session token is kept for the browser tab only, so closing the tab signs you out of that tab.

## Pages

Pages for monitors that are off are hidden. Every page has its own link (for example `#workloads/containers/web`), so you can bookmark or share a view.

| Page | Shows | Needs |
| --- | --- | --- |
| **Overview** | CPU, memory, disk and network at a glance, what needs attention, the latest events and a summary of this machine | |
| **Machine** | Host, CPU, memory, disks, network, GPUs, battery and thermals, with recent history and active alarms | `--system-resources` |
| **Workloads** | Containers, services and processes, with a detail view and actions for each | `--docker`, `--systemd`, or the [process tracker](Process-Tracker) |
| **Screens** | Live screenshots of every monitor | not `--blind` |
| **Events** | [Event history](Event-History) | |
| **Settings** | Poll pause and interval per monitor, thresholds, refresh mask, sign in or out, updates, shutdown | |

### Updates

The **Updates** panel on Settings shows the running knightwatch version and whether a newer release is out; the Settings link in the sidebar is marked when one is. Signed in, you can:

- press **Update knightwatch** to install the newest release on the server's machine (as `knightwatch update` does), then restart knightwatch to run it;
- turn **Check for updates automatically** on or off (saved as `update_check` in [`config.toml`](Configuration#config-file)).

Signed out, the panel says to sign in or run `knightwatch update` on the machine. If the server has no login at all (started without `--enable-auth` and without any command flag), it says updating from here needs `--enable-auth`.

### Workloads

| Tab | What you can do |
| --- | --- |
| Containers | Start, stop, restart, kill, pause and unpause |
| Services | Filter by state and type; start, stop, restart and reload units |
| Processes | Tracked trees and top processes; open a process to signal it, kill its tree, or track and untrack it. The Tracked list also takes a PID to track any process |

Actions only work when their `--allow-*-commands` flag is on (see [Configuration → Commands](Configuration#commands)), and kills ask for confirmation first.

### Events

Browse the server's history by source, time range and page size. You can:

- **Download** the current results as JSON or CSV.
- **Upload** a downloaded file to view it again, filter it and download the filtered result — handy for reading a log from another machine.

Old links to `#system`, `#processes`, `#systemd`, `#docker` and `#history` still work and open the matching new page.

## Development

The source is in `dashboard/` (Svelte 5 and Vite). A debug build of the server (`cargo run`) runs `npm run dev` in `dashboard/` and proxies to it, so changes show up live; a release build embeds the built files.

```bash
cd dashboard
npm install
npm test
npm run build
```

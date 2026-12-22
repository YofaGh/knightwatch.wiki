# Socket

Besides HTTP, Knightwatch offers a persistent, two-way socket over **raw TCP** or **WebSocket**. One connection can log in, run queries and commands, and receive live events.

Both are off by default and independent of each other and of the HTTP API (they work with `--no-api`).

```bash
knightwatch --system-resources --tcp-socket                 # TCP on 127.0.0.1:8084
knightwatch --system-resources --ws-socket                  # WebSocket on 127.0.0.1:8085
knightwatch --pid <PID> --tcp-socket --tcp-port 9000 --ws-socket --ws-port 9001
```

See [Configuration → Network](Configuration#network) for the host and port flags. Traffic is **not encrypted**; on untrusted networks, keep it on localhost, use `--enable-auth`, and put it behind a [TLS proxy](Reverse-Proxy) or VPN.

The Rust client in `kw-clients` (`SocketClient`) implements everything on this page. All message types live in `kw_types::socket`.

## Wire format

Every message is a **frame**: a 4-byte big-endian length, then that many bytes of UTF-8 JSON.

```
+-----------------------+------------------------------+
| length (u32, BE)      | JSON body (length bytes)     |
+-----------------------+------------------------------+
```

The body is a `Frame` envelope:

```json
{ "id": 7, "message": { "Query": { "query": "SystemSnapshot" } } }
```

- `id` is chosen by the client. The server copies it onto the reply, so you can match replies to requests. Pushes the server sends on its own (events, `LoggedOut` when your user is removed) have `"id": null`.
- `message` is a `SocketMessage`, serialized with serde's default enum format: a bare string for unit variants (`"Handshake"`), or `{ "Variant": { …fields } }`.
- Frames larger than **16 MiB** are refused and the connection is closed.

### WebSocket

The WebSocket carries the **same frames** inside **binary** messages. Treat it as a byte stream: one frame may arrive split across several WebSocket messages, so buffer and reassemble using the length prefix. Text messages are not supported.

## Connecting

1. The server sends `Handshake`.
2. The client answers `HandshakeResponse`. Anything else closes the connection.
3. The client may now send messages.

## Client messages

| Message | Purpose |
| --- | --- |
| `Action { action }` | Session operations: log in, log out, shut down, event preferences |
| `Query { query }` | Read state |
| `Command { command }` | Change state |

## Server messages

| Message | Meaning |
| --- | --- |
| `QueryResponse { response }` | The answer to a query |
| `CommandResponse { success, err, response }` | The result of a command |
| `Event { event }` | A live [event](Events) |
| `AuthenticationSucceed` | Login accepted |
| `AuthenticationFailed { reason }` | Login refused: `WrongCredentials`, `TooManyAttempts` or `InternalServerError` |
| `AlreadyAuthenticated` | This connection is already logged in |
| `LoggedOut` | Logged out — in reply to `Logout`, or pushed when your user is removed from `users.json` |
| `NotLoggedIn` | `Logout` on a connection that wasn't logged in |
| `Unauthorized` | This request needs a login |
| `ShuttingDown` | Shutdown accepted |
| `ShutdownNotEnabled` | The server wasn't started with `--enable-shutdown` |
| `SetEventPreferences` | Event preferences updated |
| `InvalidMessage` | The frame could not be understood |

## Authentication

The socket uses the same users as everything else. See [Authentication](Authentication).

| Request | Needs |
| --- | --- |
| Actions, `Info` query | Nothing |
| Other queries, events | A login, only with `--enable-auth` |
| Commands | A login, always |
| `Shutdown` action | `--enable-shutdown` and a login, always |

Failed logins count toward the same [5-per-15-minutes limit](Authentication#failed-logins) as HTTP.

## Actions

| Action | Description |
| --- | --- |
| `Login { username, password }` | Log the connection in |
| `Logout` | Log it out |
| `Shutdown` | Shut the server down |
| `SetEventPreferences { events_enabled, ticks_enabled }` | Turn events or [tick events](Events#tick-events) on or off for this connection. Omitted fields stay as they are |

A new connection has events **on** and ticks **off**.

## Queries

Each is answered with the `QueryResponse` variant of the same name. The data matches the [HTTP endpoint](API-Reference) for the same thing.

| Monitor | Queries |
| --- | --- |
| Common | `Info`, `History` (same filters as [`/api/history`](Event-History#querying)) |
| Screen Capture | `Screenshots`, `ScreenCapturePollStatus` |
| Process Tracker | `RootPids`, `Root`, `Children`, `IsProcessDone`, `ProcessTree`, `AllProcessTrees`, `ProcessStatus`, `TopProcesses`, `ProcessTrackerPollStatus` |
| System Resources | `SystemSnapshot`, `Cpu`, `Memory`, `Disks`, `Networks`, `Gpus`, `Battery`, `HostInfo`, `Temperatures`, `Alarms`, `Thresholds`, `RefreshMask`, `SystemResourcesPollStatus` |
| Systemd | `SystemdSnapshot`, `Unit`, `UnitsByActiveState`, `FailedUnits`, `SystemdPollStatus` |
| Docker | `ListContainers`, `Container`, `TopContainers`, `DockerTrackerPollStatus` |

## Commands

Each is answered with a `CommandResponse`. A command only works when its `--allow-*-commands` flag is on.

| Monitor | Commands |
| --- | --- |
| Screen Capture | `ScreenCapturePollInterval`, `ScreenCapturePollPause`, `ScreenCapturePollResume` |
| Process Tracker | `KillProcess`, `KillTree`, `TrackPid`, `UntrackPid`, `ProcessTrackerPollInterval`, `ProcessTrackerPollPause`, `ProcessTrackerPollResume` |
| System Resources | `SetThresholds`, `SetRefreshMask`, `SystemResourcesPollInterval`, `SystemResourcesPollPause`, `SystemResourcesPollResume` |
| Systemd | `ControlUnit`, `SystemdPollInterval`, `SystemdPollPause`, `SystemdPollResume` |
| Docker | `StopContainer`, `KillContainer`, `StartContainer`, `RestartContainer`, `PauseContainer`, `UnpauseContainer`, `DockerTrackerPollInterval`, `DockerTrackerPollPause`, `DockerTrackerPollResume` |

## Events

Every connection with events on receives every event from every running monitor, wrapped in `Event`. With `--enable-auth`, only logged-in connections receive them. See [Events](Events).

## Example session

```
server → Handshake
client → HandshakeResponse
client → {id: 1} Action(Login { username, password })
server → {id: 1} AuthenticationSucceed
client → {id: 2} Query(SystemSnapshot)
server → {id: 2} QueryResponse(SystemSnapshot { … })
client → {id: 3} Action(SetEventPreferences { ticks_enabled: true })
server → {id: 3} SetEventPreferences
server → {id: null} Event { … }        (whenever something happens)
client → {id: 4} Command(TrackPid { pid: 1234 })
server → {id: 4} CommandResponse { success: true, … }
```

## Notes

- Each client has its own outgoing queue, so a slow client doesn't hold up others. If a client's queue is full, events for it are dropped.
- If a read or write fails, the connection is closed.

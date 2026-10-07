# Socket

Knightwatch can expose a persistent, bidirectional socket interface alongside the HTTP API. Clients connect over **raw TCP** or **WebSocket**, exchange length-prefixed JSON messages, and can run queries, send commands, and receive live events over a single connection.

Both transports are disabled by default and can be enabled independently.

## Usage

```bash
# Enable the TCP socket
knightwatch --system-resources --tcp-socket

# Enable the WebSocket server
knightwatch --system-resources --ws-socket

# Enable both, with custom bind addresses
knightwatch --pid <PID> --tcp-socket --tcp-host 127.0.0.1 --tcp-port 9000 --ws-socket --ws-host 127.0.0.1 --ws-port 9001
```

| Flag              | Description                              |
| ----------------- | ---------------------------------------- |
| `--tcp-socket`    | Enable the TCP socket server             |
| `--tcp-host <H>`  | Host address for the TCP socket server   |
| `--tcp-port <P>`  | Port for the TCP socket server           |
| `--ws-socket`     | Enable the WebSocket server              |
| `--ws-host <H>`   | Host address for the WebSocket server    |
| `--ws-port <P>`   | Port for the WebSocket server            |

> The socket servers do not depend on the HTTP API. They can run alongside it, or with `--no-api`.

## Wire Protocol

Every message is a JSON-serialized `SocketMessage`, framed as:

```
+----------------------+---------------------------+
| length (4 bytes, BE) | JSON payload (length bytes)|
+----------------------+---------------------------+
```

- `length` is an unsigned 32-bit integer in **big-endian** byte order and covers only the JSON payload.
- The payload is UTF-8 JSON. Message and payload types are defined in the `kw_types::socket` module (`SocketMessage`, `SocketAction`, `SocketQuery`, `SocketCommand`, and their response types).

### WebSocket

The WebSocket transport carries the **same framing** inside **binary** WebSocket messages. The server treats the WebSocket as a byte stream, so a client should:

- Send each frame (4-byte length + JSON) as a binary message.
- When reading, buffer incoming binary messages and reassemble frames using the length prefix. A single frame may be split across several WebSocket messages (the server writes the length prefix and the payload separately).

Text messages are not supported.

### Handshake

Immediately after connecting, the server sends a `Handshake` message. The client must reply with `HandshakeResponse`. Any other reply closes the connection. Only after the handshake completes is the client registered and able to send messages.

## Message Types

Messages sent by the client:

| Message    | Purpose                                                          |
| ---------- | ---------------------------------------------------------------- |
| `Action`   | Session-level operations: login, logout, shutdown, preferences   |
| `Query`    | Read-only requests for state                                     |
| `Command`  | State-changing operations (kill, track, control units, ...)      |

Messages sent by the server:

| Message                   | Meaning                                                           |
| ------------------------- | ----------------------------------------------------------------- |
| `QueryResponse`           | Result of a `Query`                                               |
| `CommandResponse`         | Result of a `Command`, with `success`, optional `err`, and details|
| `Event`                   | A live event pushed from a subsystem                              |
| `AuthenticationSucceed`   | Login accepted                                                    |
| `AuthenticationFailed`    | Login rejected (reason: wrong credentials)                        |
| `AlreadyAuthenticated`    | Login attempted on an authenticated connection                    |
| `Unauthorized`            | The request requires authentication                               |
| `ShuttingDown`            | Shutdown accepted                                                 |
| `ShutdownNotEnabled`      | Server was not started with `--enable-shutdown`                   |
| `SetEventPreferences`     | Acknowledges updated event preferences                            |

## Authentication

Authentication uses the same users as the HTTP API (see [Authentication](Authentication)). Send a `Login` action with `username` and `password`.

| Operation                  | Requirement                                                  |
| -------------------------- | ------------------------------------------------------------ |
| `Info` query               | Never requires authentication                                |
| Other queries              | Authentication required only if `--enable-auth` is set       |
| Commands                   | **Always** require authentication                            |
| Events                     | Only delivered to authenticated clients                      |
| `Shutdown` action          | Requires `--enable-shutdown`, plus authentication if `--enable-auth` is set |

Unauthorized requests receive an `Unauthorized` message. `Logout` clears the session on the connection.

## Actions

| Action                                       | Description                                                     |
| -------------------------------------------- | --------------------------------------------------------------- |
| `Login { username, password }`               | Authenticate the connection                                     |
| `Logout`                                     | Clear authentication                                            |
| `Shutdown`                                   | Shut down Knightwatch (requires `--enable-shutdown`)            |
| `SetEventPreferences { events_enabled, ticks_enabled }` | Toggle event delivery for this connection. Both fields are optional; omitted fields stay unchanged |

By default a client has events **enabled** and tick events **disabled**.

## Queries

| Subsystem        | Queries                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Common           | `Info`, `History`                                                                                                                    |
| Screen Capture   | `Screenshots`, `ScreenCapturePollStatus`                                                                                             |
| Process Tracker  | `RootPids`, `Root`, `Children`, `IsProcessDone`, `ProcessTree`, `AllProcessTrees`, `ProcessStatus`, `TopProcesses`, `ProcessTrackerPollStatus` |
| System Resources | `SystemSnapshot`, `Cpu`, `Memory`, `Disks`, `Networks`, `Gpus`, `Battery`, `HostInfo`, `Temperatures`, `Alarms`, `Thresholds`, `RefreshMask`, `SystemResourcesPollStatus` |
| Systemd          | `SystemdSnapshot`, `Unit`, `UnitsByActiveState`, `FailedUnits`, `SystemdPollStatus`                                                  |
| Docker           | `ListContainers`, `Container`, `TopContainers`, `DockerTrackerPollStatus`                                                            |

Each query is answered with a `QueryResponse` of the matching variant.

## Commands

All commands require authentication and are answered with a `CommandResponse`.

| Subsystem        | Commands                                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------------------------- |
| Screen Capture   | `ScreenCapturePollInterval`, `ScreenCapturePollPause`, `ScreenCapturePollResume`                                      |
| Process Tracker  | `KillProcess`, `KillTree`, `TrackPid`, `UntrackPid`, `ProcessTrackerPollInterval`, `ProcessTrackerPollPause`, `ProcessTrackerPollResume` |
| System Resources | `SetThresholds`, `SetRefreshMask`, `SystemResourcesPollInterval`, `SystemResourcesPollPause`, `SystemResourcesPollResume` |
| Systemd          | `ControlUnit`, `SystemdPollInterval`, `SystemdPollPause`, `SystemdPollResume`                                         |
| Docker           | `StopContainer`, `KillContainer`, `StartContainer`, `RestartContainer`, `PauseContainer`, `UnpauseContainer`, `DockerTrackerPollInterval`, `DockerTrackerPollPause`, `DockerTrackerPollResume` |

## Events

Authenticated clients receive the same events as the [SSE streams](API-Reference#sse-streams) and [Webhooks](Webhooks), wrapped in an `Event` message. See [Events](Events) for the full list.

- Events from all enabled subsystems (screen capture, process tracker, system resources, systemd, Docker) are broadcast to every connected client with events enabled.
- Tick events are only sent to clients that have enabled them via `SetEventPreferences { ticks_enabled: true }`.

## Example Session

```
server -> Handshake
client -> HandshakeResponse
client -> Action(Login { username, password })
server -> AuthenticationSucceed
client -> Query(SystemSnapshot)
server -> QueryResponse(SystemSnapshot { ... })
client -> Action(SetEventPreferences { ticks_enabled: true })
server -> SetEventPreferences
server -> Event { ... }      (pushed whenever something happens)
client -> Command(TrackPid { pid: 1234 })
server -> CommandResponse { success: true, ... }
```

## Notes

- A connection is dropped if a read or write fails; the server then closes both halves of the stream (waiting up to 5 seconds for in-flight tasks).
- Outgoing messages are queued per client, so slow clients do not block the server's processing of other clients' requests, although event broadcasts wait for each delivery to complete.
- Exposing the socket on `0.0.0.0` makes it reachable from the network. Traffic is **not encrypted**; use `--enable-auth`, bind to `127.0.0.1`, or place it behind a TLS-terminating proxy or VPN.

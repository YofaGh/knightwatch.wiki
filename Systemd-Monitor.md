# Systemd Monitor

> **Linux only.** The `--systemd` and `--allow-systemd-commands` flags exist only in Linux builds.

The systemd monitor reads every unit from systemd over D-Bus: its type, load state, active and sub state, description, main PID, memory, CPU time and restart count. It reports when units fail, recover, appear or disappear.

```bash
knightwatch --systemd
```

| | |
| --- | --- |
| Default interval | 5 seconds |
| Unit types | `service`, `socket`, `target`, `timer`, `mount`, `device`, `other` |
| Active states | `active`, `reloading`, `inactive`, `failed`, `activating`, `deactivating`, `maintenance`, `refreshing` |

## Reading

See [API Reference → Systemd](API-Reference#systemd) for responses.

| Endpoint | Returns |
| --- | --- |
| `GET /api/systemd` | Every unit, with active, failed and inactive counts |
| `GET /api/unit/<name>` | One unit, e.g. `nginx.service` |
| `GET /api/units/<state>` | Units in one active state |
| `GET /api/failed_units` | Failed units |

## Commands

Start the server with `--systemd --allow-systemd-commands`. Commands always need a [login](Authentication).

| Command | Endpoint |
| --- | --- |
| Start, stop, restart or reload a unit | `POST /api/systemd/control-unit` |
| Pause, resume or re-pace polling | `POST /api/systemd/poll/{pause,resume,interval}` |

A unit command answers once systemd reports the job `done`, or with an error if the job fails, is replaced, or takes longer than 30 seconds.

### How unit control stays unprivileged

Controlling units needs root, but Knightwatch runs as a normal user. The first time a unit command is needed, it starts a small helper, `kw-systemd-helper`, through `pkexec` (or `sudo` under WSL):

- The helper is the **only** privileged process, and it only relays `StartUnit`, `StopUnit`, `RestartUnit` and `ReloadUnit` to systemd.
- Server and helper talk over a Unix socket (`$XDG_RUNTIME_DIR/knightwatch/systemd-helper-<pid>.sock`, mode `0600`) with newline-delimited JSON.
- The helper checks the caller's UID with `SO_PEERCRED` and refuses anyone but the server that started it.
- The helper watches the server and exits (removing its socket) when the server dies.
- You authenticate once per server run, at the polkit or sudo prompt. If you cancel it, unit commands return an error; the server keeps running.

The [Docker image](Docker-Image) has no helper: the container already runs as root, so the server sends unit commands to systemd itself over the mounted D-Bus socket, with no polkit prompt.

## Events

`systemd.initial_snapshot`, `systemd.tick`, `systemd.unit_failed`, `systemd.unit_recovered`, `systemd.unit_appeared`, `systemd.unit_disappeared`, `systemd.command_executed`. See [Events](Events#systemd) for their fields.

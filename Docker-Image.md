# Docker Image

The Knightwatch server is published as a Docker image, `yofagh/knightwatch`, for `linux/amd64` and `linux/arm64`. It monitors the **Linux host** it runs on, not the container: the compose file shares the host's processes, network, Docker socket and systemd with it.

**Linux hosts only.** Docker Desktop on Windows and macOS runs containers inside a VM, so the image would report that VM. Install the native server there instead (see the [README](https://github.com/YofaGh/knightwatch#installation)).

## Quick start

```bash
curl -LO https://raw.githubusercontent.com/YofaGh/knightwatch/master/docker-compose.yml
mkdir -p config data
curl -L https://raw.githubusercontent.com/YofaGh/knightwatch/master/crates/knightwatch/config.example.toml \
  -o config/config.toml
```

Edit `config/config.toml` and turn on what to watch under `[trackers]` (`system_resources`, `top_processes`, `docker`, `systemd`). Then:

```bash
docker compose up -d
docker compose logs -f
```

The dashboard is at `http://localhost:8083`. With no `config.toml` the server runs on the [defaults](Configuration#config-file).

The example above is from the latest code. For an older, pinned image, copy the example that ships inside it instead:

```bash
docker create --name kw-example yofagh/knightwatch:2.3.0
docker cp kw-example:/usr/share/knightwatch/config.example.toml config/config.toml
docker rm kw-example
```

## Settings

The image has no default flags: everything comes from `config.toml`, as described in [Configuration](Configuration#config-file). A flag would override the file, so if you add a `command:` to the compose file, keep it to what the file can't say.

Users, bot tokens and webhooks are set with the server's own commands, run inside the container:

```bash
docker compose exec knightwatch knightwatch users add <name>
docker compose exec knightwatch knightwatch config set telegram-token <token>
```

`users.json` is picked up while the server runs. Secrets are read at startup, so restart after changing them: `docker compose restart`.

## What the compose file sets up

| Setting | Why |
| --- | --- |
| `pid: host` | See the host's processes instead of the container's own |
| `network_mode: host` | See the host's network interfaces and traffic, and listen on the host's ports directly (no `ports:` mapping) |
| `cap_add: [SYS_PTRACE]` | Read host processes' working directory, open files and I/O. Without it those fields stay empty for every process, even root's |
| `./config:/etc/knightwatch` | `config.toml` and `secrets.json` |
| `./data:/var/lib/knightwatch` | `users.json` and [event history](Event-History) (`logs/`) |
| `/var/run/docker.sock` | The [Docker tracker](Docker-Tracker) and container commands |
| `/run/dbus/system_bus_socket` | The [Systemd monitor](Systemd-Monitor) and unit commands |

`./config` and `./data` sit next to the compose file and are created by the `mkdir` above. `secrets.json` holds your bot tokens: keep the folder private, and out of git if the compose file lives in a repository.

Drop the Docker socket or D-Bus mount if you don't use that tracker.

## Network access

Host networking means the ports in `config.toml` (API `8083`, TCP `8084`, WebSocket `8085`) are opened on the host itself, exactly as with a native install. If something else already uses one, change it in `config.toml`.

The API binds to `127.0.0.1` by default, so only the host can reach it. To reach it from other machines, set `host = "0.0.0.0"` under `[api]`, turn on `enable_auth`, and put a [TLS proxy](Reverse-Proxy) in front on untrusted networks. A proxy on the same host reaches it at `127.0.0.1`, so leave `host` alone there. See [Authentication](Authentication).

## Security

The container runs as root with the host's process list, the Docker socket, systemd and `SYS_PTRACE`. That is what monitoring the host needs, but it also means:

- The `[commands]` section lets signed-in users kill host processes, start and stop systemd units and control containers. Turn on only what you need, and always with `enable_auth`.
- The Docker socket alone is enough to take over the host. Anyone who can reach an unauthenticated knightwatch API with Docker commands on can do the same.
- `SYS_PTRACE` lets the container inspect any host process. Remove it from the compose file if you don't need process details; everything else keeps working.

## Updating

The server's own updater is off in the image: `knightwatch update`, `config set update-check` and the dashboard's update button all answer "running in a container: pull a new image instead". Update with:

```bash
docker compose pull
docker compose up -d
```

Tags: `latest` and each release version (for example `yofagh/knightwatch:2.3.0`). Pin a version in the compose file's `image:` line to control when you upgrade.

## Differences from a native install

- **Systemd unit control** talks to systemd directly over the mounted D-Bus socket. There is no `kw-systemd-helper` and no polkit prompt; the container is already root.
- **No screen capture.** The image is built without it.
- **No shell.** The image is [distroless](https://github.com/GoogleContainerTools/distroless): just the server, glibc and CA certificates. `docker compose exec knightwatch knightwatch …` works; `exec … sh` doesn't.
- **OS name** shows the image's (Debian), not the host's.
- **Disks** show the container's view of the filesystems.
- **Running as a non-root `user:`** is not supported.
- **Stopping:** `docker compose stop` sends `SIGINT`, the same as Ctrl+C, so the server shuts down its bots and sockets cleanly.

## Building it yourself

The compose file has `build: .`, so from a clone of the repository:

```bash
docker compose up -d --build
```

The build cross-compiles, so an arm64 image builds on an amd64 machine without emulating Rust (`docker buildx build --platform linux/arm64 .`). A local build is tagged `yofagh/knightwatch:latest`, and the next `docker compose pull` replaces it.

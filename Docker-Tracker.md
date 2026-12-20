# Docker Tracker

The Docker tracker connects to the local Docker daemon and follows every container: name, image, status, health check result, and resource use (CPU, memory, network, block I/O, PIDs). It reports containers appearing and disappearing, status and health changes, and OOM kills.

```bash
knightwatch --docker
```

| | |
| --- | --- |
| Default interval | 5 seconds |
| Daemon lost | Reconnects every 5 seconds |
| OOM kills | Taken from Docker's event stream, so they are reported even between polls |

The user running Knightwatch needs access to the Docker socket (for example, membership in the `docker` group on Linux).

This page is about Knightwatch watching your containers. To run Knightwatch itself in a container, see [Docker Image](Docker-Image).

## Reading

See [API Reference → Docker](API-Reference#docker) for responses.

| Endpoint | Returns |
| --- | --- |
| `GET /api/docker-containers` | Every container |
| `GET /api/container/<id_or_name>` | One container |
| `GET /api/top-containers?sort=cpu&limit=5` | Containers sorted by `cpu` or `memory` |

## Commands

Start the server with `--docker --allow-docker-commands`. These act on real containers, and always need a [login](Authentication).

| Command | Endpoint |
| --- | --- |
| Stop, with an optional grace period | `POST /api/docker/stop-container` |
| Send a signal | `POST /api/docker/kill-container` |
| Start | `POST /api/docker/start-container` |
| Restart, with an optional grace period | `POST /api/docker/restart-container` |
| Pause (freeze) | `POST /api/docker/pause-container` |
| Unpause | `POST /api/docker/unpause-container` |
| Pause, resume or re-pace polling | `POST /api/docker/poll/{pause,resume,interval}` |

Every lookup takes `id_or_name`: a full ID, a name, or an ID prefix (such as the 12-character short ID). A prefix that matches more than one container is refused.

## Events

`docker.initial_snapshot`, `docker.containers_appeared`, `docker.containers_disappeared`, `docker.container_status_changed`, `docker.container_health_changed`, `docker.container_oom_killed`, `docker.command_executed`. See [Events](Events#docker) for their fields.

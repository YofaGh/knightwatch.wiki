# Runtime Defaults

Knightwatch can store default values for CLI flags in `args.json`. This is useful when running as a systemd service, where you can't pass flags directly — set your defaults once, and they apply on every start.

**Priority (highest wins):** CLI flag → stored default → hardcoded default

## Setting a default

```bash
knightwatch config set-default system-resources true
knightwatch config set-default port 9000
knightwatch config set-default top-processes true
knightwatch config set-default limit-processes 10
```

## Reading a default

```bash
knightwatch config get-default system-resources
# system-resources = true (stored)

knightwatch config get-default docker
# docker = false (default, not stored)
```

## Clearing all defaults

```bash
knightwatch config clear-defaults
```

## Overriding at runtime

A CLI flag always wins over a stored default:

```bash
# stored default: system-resources = true
knightwatch --system-resources false   # overrides for this run only
```

## Available fields

All boolean flags and scalar flags except `--pid` and `--webhook` (those are always passed at runtime):

`host`, `port`, `enable-auth`, `no-api`, `no-dashboard`, `blind`, `telegram`, `with-webhook`, `top-processes`, `limit-processes`, `system-resources`, `systemd`, `docker`, `allow-process-commands`, `allow-screen-commands`, `allow-system-resources-commands`, `allow-systemd-commands`, `allow-docker-commands`
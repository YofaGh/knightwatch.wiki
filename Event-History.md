# Event History

Knightwatch persists the events emitted by its monitors to disk, so you can look back at what happened while nobody was watching. Useful for post-mortems, auditing, and catching up after a disconnect.


```bash
knightwatch --pid <PID> --system-resources --systemd --docker
```

If no monitor is enabled, there is nothing to record and the logger does not start.

### What Gets Recorded

Events from every enabled monitor are written to the same log:

- Screen capture
- Process tracker
- System resources
- Systemd
- Docker tracker

Periodic tick events are **not** stored, so the log only contains meaningful changes. See [Events](Events) for the full list of events and their `data` fields.

## Log Files

Events are written to the Knightwatch logs directory as one file per day, named by the event's date (the first 10 characters of its RFC 3339 timestamp):

```
knightwatch-events-2025-01-01.log
knightwatch-events-2025-01-02.log
```

Each line is a single JSON event (a `StoredEvent`, which includes a `timestamp`), appended as it happens.

Lines that cannot be parsed are skipped when reading, so a partially written or corrupted line never breaks a query.

## Retention

Daily files older than **30 days** are deleted automatically. Pruning runs once at startup and then every 24 hours. Files whose names don't match the `knightwatch-events-YYYY-MM-DD.log` pattern are never touched.

The retention period is currently fixed and not configurable.

## Querying History

History queries accept the following parameters, all optional:

| Parameter | Description                                                          |
| --------- | -------------------------------------------------------------------- |
| `since`   | Only return events at or after this RFC 3339 timestamp               |
| `until`   | Only return events at or before this RFC 3339 timestamp              |
| `limit`   | Maximum number of events to return                                   |

Additional filters supported by the query are applied to each event after the time range.

Results are returned **oldest to newest**.

### Limit Behavior

When `limit` is set, you always get the **most recent** `limit` matching events in the requested window, still ordered oldest to newest. Without `until`, Knightwatch reads files newest-first and stops as soon as it has enough events, so "latest N events" queries stay fast.

If the log directory doesn't exist yet, the result is simply empty.

### Granularity

Time-range filtering first narrows down which daily files are read (by date), then filters individual events. Querying a narrow window is cheap, while an unbounded query reads every retained file.

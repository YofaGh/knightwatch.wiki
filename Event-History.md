# Event History

Knightwatch saves the events its monitors emit to disk, so you can look back at what happened while nobody was watching — for post-mortems, audits, or catching up after a disconnect.

There is no flag: history records as soon as any monitor is on. [Tick events](Events#tick-events) are not saved, so the log only holds real changes.

## Log files

Events go to the `logs` folder in Knightwatch's data directory (see [file locations](Configuration#file-locations)), one file per UTC day:

```
knightwatch-events-2025-01-01.log
knightwatch-events-2025-01-02.log
```

Each line is one JSON event:

```json
{"event":"docker.container_oom_killed","timestamp":"2025-01-01T12:00:00Z","source":"DockerTracker","data":{"id":"c601…","name":"web"}}
```

This is the [event payload](Events#payload) without `version`, plus `source`. Lines that can't be parsed are skipped when reading, so a half-written line never breaks a query.

## Retention

Files older than **30 days** are deleted at startup and then every 24 hours. Files whose names don't match `knightwatch-events-YYYY-MM-DD.log` are never touched. The retention period is fixed.

## Querying

Query history with [`GET /api/history`](API-Reference#get-apihistory), the socket `History` query, the [dashboard](Dashboard) or the [TUI](Knightwatch-tui)'s Events page. All parameters are optional:

| Parameter | Meaning |
| --- | --- |
| `since` | Only events at or after this RFC 3339 time |
| `until` | Only events at or before this RFC 3339 time |
| `event` | Only this event name, e.g. `systemd.unit_failed` |
| `source` | Only this monitor: `ScreenCapture`, `ProcessTracker`, `SystemResources`, `Systemd`, `DockerTracker` |
| `limit` | At most this many events |

Results come back **oldest first**. With a `limit`, you get the **newest** `limit` matches in the window, still oldest first. Without `until`, the server reads files newest-first and stops once it has enough, so "the latest N events" stays fast.

Time bounds first pick which daily files to read, then filter events inside them. A narrow window is cheap; an unbounded query reads every kept file. If the log folder doesn't exist yet, the result is empty.

The [dashboard](Dashboard#events)'s Events page can also download results as JSON or CSV, and open a downloaded file again.

# Authentication

Knightwatch has one set of users. The same login works for the HTTP API, the dashboard, the TUI and CLI, the sockets, and (through a link token) the Telegram and Slack bots.

## What needs a login

| Request | Without `--enable-auth` | With `--enable-auth` |
| --- | --- | --- |
| `GET /api/health`, `GET /api/info`, socket `Info` query | open | open |
| Snapshots, history, SSE streams, socket events, bot menus | open | login |
| Commands (kill, restart, pause polling, thresholds, …) | **login** | **login** |
| Shutdown (needs `--enable-shutdown` too) | **login** | **login** |

Commands and shutdown always need a login. `--enable-auth` adds reads to that list. Logging in needs at least one user, so add one before you allow any command.

## Managing users

Users are stored in `users.json` (see [file locations](Configuration#file-locations)) with a bcrypt-hashed password. The running server reloads the file within a couple of seconds of a change. A removed user's sessions stop working; their socket connections are told with a `LoggedOut` message.

```bash
knightwatch users add <USERNAME>      # prompts for a password, prints a link token
knightwatch users remove <USERNAME>
knightwatch users list                # shows whether Telegram and Slack are linked
knightwatch users token <USERNAME>    # shows the current link token, or makes a new one
knightwatch users clear               # removes every user
```

## Logging in over HTTP

```http
POST /api/auth/login
Content-Type: application/json

{ "username": "admin", "password": "secret" }
```

```json
{ "token": "550e8400-e29b-41d4-a716-446655440000" }
```

Send the token on later requests as `Authorization: Bearer <token>`. `POST /api/auth/logout` ends the session.

| Status | Meaning |
| --- | --- |
| `200` | Logged in |
| `401` | Wrong username or password |
| `404` | No users are configured |
| `429` | Too many failed logins from this address (see below) |

The login routes exist whenever a login can be used: with `--enable-auth`, any `--allow-*-commands` flag, or `--enable-shutdown`.

### Sessions

A session ends after `--session-idle-timeout-mins` minutes without a request (default 30) or `--session-ttl-hours` hours after login (default 12), whichever comes first. Set either to `0` to turn that limit off. Requests with an expired token get `401`.

### Failed logins

After **5** failed logins from one IP address, logins from that address are refused for **15 minutes** from the latest failure. The same limit applies to socket logins. Behind a reverse proxy, set [`trusted_proxies`](Reverse-Proxy#trusted-proxies), or every visitor counts as one address. Unknown usernames take as long to reject as wrong passwords, so they can't be told apart.

## Linking Telegram and Slack

Bots don't take passwords. Instead each user has a **link token**: a 6–8 digit number.

1. Get it: `knightwatch users token <USERNAME>` (also printed by `users add`).
2. Send it to the bot: `/auth` then the token in [Telegram](Telegram-Bot#linking-your-account), or `/kw auth <token>` in [Slack](Slack-Bot#linking-your-account).

A token works **once**. After it is used, `users token` makes a new one. Linking a new chat or Slack account this way moves the link to it.

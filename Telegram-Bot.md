# Telegram Bot

Knightwatch can run a Telegram bot that answers commands, offers button menus and posts every event to you.

```bash
knightwatch --telegram --system-resources
```

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather) (`/newbot`) and copy its token.
2. Store the token:

   ```bash
   knightwatch config set telegram-token <TOKEN>
   knightwatch config get telegram-token        # check it
   knightwatch config set telegram-token --clear  # remove it
   ```

3. Start Knightwatch with `--telegram` (add `--enable-auth` to keep reads private — see [Access](#access)).
4. Open your bot in Telegram and send `/start`.

## Linking your account

Control actions need a Knightwatch user linked to your chat. See [Authentication](Authentication) for creating users.

```bash
knightwatch users token alice      # prints a 6–8 digit one-time token
```

In Telegram, send `/auth` (or tap **🔑 Authenticate**), then send the token. The token works once, and the same kind of token links Slack. The link is saved in `users.json`, so the chat stays linked across restarts. Too many wrong tokens lock the chat out for a while.

## Commands

| Command | What it does |
| --- | --- |
| `/start` | Show the main menu and subscribe this chat to events |
| `/menu` | Show the main menu |
| `/help` | What the bot can do |
| `/auth` | [Link](#linking-your-account) this chat |
| `/screenshot` | Screenshots of every monitor |
| `/process` | The tracked process trees |
| `/topprocesses` | Top processes |
| `/systemsnapshot` | A full system resources snapshot |
| `/systemalarms` | Active resource alarms |
| `/stopknightwatch` | Shut Knightwatch down (needs `--enable-shutdown`) |

## Menus

The main menu keyboard reaches everything else:

| Menu | Contents |
| --- | --- |
| Screenshot, Process, System Resources, System Alarms | The same as the commands above |
| Top Processes | Sorted by CPU, memory or disk, with kill, kill-tree, track and untrack buttons |
| Systemd | Overview, failed units, and unit status lookup with start, stop, restart and reload buttons |
| Docker | Containers, top containers by CPU or memory, with start, stop, restart, kill, pause and unpause buttons |
| Settings | Threshold and refresh-mask presets |
| Polling | Pause, resume and set the interval of each monitor |

Menus only show monitors that are on, and control buttons only work when their `--allow-*-commands` flag is set. See [Configuration → Commands](Configuration#commands).

## Access

| Action | Without `--enable-auth` | With `--enable-auth` |
| --- | --- | --- |
| Reads (commands, menus) | Anyone who finds the bot | Linked chats |
| Event notifications | Any chat that sent `/start` | Linked chats |
| Control (buttons that change something) | Linked chats | Linked chats |
| `/stopknightwatch` | Linked chats, with `--enable-shutdown` | Linked chats, with `--enable-shutdown` |

Knightwatch logs a warning at startup when the bot runs without `--enable-auth`.

## Notifications

Every [event](Events) except [tick events](Events#tick-events) is posted as a formatted message to every recipient in the table above. A chat that blocks the bot or no longer exists is dropped.

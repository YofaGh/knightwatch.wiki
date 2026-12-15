# Slack Bot

Knightwatch can run a Slack app that answers a `/kw` slash command and posts every event to you. It connects over **Socket Mode**, so the machine needs no public URL.

```bash
knightwatch --slack --system-resources
```

## Setting up the app

1. Go to <https://api.slack.com/apps> → **Create New App** → **From an app manifest**, pick your workspace and paste:

   ```yaml
   display_information:
     name: Knight Watch
   features:
     bot_user:
       display_name: Knight Watch
       always_online: true
     slash_commands:
       - command: /kw
         description: Knight Watch commands
         usage_hint: "menu | help | auth <token> | screenshot | …"
         should_escape: false
   oauth_config:
     scopes:
       bot: [commands, chat:write, im:write, files:write]
   settings:
     interactivity:
       is_enabled: true
     socket_mode_enabled: true
     org_deploy_enabled: false
     token_rotation_enabled: false
   ```

2. **Install to Workspace**, then copy the **Bot User OAuth Token** (`xoxb-…`) from *OAuth & Permissions*.
3. Under *Basic Information → App-Level Tokens*, create a token with the `connections:write` scope and copy it (`xapp-…`).
4. Store both tokens:

   ```bash
   knightwatch config set slack-bot-token xoxb-...
   knightwatch config set slack-app-token xapp-...
   ```

5. Start Knightwatch with `--slack` (add `--enable-auth` to keep reads private — see [Access](#access)).

If Slack can't be reached at startup, the bot retries every 10 seconds. If a token is rejected, the bot is turned off and the rest of Knightwatch keeps running.

## Linking your account

Control actions need a Knightwatch user linked to your Slack account. See [Authentication](Authentication) for creating users.

```bash
knightwatch users token alice      # prints a 6–8 digit one-time token
```

Then in Slack:

```
/kw auth 12345678
```

The token works once, and the same kind of token links Telegram. The link is saved in `users.json`. Too many wrong tokens lock you out for a while.

## Commands

Bare `/kw` opens the menu, with buttons for everything below.

| Command | What it does |
| --- | --- |
| `/kw menu` | The main menu |
| `/kw help` | The command list |
| `/kw auth <token>` | [Link](#linking-your-account) your Slack account |
| `/kw screenshot` | Screenshots of every monitor |
| `/kw process` | The tracked process trees |
| `/kw top-processes [cpu\|memory\|disk]` | Top processes |
| `/kw system-snapshot` | A full system resources snapshot |
| `/kw system-alarms` | Active resource alarms |
| `/kw systemd` | The systemd menu |
| `/kw systemd-overview` | Unit counts by state |
| `/kw systemd-failed` | Failed units |
| `/kw unit <name>` | One unit, with control buttons |
| `/kw docker` | The Docker menu |
| `/kw docker-list` | All containers, with action buttons |
| `/kw docker-top <cpu\|memory>` | Top containers |
| `/kw settings` | Thresholds and refresh mask |
| `/kw polling [<subsystem>]` | Poll status |
| `/kw pause <subsystem>` | Pause polling |
| `/kw resume <subsystem>` | Resume polling |
| `/kw poll-interval <subsystem> <secs>` | Change the poll interval |
| `/kw stop` | Shut Knightwatch down |

`<subsystem>` is one of `process-tracker`, `screen-capture`, `system-resources`, `systemd`, `docker-tracker`.

Commands only work for monitors that are on, and control actions only when their `--allow-*-commands` flag is set. See [Configuration → Commands](Configuration#commands).

In the bot's direct-message channel, replies are posted normally; anywhere else they are only visible to you. `auth` replies are always private. Slow commands answer "⏳ Working on it…" first and post the result when it's ready.

## Access

| Action | Without `--enable-auth` | With `--enable-auth` |
| --- | --- | --- |
| Reads (snapshots, lists, menus) | Anyone in the workspace | Linked users |
| Event notifications | Anyone who has used `/kw` | Linked users |
| Control (signals, track, unit and container actions, settings, polling) | Linked users | Linked users |
| `/kw stop` | Linked users, with `--enable-shutdown` | Linked users, with `--enable-shutdown` |

Commands from a workspace other than the one the app is installed in are refused.

## Notifications

Every [event](Events) except [tick events](Events#tick-events) is posted as a formatted message to every recipient in the table above.

# Knightwatch Wiki

Welcome to the Knightwatch documentation. Knightwatch is a lightweight, real-time browser-based dashboard for monitoring system performance, live screenshots, and process activity on a remote or local machine.

For installation and basic usage, see the [README](https://github.com/YofaGh/knightwatch#readme).

---

## Pages

### 🔌 [API Reference](API-Reference)
Complete reference for all HTTP endpoints exposed by the Knightwatch server, including request formats and response shapes for every route.
 
### 🔍 [Process Tracker](Process-Tracker)
How to track root processes and their child trees, the work-done detection mechanic, available endpoints, and the webhook and Telegram events it emits.

### 🖥️ [Screen Capture](Screen-Capture)
How live screenshots work, how to disable them with `--blind`, available endpoints, and the poll-control commands and webhook event for the capture loop.

### 📊 [System Resources Monitor](System-Resources-Monitor)
How to enable hardware telemetry (CPU, memory, disks, network, battery, thermals), default alert thresholds, available endpoints, and the webhook and Telegram events it emits.

### ⚙️ [Systemd Monitor](Systemd-Monitor)
Linux-only unit tracking via D-Bus. Covers available endpoints, webhook events, and Telegram notifications for unit state changes.

### 🐳 [Docker Tracker](Docker-Tracker)
How to enable Docker container monitoring, available endpoints, container command endpoints, and the webhook and Telegram events it emits.

### 🕑 [Event History](Event-History)
How Knightwatch persists events to daily log files, the 30-day retention, and how to query past events by time range and limit.

### 🔗 [Socket](Socket)
Persistent TCP and WebSocket interface with length-prefixed JSON messages, covering the handshake, authentication, queries, commands, and live event delivery.

### 🤖 [Telegram Bot](Telegram-Bot)
How to set up and enable the Telegram bot, and a full list of push notifications it sends for sub-system events.

### 🪝 [Webhooks](Webhooks)
Payload format, retry behavior, and delivery of all events emitted by the sub-systems.

### 🔒 [Authentication](Authentication)
How to enable API authentication and manage users — adding, removing, listing, and linking Telegram accounts.

### 💾 [Persistent Configuration](Persistent-Configuration)
How to store and manage settings (Telegram token, webhook URLs) using the `config` subcommand so they persist across runs.

### ⚙️ [Runtime Defaults](Runtime-Defaults)
How to persist CLI flag defaults to a file so they apply automatically when running as a service, and how to override them at runtime.

### ⚙️ [Events](Events)
Events sent by API and Webhook.
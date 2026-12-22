# Reverse Proxy (HTTPS)

Knightwatch doesn't encrypt its traffic. To reach it safely over the internet or another untrusted network, put it behind a web server that handles HTTPS. There is a ready-made example for each of these:

| Proxy | Example | Certificate |
| --- | --- | --- |
| Caddy | [`Caddyfile.example`](https://github.com/YofaGh/knightwatch/blob/master/deploy/Caddyfile.example) | Caddy gets and renews it itself |
| nginx | [`nginx.conf.example`](https://github.com/YofaGh/knightwatch/blob/master/deploy/nginx.conf.example) | You provide it, for example with certbot |

Needs knightwatch **2.4.0** or newer. Older versions don't know `trusted_proxies` and refuse to start with it.

## Setup

1. Add a user:

   ```bash
   knightwatch users add admin
   ```

2. Set these in [`config.toml`](Configuration#config-file) and restart knightwatch:

   ```toml
   [api]
   host = "127.0.0.1"
   enable_auth = true
   trusted_proxies = ["127.0.0.1"]
   ```

   - `host`: only the proxy on this machine can reach knightwatch directly.
   - `enable_auth`: without it, anyone who finds the address can read everything.
   - `trusted_proxies`: without it, 5 wrong passwords from anyone lock everyone out. See [below](#trusted-proxies).

3. Copy the example for your proxy, put in your own hostname (and certificate paths for nginx), and reload the proxy.

The dashboard is then at `https://<your hostname>`, and the clients take the same address: `kwctl --url https://<your hostname> info`.

Knightwatch needs a hostname of its own, such as `knightwatch.example.com`. A sub-path such as `example.com/knightwatch/` doesn't work.

## Trusted proxies

Knightwatch refuses logins from an IP address after 5 wrong passwords (see [Failed logins](Authentication#failed-logins)). Behind a proxy, every visitor arrives from the proxy's address, so they would all share one count.

`trusted_proxies` lists the proxies whose `X-Forwarded-For` header knightwatch may believe. Logins that come through them are counted by the visitor's own address, for both the HTTP API and the WebSocket.

- **Only list a proxy that sets that header itself.** Otherwise visitors can send a made-up address with every try and guess passwords without limit. Caddy sets it by default. nginx passes on whatever the visitor sent, so keep the `proxy_set_header X-Forwarded-For` lines from the example.
- It takes exact IP addresses, not ranges or hostnames.
- With several proxies in a row, list each one.
- It is empty by default and has no command-line flag.

## Proxy on another machine or in a container

The examples expect the proxy and knightwatch on the same host. If the proxy runs elsewhere, `127.0.0.1` can't reach knightwatch: set `host` to an address the proxy can reach, change the address in the proxy's config, and list the IP address the proxy connects from in `trusted_proxies`. That stretch isn't encrypted, so keep it on a private network and don't open the port to anyone else.

## WebSocket and TCP sockets

Both examples have a commented-out `/ws` route for the [WebSocket](Socket). Uncomment it if you use `sockets.ws`; clients then connect to `wss://<your hostname>/ws`.

The raw TCP socket isn't HTTP, so these examples don't cover it.

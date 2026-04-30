# `--http-bind`

Bind address for the always-on HTTP server (`/healthz` + `/metrics`).

## Usage

```sh
# Restrict to loopback only — desktop use, no external access
kei sync -u my@email.address -d /photos --watch-with-interval 3600 --http-bind 127.0.0.1
```

## Details

- **Default:** `0.0.0.0` (all interfaces)
- **Type:** IPv4 or IPv6 literal
- **Env var:** `KEI_HTTP_BIND`
- **TOML key:** `[server] bind`

The default keeps Docker's `-p 9090:9090` working out of the box. Desktop users who don't want kei's stats reachable from the local network can set `127.0.0.1` (IPv4) or `::1` (IPv6) to restrict to loopback.

Invalid values fail at startup with a clear error rather than at server-start time.

## TOML

```toml
[server]
bind = "127.0.0.1"
port = 9090
```

## See Also

- [`--http-port`](CLI‑http-port)
- [Docker](Docker#health-checks)

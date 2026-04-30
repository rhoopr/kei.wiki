# `--metrics-port` (deprecated)

> **Deprecated since v0.11.0; removal target v0.20.0.** Use [`--http-port`](CLI‑http-port) instead. The flag still parses with a deprecation warning.

The HTTP server that previously gated behind this flag is now always-on in watch mode. Port + bind are controlled by:

- [`--http-port`](CLI‑http-port) — port for `/healthz` + `/metrics` (default `9090`, env `KEI_HTTP_PORT`, TOML `[server] port`)
- [`--http-bind`](CLI‑http-bind) — bind address (default `0.0.0.0`, env `KEI_HTTP_BIND`, TOML `[server] bind`)

The legacy `KEI_METRICS_PORT` env var and `[metrics] port` TOML section also still parse, with the same deprecation warning and the same v0.20.0 removal target.

## Migration

| Old | New |
|-----|-----|
| `--metrics-port 9090` | `--http-port 9090` (or omit — `9090` is the default) |
| `KEI_METRICS_PORT=9090` | `KEI_HTTP_PORT=9090` (or omit) |
| `[metrics] port = 9090` | `[server] port = 9090` |

## See Also

- [`--http-port`](CLI‑http-port) — full metric list and endpoint documentation
- [`--http-bind`](CLI‑http-bind)
- [Docker](Docker#prometheus-metrics)

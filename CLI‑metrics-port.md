# `--metrics-port` (removed CLI alias)

`--metrics-port` is no longer accepted as a CLI flag in v0.14.2. Use [`--http-port`](CLI‑http-port) instead.

The old environment variable and TOML section still parse during the v0.20.0 deprecation window:

- `KEI_METRICS_PORT` - use `KEI_HTTP_PORT`
- `[metrics] port` - use `[server] port`

Both legacy forms log a deprecation warning when used.

## Migration

| Old | New |
|-----|-----|
| `--metrics-port 9090` | `--http-port 9090` |
| `KEI_METRICS_PORT=9090` | `KEI_HTTP_PORT=9090` |
| `[metrics] port = 9090` | `[server] port = 9090` |

`/healthz` and `/metrics` share the same HTTP server and port.

## See Also

- [`--http-port`](CLI‑http-port)
- [`--http-bind`](CLI‑http-bind)

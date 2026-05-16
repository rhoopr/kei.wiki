# `--http-port`

Port for the built-in HTTP server that serves `/healthz` (health check) and `/metrics` (Prometheus).

## Usage

```sh
# Run watch-mode sync on a custom port
kei sync -u me@example.com -d /photos --watch-with-interval 3600 --http-port 8080
```

## Details

- **Default**: `9090`
- **Type**: Integer (port number)
- **Env**: `KEI_HTTP_PORT`
- **TOML**: `[server] port`

## When the server runs

The HTTP server is started automatically whenever kei is in watch mode (`--watch-with-interval`). One-shot `kei sync` runs finish before anything could scrape the port, so no listener is bound in that case.

In Docker, the default image entrypoint runs watch mode, so the server is always on in normal container use. The Dockerfile sets `EXPOSE 9090` as a hint - publish it with `-p 9090:9090` or `ports:` in compose to reach it from outside the container.

## Endpoints

| Path | Format | Response |
|------|--------|----------|
| `/healthz` | JSON | `200 OK` when healthy (no recent consecutive failures, last success within the staleness window), `503 Service Unavailable` when degraded or before the first sync cycle completes |
| `/metrics` | Prometheus text exposition | `200 OK` with the current metric values |

`/healthz` goes stale after roughly two watch intervals with no successful cycle, so a stuck main loop flips to 503 while a single slow cycle does not.

## Metrics

All counters are cumulative across cycles and never reset while the process is running, matching Prometheus conventions.

### Counters (emit with `_total` suffix)

| Metric | Labels | Description |
|--------|--------|-------------|
| `kei_sync_assets_seen_total` | - | Assets enumerated from the API |
| `kei_sync_downloaded_total` | - | Successful downloads |
| `kei_sync_failed_total` | - | Failed downloads |
| `kei_sync_skipped_total` | `reason` | Skipped assets broken down by reason (matches `--report-json` skip keys) |
| `kei_sync_bytes_downloaded_total` | - | Bytes received from Apple's CDN |
| `kei_sync_disk_bytes_written_total` | - | Bytes written to disk (includes EXIF) |
| `kei_sync_exif_failures_total` | - | EXIF writes that failed |
| `kei_sync_state_write_failures_total` | - | State DB writes that failed |
| `kei_sync_enumeration_errors_total` | - | API enumeration errors |
| `kei_sync_session_expirations_total` | - | Apple session re-auth events |
| `kei_sync_interrupted_cycles_total` | - | Sync cycles ended by SIGINT/TERM/HUP |

### Gauges

| Metric | Description |
|--------|-------------|
| `kei_sync_cycle_duration_seconds` | Wall-clock time of the most recent sync cycle |
| `kei_health_consecutive_failures` | Consecutive failed sync cycles (same signal the Docker HEALTHCHECK uses) |
| `kei_health_last_success_timestamp_seconds` | Unix timestamp of the last successful sync |

## Example

```sh
curl -s localhost:9090/metrics
# kei_sync_downloaded_total 1234
# kei_sync_skipped_total{reason="by_state"} 50000
# kei_sync_cycle_duration_seconds 263.5
# ...

curl -s localhost:9090/healthz | jq .
# {
#   "last_sync_at": "2026-04-18T08:30:00Z",
#   "consecutive_failures": 0,
#   ...
# }
```

## TOML config

```toml
[server]
port = 9090
```

## Docker

The Dockerfile's `HEALTHCHECK` already runs `curl -f http://localhost:9090/healthz` inside the container, so a working healthcheck needs no extra configuration. Publish the port to scrape metrics or hit `/healthz` from outside:

```yaml
services:
  kei:
    ports:
      - "9090:9090"
```

## Behavior

- **Watch mode only.** One-shot `kei sync` runs do not bind the port.
- **Single port.** `/metrics` and `/healthz` share the same listener.
- **Bound to `0.0.0.0`.** Firewall at the network layer if exposing externally.
- **Never blocks sync.** The HTTP server runs on its own task; scrape latency never interacts with the download pipeline.
- **Synchronous bind.** A port collision fails at startup, not silently later.

## Deprecated names

The flag used to be called `--metrics-port`. The CLI alias is gone in v0.14.2, but the old env var and TOML section still parse with a deprecation warning:

- `--metrics-port` (no longer accepted as a CLI flag; use `--http-port`)
- `KEI_METRICS_PORT` environment variable (accepted, warns)
- `[metrics] port` TOML key (accepted, warns; rename the section to `[server]`)

## Related

- [Docker](Docker#health-checks) - HEALTHCHECK and health monitoring
- [`--report-json`](CLI‑report-json) - file-based structured sync report
- [`--notification-script`](CLI‑notification-script) - event-driven hooks with the same stats as env vars

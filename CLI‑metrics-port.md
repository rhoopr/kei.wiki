# --metrics-port

```
--metrics-port <PORT>
```

Expose a Prometheus `/metrics` endpoint on `<PORT>`. The same port also serves `/healthz` as a JSON snapshot of `health.json`. When the flag is unset, no HTTP server is started and kei behaves exactly as before.

Also available as the `KEI_METRICS_PORT` environment variable and the TOML key `port` under `[metrics]`.

## Endpoints

| Path | Format | Response |
|------|--------|----------|
| `/metrics` | Prometheus text exposition | `200 OK` with the current metric values |
| `/healthz` | JSON | `200 OK` when healthy (`consecutive_failures < 5`), `503 Service Unavailable` when degraded or before the first sync cycle completes |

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
kei sync -u me@example.com -d /photos --metrics-port 9090
```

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
[metrics]
port = 9090
```

## Docker

The image exposes port `9090` as a documentation hint. Map the port and set `KEI_METRICS_PORT`:

```yaml
services:
  kei:
    ports:
      - "9090:9090"
    environment:
      - KEI_METRICS_PORT=9090
```

## Behavior

- **Opt-in.** No server starts unless the flag/env/TOML value is set.
- **Single port.** `/metrics` and `/healthz` share the same listener.
- **Bound to `0.0.0.0`.** Firewall at the network layer if exposing externally.
- **Never blocks sync.** The HTTP server runs on its own task; scrape latency does not interact with the download pipeline.

## Related

- [Docker](Docker#health-checks) - built-in HEALTHCHECK and `health.json`
- [`--report-json`](CLI‑report-json) - file-based structured sync report
- [`--notification-script`](CLI‑notification-script) - event-driven hooks with the same stats as env vars

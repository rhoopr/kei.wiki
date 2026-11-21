# Monitor kei with Prometheus and Grafana

## 1. Reach the metrics endpoint

Run kei in [watch mode](Watch-Mode). A one-shot sync does not serve `/metrics`. If kei and Prometheus run directly on the same host, set these values in kei's config and restart the watcher:

```toml
[server]
bind = "127.0.0.1"
port = 9091
```

kei defaults to `0.0.0.0:9090`. This example restricts the listener to the local host and leaves port `9090` free for Prometheus. Check that kei returns metrics:

```sh
curl -fsS http://127.0.0.1:9091/metrics
```

If kei and Prometheus run in separate containers on the same Docker network, loopback refers to each container itself. Keep kei's default bind and port and use `kei:9090` as the scrape target below, assuming the Compose service is named `kei`. You do not need to publish the port to the host for this setup.

## 2. Scrape kei with Prometheus

Add the `kei` job to `scrape_configs` in `prometheus.yml`. If that section already exists, append the job under it.

```yaml
scrape_configs:
  - job_name: kei
    metrics_path: /metrics
    static_configs:
      - targets: ["127.0.0.1:9091"]
```

Reload Prometheus and query `up{job="kei"}`. A value of `1` means Prometheus scraped kei successfully, even if the latest sync failed. For `0`, open the Prometheus Targets page and check the scrape error. If there is no series, check that the job was loaded.

## 3. Build three Grafana panels

Select your Prometheus data source and add these panels. Use an **Instant** query for the two Stat panels.

| Panel | PromQL | Display |
|---|---|---|
| Time since last successful sync | `time() - (kei_health_last_success_timestamp_seconds{job="kei"} > 0)` | Stat, duration in seconds. Before the first recorded success the query returns no value. Compare the age with your watch interval. |
| Consecutive failed cycles | `kei_health_consecutive_failures{job="kei"}` | Stat. A successful cycle resets the count to zero. |
| Assets by catalog status | `kei_db_assets_total{job="kei"}` | Time series, legend `{{status}}`. Each line is a current count, so you can see, for example, whether the pending backlog is shrinking. |

For a fuller dashboard, see the [community Grafana dashboard and screenshot](https://github.com/rhoopr/kei/discussions/255). [Reports and Metrics](Reports-and-Metrics#prometheus-metrics) describes the other series kei exposes.

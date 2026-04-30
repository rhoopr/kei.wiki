# `--threads`

Number of concurrent download streams.

## Usage

```sh
kei sync -u my@email.address -d /photos --threads 4
```

## Details

- **Default:** `10`
- **Type:** Integer (minimum: 1)
- **Env var:** `KEI_THREADS`
- **TOML key:** `[download] threads`

Renamed from `--threads-num` in v0.12.0; the old spelling still parses (hidden, with a deprecation warning) and will be removed in v0.20.0. Passing both forms together is rejected with "pick one".

Controls how many files are downloaded simultaneously using async concurrency. Higher values speed up downloads but increase bandwidth and memory usage.

The download pipeline streams assets from the API directly into concurrent download tasks using `buffer_unordered`, so increasing this value has immediate effect without additional memory overhead from buffering.

Testing shows 10 concurrent downloads saturates most connections. Values above 20 typically show diminishing returns as bandwidth becomes the bottleneck rather than concurrency. Very high values (50+) risk triggering Apple's CDN rate limiting (HTTP 429).

When [`--bandwidth-limit`](CLI‑bandwidth-limit) is set without an explicit `--threads`, concurrency defaults to `1` to avoid fragmenting the capped pipe across many starved connections.

## See Also

- [`--bandwidth-limit`](CLI‑bandwidth-limit)
- [Download Pipeline](Download-Pipeline)

# `--threads-num`

Number of concurrent download streams.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --threads-num 4
```

## Details

- **Default**: `10`
- **Type**: Integer (minimum: 1)

Controls how many files are downloaded simultaneously using async concurrency. Higher values speed up downloads but increase bandwidth and memory usage.

The download pipeline streams assets from the API directly into concurrent download tasks using `buffer_unordered`, so increasing this value has immediate effect without additional memory overhead from buffering.

Testing shows 10 concurrent downloads saturates most connections. Values above 20 typically show diminishing returns as bandwidth becomes the bottleneck rather than concurrency. Very high values (50+) risk triggering Apple's CDN rate limiting (HTTP 429).

## See Also

- [Download Pipeline](Download-Pipeline)

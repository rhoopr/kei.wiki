# `--max-retries`

Maximum number of retry attempts per failed download.

## Usage

```sh
# Disable retries
kei sync -u my@email.address -d /photos --max-retries 0

# Increase retries for unreliable connections
kei sync -u my@email.address -d /photos --max-retries 5
```

## Details

- **Default**: `3`
- **Type**: Integer (0 = no retries, max 100)

When a download fails with a transient error (HTTP 5xx, timeout, connection reset), it is retried up to this many times with exponential backoff. Permanent errors (HTTP 4xx) are not retried.

The initial backoff delay is also derived from this value as of v0.12.0: 1-2 = 2s, 3 = 5s, 4-6 = 10s, 7+ = 30s. Higher `--max-retries` means "give the failing service time to recover", not "hammer faster". The legacy [`--retry-delay`](CLI‑retry-delay) flag still parses (deprecated, removal in v0.20.0).

After all per-asset retries are exhausted, failed downloads get a second chance in a cleanup pass that re-fetches CDN URLs from iCloud before retrying.

## See Also

- [`--max-download-attempts`](CLI‑max-download-attempts)
- [`--retry-failed`](CLI‑retry-failed)
- [Retry & Resilience](Retry)

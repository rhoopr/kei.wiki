# `--retry-delay` (deprecated)

> **Deprecated in v0.12.0; removal target v0.20.0.** The initial backoff delay is now derived from [`--max-retries`](CLI‑max-retries). The flag still parses with a deprecation warning.

## Why

In v0.12.0 the initial retry delay became a function of `--max-retries`:

| `--max-retries` | Initial delay |
|-----------------|---------------|
| 1 – 2 | 2s |
| 3 (default) | 5s |
| 4 – 6 | 10s |
| 7 + | 30s |

Higher `max-retries` means "give the failing service time to recover", not "hammer faster" — Apple's 429 and 5xx failures both benefit from longer breathing room, and fast retry-storms make rate limiting worse. The explicit `--retry-delay` setting became redundant for almost every use case.

The flag, the `KEI_RETRY_DELAY` env var, and the `[download.retry] delay` TOML key all still parse. Each emits a deprecation warning on use and is slated for removal in v0.20.0. Drop the explicit setting to pick up the smart default.

## See Also

- [`--max-retries`](CLI‑max-retries)
- [Retry & Resilience](Retry)

# `--threads-num` (deprecated)

> **Deprecated in v0.12.0; removal target v0.20.0.** Renamed to [`--threads`](CLI‑threads). The flag still parses with a deprecation warning.

## Migration

| Old | New |
|-----|-----|
| `--threads-num 10` | `--threads 10` |
| `KEI_THREADS_NUM=10` | `KEI_THREADS=10` |
| `[download] threads_num = 10` | `[download] threads = 10` |

Passing both old and new spellings together (CLI or TOML) is rejected with a "pick one" error rather than silently picking a winner.

## See Also

- [`--threads`](CLI‑threads) — current canonical flag
- [`--bandwidth-limit`](CLI‑bandwidth-limit)
- [Download Pipeline](Download-Pipeline)

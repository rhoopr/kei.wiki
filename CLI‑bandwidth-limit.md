# `--bandwidth-limit`

Cap total download throughput across all concurrent downloads.

## Usage

```sh
kei sync -u my@email.address -d /photos --bandwidth-limit 10M
kei sync -u my@email.address -d /photos --bandwidth-limit 500K
kei sync -u my@email.address -d /photos --bandwidth-limit 2Mi
kei sync -u my@email.address -d /photos --bandwidth-limit 1500000
```

## Details

- **Default**: unset (no cap)
- **Type**: String (human-readable) or integer (bytes/sec)
- **Env**: `KEI_BANDWIDTH_LIMIT`
- **TOML**: `[download] bandwidth_limit`

Accepted suffixes:

| Suffix | Meaning |
|--------|---------|
| `K`, `M`, `G` | Decimal (1000-based): `10M` = 10,000,000 bytes/sec |
| `Ki`, `Mi`, `Gi` | Binary (1024-based): `2Mi` = 2,097,152 bytes/sec |
| (none) | Bare integer: bytes per second |

Zero is rejected at startup.

## Global cap

The limit is shared across all download workers. `--threads-num=8 --bandwidth-limit=10M` still caps total throughput at 10 MB/s; each worker gets a share of the budget.

When `--bandwidth-limit` is set without an explicit `--threads-num`, concurrency defaults to 1. Splitting a small budget across many starved connections wastes setup cost without improving overall throughput. Override by passing `--threads-num` explicitly.

## TOML config

```toml
[download]
bandwidth_limit = "10M"
```

## See Also

- [`--threads-num`](CLI‑threads-num)

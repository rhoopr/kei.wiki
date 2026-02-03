# `--log-level`

Controls log output verbosity.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --log-level warn
```

## Details

- **Default**: `info`
- **Type**: Enum
- **Values**: `error`, `warn`, `info`, `debug`

| Level | Output |
|-------|--------|
| `error` | Only failures |
| `warn` | Failures and retry warnings |
| `info` | Downloads, summaries, authentication events, retries (default) |
| `debug` | Everything — API calls, response details, per-file sizes |

The `RUST_LOG` environment variable overrides this flag when set.

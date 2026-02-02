# `--log-level`

Controls log output verbosity.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --log-level info
```

## Details

- **Default**: `error`
- **Type**: Enum
- **Values**: `error`, `info`, `debug`

| Level | Output |
|-------|--------|
| `error` | Only failures (default) |
| `info` | Downloads, skips, authentication events |
| `debug` | Everything — API calls, response details, per-file progress |

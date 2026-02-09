# `--notify-systemd`

Enable systemd service notifications via `sd_notify`.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --watch-with-interval 3600 --notify-systemd
```

## Details

- **Default**: Disabled
- **Type**: Boolean flag
- **Platform**: Linux only (no-op on macOS and Windows)

When enabled, icloudpd-rs sends `sd_notify` messages to the systemd service manager:

| Message | When |
|---------|------|
| `READY=1` | After successful authentication |
| `STATUS=...` | With cycle progress (e.g., downloaded count) |
| `STOPPING=1` | On shutdown signal |
| `WATCHDOG=1` | Heartbeat during operation (when `WatchdogSec=` is configured) |

This flag is designed for use with [`--watch-with-interval`](CLI‑watch-with-interval) in a systemd service unit with `Type=notify`.

## Example

```ini
[Service]
Type=notify
ExecStart=/usr/local/bin/icloudpd-rs \
    --username my@email.address \
    --directory /photos \
    --watch-with-interval 3600 \
    --notify-systemd
WatchdogSec=7200
```

## See Also

- [Watch Mode](Watch-Mode)
- [`--watch-with-interval`](CLI‑watch-with-interval)
- [`--pid-file`](CLI‑pid-file)

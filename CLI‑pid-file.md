# `--pid-file`

Write the process PID to a file on startup.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --watch-with-interval 3600 --pid-file /run/icloudpd-rs.pid
```

## Details

- **Default**: None (no PID file written)
- **Type**: File path

Writes the process ID to the specified file on startup and removes it on exit. Useful for service managers, monitoring tools, and scripts that need to signal the running process.

The PID file is cleaned up on normal exit and on signal-based shutdown (SIGTERM, SIGINT, SIGHUP).

## See Also

- [Watch Mode](Watch-Mode)
- [`--watch-with-interval`](CLI‑watch-with-interval)
- [`--notify-systemd`](CLI‑notify-systemd)

# `--watch-with-interval`

Run continuously, repeating the download cycle every N seconds.

## Usage

```sh
# Sync every hour
kei sync -u my@email.address -d /photos --watch-with-interval 3600
```

## Details

- **Default**: None (single run)
- **Type**: Integer (seconds, range 60..=86400)
- **Env**: `KEI_WATCH_WITH_INTERVAL`
- **TOML**: `[watch] interval`

After completing a download pass, waits the specified number of seconds, then runs the entire download cycle again. Runs indefinitely until interrupted.

Values below 60 or above 86400 (24 hours) are rejected at startup. Apple rate-limits aggressively, and short intervals risk locking your account. For longer gaps, run kei from cron or a systemd timer instead of watch mode.

Watch mode re-resolves albums each cycle (so new albums are discovered), re-validates the session before each pass, handles graceful shutdown on Ctrl+C/SIGTERM, and tolerates partial failures without exiting.

## See Also

- [Watch Mode](Watch-Mode)
- [`--notify-systemd`](CLI‑notify-systemd)
- [`--pid-file`](CLI‑pid-file)

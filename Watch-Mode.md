# Watch Mode

Watch mode runs kei as a long-lived process and repeats the sync cycle using the configured interval, with bounded capture-repair follow-ups.

## Usage

```toml
[watch]
interval = 3600
```

Then run:

```sh
kei sync
```

For service and Docker deployments, prefer `kei service run`. If no config sets `[watch].interval`, `service run` falls back to once per day, 86400 seconds.

## How it works

Normally kei sleeps for the configured interval. If a bounded 500-asset capture-repair batch makes clean progress and work remains, watch/service follows up after at most 60 seconds. Failed or stalled batches use normal cadence. One-shot sync does not loop through every batch.

Each cycle checks for changes using stored CloudKit sync tokens. Even without provider changes, pending capture or configured-output work can require a cycle. On the first cycle, or after sync tokens are reset, kei performs a full enumeration.

The minimum interval is 60 seconds. Short intervals risk Apple rate limiting.

Before starting a new cycle after idle sleep, kei reacquires the per-account session lock. If it cannot reacquire the lock, watch mode stops instead of starting another sync without ownership of the account session.

The `/changes/database` precheck is conservative. If Apple returns an empty complete page, kei may skip that wakeup, but it does not advance the database-level sync token from that empty response.

## Graceful shutdown

Ctrl+C, SIGTERM, or SIGHUP during a cycle will:

1. Finish in-flight downloads when possible.
2. Keep partial `.kei-tmp` files for resume.
3. Skip queued downloads.
4. Persist state and exit.

A second signal force-exits.

## Periodic reconcile

`[watch].reconcile_every_n_cycles = N` runs a full diagnostic walk every N watch cycles. It reads recorded media paths and warns about missing/truncated files without changing their rows. Use explicit `kei reconcile` to queue that drift. Separately, the automatic bounded pre-cycle drift probe can inspect up to 128 downloaded rows and mark missing/truncated rows failed; it is not this configured full walk.

```toml
[watch]
interval = 3600
reconcile_every_n_cycles = 24
```

`0` or an unset key disables the periodic check.

## systemd integration

`kei install` writes service files that run `kei service run`. On Linux, kei uses systemd notification support from the generated unit. If you run your own unit, set the durable settings in TOML:

```ini
[Service]
Type=notify
ExecStart=/usr/local/bin/kei service run --config /etc/kei/config.toml
Restart=on-failure
WatchdogSec=7200
```

```toml
[watch]
interval = 3600
notify_systemd = true
pid_file = "/run/kei.pid"
```

## Authentication and repair

Watch/service waits for submitted 2FA and resumes. Headless foreground login or
one-shot sync exits with code 3 instead; retry that command after login recovery.
A session reset changes the reset generation: restart a sleeping worker that
stops on that change. Explicit metadata and truncated-file repairs are one-shot
`sync` operations, rejected under `service run`. See [Backup maintenance](Backup-Maintenance).

The systemd unit above is an explanatory custom unit, not the exact generated
`kei install` default. Restart policies and health checks do not prove backup
completeness. See [Service](Service).

## Related

- [Service](Service)
- [Configuration](Configuration)
- [Docker](Docker)

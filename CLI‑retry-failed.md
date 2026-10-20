# `--retry-failed`

Re-sync only assets currently marked `failed` in the state database.

## Usage

```sh
kei sync --retry-failed
```

## Details

- Type: boolean flag
- Default: off
- Available on `sync` and `service run`

At startup, kei prepares eligible failed rows for retry and stops early when none are found. During processing it filters out previously unknown assets, while known pending work can still participate. It can contact iCloud to revalidate identities and enumerate provider data; do not use this as an offline replay or a guarantee that full enumeration is skipped. Use it after fixing a transient cause such as disk space, session expiry, or a CDN outage.

Normal syncs also prepare eligible failed/pending rows with fresh attempt counts alongside newly discovered work. `--retry-failed` is the explicit failed-only form.

Retry limits come from TOML:

```toml
[download.retry]
per_transfer = 3
per_asset = 10
```

## Related

- [Retry & Resilience](Retry)
- [`kei status --failed`](Status)
- [State Tracking](State-Tracking)

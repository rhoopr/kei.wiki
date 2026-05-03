# `--reconcile-every-n-cycles`

In watch mode, run a reconcile pass every N watch cycles to detect files deleted from the download directory.

## Usage

```sh
# Sync every hour, reconcile every 24 cycles (once a day)
kei sync -u my@email.address -d /photos --watch-with-interval 3600 --reconcile-every-n-cycles 24
```

## Details

- **Default**: None (no periodic reconcile)
- **Type**: Integer (>0)
- **Env**: `KEI_RECONCILE_EVERY_N_CYCLES`
- **TOML**: `[watch] reconcile_every_n_cycles`

After every N watch cycles, kei runs the same check `kei reconcile` performs: for each `status = 'downloaded'` row in the state DB, verify the recorded `local_path` still exists on disk. Missing files are flipped to `failed` and re-downloaded on the next cycle.

Only meaningful with `--watch-with-interval`. Single-shot runs ignore the flag. Resolution order is CLI > TOML > env > unset.

The walk is read-only on the filesystem and only writes to the state DB when files are missing. Cost scales with DB size, not the watch interval, so a long interval pairs naturally with a low N.

## See Also

- [Reconcile](Reconcile)
- [Watch Mode](Watch-Mode)
- [`--watch-with-interval`](CLI‑watch-with-interval)

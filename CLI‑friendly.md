# `--friendly`

Forces the friendly progress UX on for one invocation: verb-cycling spinners, summary card, lifecycle narration, sign-off line. Mirrored by `KEI_FRIENDLY=1`.

## Usage

```sh
kei sync -u my@email.address -d /photos --friendly
```

## Details

- **Default**: on for plain TTYs. The flag is only needed to override a TOML `[ui] friendly = false` or to re-enable friendly mode in a context that auto-disabled it but still has a usable terminal.
- **Type**: Boolean flag
- **Mutually exclusive with**: `--no-friendly` (clap `overrides_with`; the last flag on the command line wins).

The auto-off rules below take priority over `--friendly` and cannot be overridden:

- Either stdout or stderr is not a TTY (pipes, redirects, journals).
- `--report-json`, `--only-print-filenames`, or `--no-progress-bar` is set.
- `kei service run` is the active subcommand (journal-bound output).
- The process is running inside Docker (`/.dockerenv` exists) or under systemd (`INVOCATION_ID` is set).
- `TERM=dumb`.
- `--log-level` was passed explicitly, or `RUST_LOG` is set.

In any of those, `--friendly` is silently downgraded to off so log aggregators and scripted consumers see the v0.13 structured format byte-for-byte.

Persist the choice in `config.toml`:

```toml
[ui]
friendly = true
```

Resolution chain: CLI > TOML > default-on-for-TTY.

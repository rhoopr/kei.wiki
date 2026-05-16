# `--no-friendly`

Forces the friendly progress UX off for one invocation. Restores the v0.13 scrollback byte-for-byte: structured `target+timestamp` log format, plain progress bar, no narration, no summary card.

## Usage

```sh
kei sync -u my@email.address -d /photos --no-friendly
```

## Details

- **Default**: off (i.e. friendly is on by default on plain TTYs). The flag is for users who want the structured format on an interactive terminal that auto-detection would otherwise upgrade to friendly mode.
- **Type**: Boolean flag
- **Mutually exclusive with**: `--friendly` (clap `overrides_with`; the last flag on the command line wins).

Common reasons to reach for `--no-friendly`:

- Piping stderr into a log aggregator while keeping the rest of the run interactive.
- Reproducing exact v0.13 output for a regression diff.
- Scripted consumers parsing line-prefix patterns (`tracing` target, ISO8601 timestamp).

Persist the choice in `config.toml`:

```toml
[ui]
friendly = false
```

`kei config setup` includes a "Show friendly progress messages?" question that writes the same key.

Resolution chain: CLI > TOML > default-on-for-TTY. Hard-off contexts (non-TTY, `kei service run`, container, systemd, `--report-json`, etc.) win over both flags.

# `--no-progress-bar`

Disable progress output for one invocation.

## Usage

```sh
kei sync --no-progress-bar
```

## Details

- Default: progress output is enabled on TTYs
- Type: boolean flag
- TOML key: `[ui].progress_bar = false`

The progress bar auto-hides in non-TTY environments such as cron, service logs, and pipes. Use this flag to disable it explicitly for one run.

For a permanent setting:

```toml
[ui]
progress_bar = false
```

## Related

- [`--friendly`](CLI‑friendly)
- [`--only-print-filenames`](CLI‑only-print-filenames)

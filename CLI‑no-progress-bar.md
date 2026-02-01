# `--no-progress-bar`

Disables the download progress bar.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --no-progress-bar
```

## Details

- **Default**: progress bar enabled
- **Type**: Boolean flag

The progress bar is shown by default when stdout is a TTY. It auto-hides in non-TTY environments (piped output, cron jobs). Use this flag to explicitly disable it even on a TTY.

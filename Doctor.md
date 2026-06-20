# `doctor`

Run redacted local diagnostics for support. The default run is local-only. It does not contact iCloud.

## Usage

```sh
kei doctor
kei doctor --json
kei doctor --live
```

## What it checks

`kei doctor` checks the local config path, config parsing, download/data paths, state database access, session file presence, and recent health/report files. Output is redacted for support threads.

Use `--json` when you want machine-readable diagnostics. Use `--live` when you want optional iCloud session checks too.

## Related

- [Configuration](Configuration)
- [Authentication](Authentication)
- [Status](Status)

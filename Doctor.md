# `doctor`

Run redacted local diagnostics for support. The default run is local-only. It does not contact iCloud.

## Usage

```sh
kei doctor
kei doctor --json
```

## What it checks

`kei doctor` checks the local config path, config parsing, download/data paths, state database access, session file presence, and recent health/report files. Output is redacted for support threads.

Use `--json` for machine-readable local diagnostics. If you intentionally want provider-backed session checks, `kei doctor --live` contacts iCloud; it is not part of offline evidence collection.

For a bug report, start with [Support](Support), review the resulting file locally, and avoid posting unreviewed config, logs, state or catalogues. Main-only diagnostic inventory is described under [Development](Development).

## Related

- [Configuration](Configuration)
- [Authentication](Authentication)
- [Status](Status)

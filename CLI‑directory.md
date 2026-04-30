# `--directory` (deprecated)

> **Deprecated in v0.12.0; removal target v0.20.0.** Renamed to [`--download-dir`](CLI‑download-dir). The flag (and its `KEI_DIRECTORY` env var) still parse with a deprecation warning.

## Migration

| Old | New |
|-----|-----|
| `--directory /photos` | `--download-dir /photos` |
| `KEI_DIRECTORY=/photos` | `KEI_DOWNLOAD_DIR=/photos` |
| `-d /photos` | `-d /photos` (short form unchanged) |

The TOML key `[download] directory` is unchanged; `download_dir` works as an alias inside the same section.

Passing both old and new spellings together (CLI or env) is rejected with a "pick one" error rather than silently picking a winner — docker-compose users upgrading from a pre-0.12 file should drop `KEI_DIRECTORY` before rolling out.

## See Also

- [`--download-dir`](CLI‑download-dir) — current canonical flag
- [`--folder-structure`](CLI‑folder-structure)

# `-d, --download-dir`

Local directory where photos and videos are written.

## Usage

```sh
kei sync -u my@email.address --download-dir ~/Photos/iCloud
kei sync -u my@email.address -d /photos
```

## Details

- **Required.** Every sync needs a target directory.
- **Short form:** `-d`
- **Env var:** `KEI_DOWNLOAD_DIR`
- **TOML key:** `[download] directory` (the section key didn't change; the canonical key inside is `directory`, with `download_dir` accepted as an alias)

Renamed from `--directory` in v0.12.0. The old flag still parses (hidden, with a deprecation warning) and the `KEI_DIRECTORY` env var still works; both will be removed in v0.20.0. Passing both old and new forms together (CLI or env) errors with "pick one" rather than silently picking a winner — docker-compose users upgrading from a pre-0.12 file should drop `KEI_DIRECTORY` before rolling out.

The directory is created if it doesn't exist. The folder layout inside it is governed by [`--folder-structure`](CLI‑folder-structure) (default: `%Y/%m/%d`).

## See Also

- [`--folder-structure`](CLI‑folder-structure)
- [`--data-dir`](CLI‑data-dir) — separate directory for sessions, state DB, and credentials
- [Folder Structure](Folder-Structure)

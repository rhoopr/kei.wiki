# Configuration

kei can be configured via CLI flags, a TOML config file, or both. The config file is optional - CLI flags work exactly as before.

## Resolution order

Most settings resolve in this order:

1. CLI flags (highest priority)
2. `KEI_*` environment variables
3. TOML config file
4. Built-in defaults

If you pass `--threads 20` on the command line and the config file says `threads = 5`, you get 20.

Watch interval is the exception: `--watch-with-interval` > `[watch] interval` > `KEI_WATCH_WITH_INTERVAL` > unset. This lets the Docker image set a 24-hour default while still letting `/config/config.toml` shorten the interval.

Most long-lived settings have a `KEI_*` env var (for example `KEI_DOWNLOAD_DIR`, `KEI_DATA_DIR`, `ICLOUD_USERNAME`). Short-lived action flags such as `--dry-run`, `--retry-failed`, `--only-print-filenames`, and `--save-password` are CLI-only.

## Config file location

By default, kei looks for `~/.config/kei/config.toml`. If it doesn't exist, it's silently ignored.

Pass `--config <path>` to use a different file. If you pass `--config` explicitly and the file is missing, that's an error.

In Docker, the entrypoint defaults to `--config /config/config.toml`.

## Full reference

```toml
log_level = "info"                  # debug, info, warn, error
data_dir = "~/.config/kei"          # session, state, and credential storage

[auth]
username = "me@example.com"
password = "mypassword"             # ICLOUD_PASSWORD env var also works
password_file = "/run/secrets/icloud_password"   # or read from a file
password_command = "op read 'op://vault/icloud/password'"   # or run a command
domain = "com"                      # "com" or "cn"

[download]
directory = "/photos"               # alias `download_dir` also accepted
folder_structure = "%Y/%m/%d"       # unfiled-pass template (v0.13). Strftime + optional {library}.
folder_structure_albums = "{album}" # album-pass template (v0.13). {album} required if you want per-album folders.
folder_structure_smart_folders = "{smart-folder}"   # smart-folder-pass template (v0.13)
threads = 10                        # legacy `threads_num` still parses (deprecated, removal v0.20.0)
bandwidth_limit = "10M"             # cap total throughput; accepts 10M, 500K, 1Mi, or bare bytes/sec
temp_suffix = ".kei-tmp"
set_exif_datetime = true
set_exif_rating = false             # EXIF Rating tag (0x4746) from iCloud favorite / rating
set_exif_gps = false                # GPS tags from iCloud location (only if missing)
set_exif_description = false        # ImageDescription from iCloud description / title
embed_xmp = false                   # embed full XMP packet in media bytes
xmp_sidecar = false                 # write .xmp sidecar next to each file
no_progress_bar = false

[download.retry]
max_retries = 3                     # 0-100; initial backoff delay is now derived from this
                                    # (legacy `delay` still parses, deprecated, removal v0.20.0)
max_download_attempts = 10          # lifetime cap across syncs; 0 disables. v0.13.2 added.

[filters]
libraries = ["primary"]             # v0.13: array. Sentinels primary / shared / all / none, or named zones, or "!name". Legacy `library` (string) still parses, deprecated.
albums = ["all", "!Drafts"]         # v0.13: array. Sentinels all / none, or names, or "!name". Legacy `album` (string) and `exclude_albums` still parse, deprecated.
smart_folders = ["none"]            # v0.13: array. Sentinels all / all-with-sensitive / none, or Apple smart-folder names.
unfiled = true                      # v0.13: toggle the library-wide unfiled pass.
skip_videos = false
skip_photos = false
filename_exclude = ["*.AAE", "Screenshot*"]
recent = 100
skip_created_before = "2024-01-01"  # also accepts intervals like "30d"
skip_created_after = "2025-01-01"

[photos]
size = "original"                   # original, medium, thumb, adjusted, alternative
live_photo_size = "original"        # original, medium, thumb, adjusted
live_photo_mode = "both"            # both, image-only, video-only, skip
live_photo_mov_filename_policy = "suffix"   # suffix, original
align_raw = "as-is"                 # as-is, original, alternative
file_match_policy = "name-size-dedup-with-suffix"
force_size = false
keep_unicode_in_filenames = false

[watch]
interval = 3600                     # seconds (60..=86400)
reconcile_every_n_cycles = 24       # run a reconcile pass every N cycles (omit to disable)
notify_systemd = false
pid_file = "/var/run/kei.pid"

[notifications]
script = "/path/to/notify.sh"

[server]
port = 9090                         # /healthz + /metrics HTTP server (watch mode only)
bind = "0.0.0.0"                    # set to "127.0.0.1" to restrict to loopback

[report]
json = "/config/sync_report.json"    # write latest cycle report atomically after each sync

[ui]
friendly = true                     # progress UX: spinners, summary card, narration. Default on TTY; off in non-TTY, journal, container, systemd, --report-json, --log-level, RUST_LOG.
```

Every field is optional. Only set what you need.

## CLI-only flags

These sync actions are intentionally per-invocation and do not have TOML keys or env vars:

- `--dry-run`
- `--retry-failed`
- `--only-print-filenames`
- `--save-password`
- `--no-incremental` (deprecated compatibility flag)

These flags have env vars and TOML keys:

- `--report-json` / `KEI_REPORT_JSON` / `[report] json`
- `--http-port` / `KEI_HTTP_PORT` / `[server] port`
- `--http-bind` / `KEI_HTTP_BIND` / `[server] bind`

## Minimal examples

Bare minimum - just credentials and a directory:

```toml
[auth]
username = "me@example.com"

[download]
directory = "/photos"
```

Docker with watch mode and notifications:

```toml
[watch]
interval = 3600

[notifications]
script = "/config/notify.sh"
```

(Username, password, and directory come from environment variables and volume mounts in Docker.)

Filtered sync - only recent favorites, no videos:

```toml
[auth]
username = "me@example.com"

[download]
directory = "~/Photos/iCloud"

[filters]
albums = ["Favorites"]
recent = 500
skip_videos = true
```

## Unknown fields

The config parser rejects unknown fields. If you typo a key name, you'll get a clear error on startup rather than a silent misconfiguration.

Only one of `password`, `password_file`, and `password_command` can be set. The parser rejects combinations.

Config files containing a `password` field log a warning on startup if the file is group/world-readable.

## Deprecated keys

Older configs that still parse (with a runtime warning):

- `[metrics] port` - use `[server] port`. Introduced alongside the `--metrics-port` → `--http-port` rename.
- `[download] threads_num` - use `[download] threads`. Renamed in v0.12.0.
- `[download] directory` is unchanged; `download_dir` is accepted as an alias inside the same section.
- `[download.retry] delay` - deprecated; the initial delay is now derived from `max_retries` and the key is removed in v0.20.0.
- `[filters] skip_live_photos` - use `[photos] live_photo_mode = "skip"`.
- `[auth] cookie_directory` - use top-level `data_dir`.

## Inspecting config

Use `kei config show` to dump the fully resolved configuration as TOML. This shows the merged result of CLI flags, env vars, config file, and defaults - useful for debugging.

Use `kei config setup` to run the interactive configuration wizard (previously `kei setup`).

## Related

- [`--config`](CLI‑config) - CLI flag reference
- [`--data-dir`](CLI‑data-dir) - session/state/credential storage
- [Credentials](Credentials) - password sources and credential store
- [Docker](Docker) - container setup

# Configuration

kei can be configured via CLI flags, a TOML config file, or both. The config file is optional - CLI flags work exactly as before.

## Resolution order

1. CLI flags (highest priority)
2. `KEI_*` environment variables
3. TOML config file
4. Built-in defaults

If you pass `--threads-num 20` on the command line and the config file says `threads_num = 5`, you get 20.

Every CLI flag has a corresponding `KEI_*` env var (e.g. `KEI_DIRECTORY`, `KEI_DATA_DIR`, `KEI_USERNAME`). This is useful in Docker and CI environments where flags are awkward to pass.

## Config file location

By default, kei looks for `~/.config/kei/config.toml`. If it doesn't exist, it's silently ignored.

Pass `--config <path>` to use a different file. If you pass `--config` explicitly and the file is missing, that's an error.

In Docker, the entrypoint defaults to `--config /config/config.toml`.

## Full reference

```toml
log_level = "info"  # debug, info, warn, error
data_dir = "~/.config/kei"     # session, state, and credential storage

[auth]
username = "me@example.com"
password = "mypassword"         # ICLOUD_PASSWORD env var also works
password_file = "/run/secrets/icloud_password"  # or read from a file
password_command = "op read 'op://vault/icloud/password'"  # or run a command
domain = "com"                  # "com" or "cn"

[download]
directory = "/photos"
folder_structure = "%Y/%m/%d"   # supports {album} token and all strftime specifiers
threads_num = 10
temp_suffix = ".kei-tmp"
set_exif_datetime = true
no_progress_bar = false
max_download_attempts = 10  # sync runs per asset before giving up (0 = unlimited)

[download.retry]
max_retries = 3                 # 0-100
delay = 5                       # seconds, 1-3600, base for exponential backoff

[filters]
library = "PrimarySync"         # or "SharedSync-...", or "all" for every library
albums = ["Favorites", "Travel"]
exclude_albums = ["Screenshots"]
skip_videos = false
skip_photos = false
filename_exclude = ["*.AAE", "Screenshot*"]
recent = 100
skip_created_before = "2024-01-01"  # also accepts intervals like "30d"
skip_created_after = "2025-01-01"

[photos]
size = "original"               # original, medium, thumb, adjusted, alternative
live_photo_size = "original"    # original, medium, thumb, adjusted
live_photo_mode = "both"        # both, image-only, video-only, skip
live_photo_mov_filename_policy = "suffix"  # suffix, original
align_raw = "as-is"             # as-is, original, alternative
file_match_policy = "name-size-dedup-with-suffix"
force_size = false
keep_unicode_in_filenames = false

[watch]
interval = 3600                 # seconds (minimum 60)
notify_systemd = false
pid_file = "/var/run/kei.pid"

[notifications]
script = "/path/to/notify.sh"

[metrics]
port = 9090                     # Prometheus /metrics + /healthz HTTP server (opt-in)
```

Every field is optional. Only set what you need.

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

## Inspecting config

Use `kei config show` to dump the fully resolved configuration as TOML. This shows the merged result of CLI flags, env vars, config file, and defaults - useful for debugging.

Use `kei config setup` to run the interactive configuration wizard (previously `kei setup`).

## Related

- [`--config`](CLI‑config) - CLI flag reference
- [`--data-dir`](CLI‑data-dir) - session/state/credential storage
- [Credentials](Credentials) - password sources and credential store
- [Docker](Docker) - container setup

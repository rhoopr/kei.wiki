# Configuration

TOML is the primary place for durable settings.

Use CLI flags for one run. Use env vars for secrets, config path/bootstrap, process-manager glue, and tests.

## Resolution order

Most settings resolve in this order:

1. CLI runtime flags, where a runtime flag still exists
2. Environment bootstrap or secret values
3. TOML config file
4. Built-in defaults

Persistent sync settings no longer have broad `KEI_*` env mirrors. Put those values in `config.toml`.

## Config file location

By default, kei reads:

```text
~/.config/kei/config.toml
```

Pass `--config <path>` to use a different file. If you pass `--config` and the file is missing, kei errors.

In Docker, the image runs with `--config /config/config.toml` and sets `KEI_DATA_DIR=/config` so session state and the database stay on the mounted config volume.

## Minimal config

```toml
[auth]
username = "me@example.com"

[download]
directory = "/photos"
```

## Common config

```toml
log_level = "info"
# data_dir = "~/.config/kei"

[auth]
username = "me@example.com"
domain = "com"
# password_file = "/run/secrets/icloud_password"
# password_command = "op read 'op://vault/icloud/password'"

[download]
directory = "/photos"
folder_structure = "%Y/%m/%d"
folder_structure_albums = "{album}"
folder_structure_smart_folders = "{smart-folder}"
threads = 10
# bandwidth_limit = "10M"
temp_suffix = ".kei-tmp"

[download.retry]
per_transfer = 3
per_asset = 10

[filters]
libraries = ["primary"]
albums = ["all"]
smart_folders = ["none"]
unfiled = true
media = ["photos", "videos", "live-photos"]
filename_exclude = []
# recent = 100
# recent_scope = "global" # global, per-filter
# skip_created_before = "2024-01-01"
# skip_created_after = "30d"

[photos]
resolution = "original"
live_resolution = "original"
live_photo_mode = "both"
live_photo_mov_filename_policy = "suffix"
edited = false
alternative = false
raw_policy = "as-is"
file_match_policy = "name-size-dedup-with-suffix"
force_resolution = false
keep_unicode_in_filenames = false

[metadata]
set_exif_datetime = false
set_exif_rating = false
set_exif_gps = false
set_exif_description = false
embed_xmp = false
xmp_sidecar = false

[watch]
# interval = 86400
reconcile_every_n_cycles = 0
# notify_systemd = false
# pid_file = "/run/kei.pid"

[notifications]
# script = "/config/notify.sh"

[report]
# json = "/config/sync_report.json"

[server]
bind = "0.0.0.0"
port = 9090

[ui]
# friendly = true
progress_bar = true

[import]
strict = false
```

Every field is optional. Set only what you need.

Plaintext `[auth].password` is not supported. Use `kei password set`, `[auth].password_file`, `[auth].password_command`, or `ICLOUD_PASSWORD` for automation.

## One-run flags

These are intentionally still CLI flags:

- `--dry-run`
- `--retry-failed`
- `--only-print-filenames`
- `--save-password`
- `--no-progress-bar`
- `--recent`
- `--recent-scope`
- `--skip-created-before`
- `--skip-created-after`

`recent`, `skip_created_before`, and `skip_created_after` also have TOML keys for users who intentionally run a permanently scoped mirror.

## Docker example

`./config/config.toml`:

```toml
[auth]
username = "me@example.com"

[download]
directory = "/photos"

[watch]
interval = 3600
```

Compose mounts that file at `/config/config.toml`. See [Docker](Docker).

## Inspecting config

```sh
kei config show
kei config show --config /path/to/config.toml
```

`config show` prints the resolved TOML. It is the migration aid for old flag/env setups.

Use `kei config setup` to run the interactive wizard.

## Related

- [v0.20 Migration](v0.20-Migration)
- [Credentials](Credentials)
- [Docker](Docker)

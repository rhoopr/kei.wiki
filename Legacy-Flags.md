# Older flags and migration

These 53 historical CLI/environment surfaces were removed in v0.20. Keep their old URLs for existing links; use TOML or the named current command instead. [Configuration](Configuration) owns current values/defaults, and [v0.20 Migration](v0.20-Migration) preserves the release transition. Continue through [Upgrade](Upgrade) for current account/state compatibility.

| Historical surface | Current destination |
|---|---|
| [--album](CLI‑album) | `[filters].albums`. |
| [--align-raw](CLI‑align-raw) | `[photos].raw_policy`. |
| [`--auth-only`](CLI‑auth-only) | [`kei login`](Login) and its 2FA subcommands. |
| [--bandwidth-limit](CLI‑bandwidth-limit) | `[download].bandwidth_limit`. |
| [`--cookie-directory`](CLI‑cookie-directory) | Top-level `data_dir` in TOML; keep current account-state ownership rules. |
| [--data-dir](CLI‑data-dir) | top-level `data_dir`. |
| [--directory](CLI‑directory) | `[download].directory`. |
| [--domain](CLI‑domain) | `[auth].domain`. |
| [--download-dir](CLI‑download-dir) | `[download].directory`. |
| [--embed-xmp](CLI‑embed-xmp) | `[metadata].embed_xmp`. |
| [--exclude-album](CLI‑exclude-album) | `[filters].albums = ["!Name"]`. |
| [--file-match-policy](CLI‑file-match-policy) | `[photos].file_match_policy`. |
| [--filename-exclude](CLI‑filename-exclude) | `[filters].filename_exclude`. |
| [--folder-structure-albums](CLI‑folder-structure-albums) | `[download].folder_structure_albums`. |
| [--folder-structure-smart-folders](CLI‑folder-structure-smart-folders) | `[download].folder_structure_smart_folders`. |
| [--folder-structure](CLI‑folder-structure) | `[download].folder_structure`. |
| [--force-size](CLI‑force-size) | `[photos].force_resolution`. |
| [--http-bind](CLI‑http-bind) | `[server].bind`. |
| [--http-port](CLI‑http-port) | `[server].port`. |
| [--keep-unicode-in-filenames](CLI‑keep-unicode-in-filenames) | `[photos].keep_unicode_in_filenames`. |
| [sync --library](CLI‑library) | `[filters].libraries`. |
| [`--list-albums` / `-l`](CLI‑list-albums) | [`kei list albums`](List). |
| [`--list-libraries`](CLI‑list-libraries) | [`kei list libraries`](List). |
| [--live-photo-mode](CLI‑live-photo-mode) | `[photos].live_photo_mode`. |
| [--live-photo-mov-filename-policy](CLI‑live-photo-mov-filename-policy) | `[photos].live_photo_mov_filename_policy`. |
| [--live-photo-size](CLI‑live-photo-size) | `[photos].live_resolution`. |
| [--max-download-attempts](CLI‑max-download-attempts) | `[download.retry].per_asset`. |
| [--max-retries](CLI‑max-retries) | `[download.retry].per_transfer`. |
| [--metrics-port](CLI‑metrics-port) | `[server].port`. |
| [`--no-incremental`](CLI‑no-incremental) | [`kei reset sync-token`](Reset#sync-token); preserve state/media and review checkpoint consequences first. |
| [--notification-script](CLI‑notification-script) | `[notifications].script`. |
| [--notify-systemd](CLI‑notify-systemd) | `[watch].notify_systemd`. |
| [--pid-file](CLI‑pid-file) | `[watch].pid_file`. |
| [--reconcile-every-n-cycles](CLI‑reconcile-every-n-cycles) | `[watch].reconcile_every_n_cycles`. |
| [--report-json](CLI‑report-json) | `[report].json`. |
| [`--reset-sync-token`](CLI‑reset-sync-token) | [`kei reset sync-token`](Reset#sync-token); clears tokens while retaining download history. |
| [--retry-delay](CLI‑retry-delay) | no setting; the initial delay is derived from `[download.retry].per_transfer`. |
| [--set-exif-datetime](CLI‑set-exif-datetime) | `[metadata].set_exif_datetime`. |
| [--set-exif-description](CLI‑set-exif-description) | `[metadata].set_exif_description`. |
| [--set-exif-gps](CLI‑set-exif-gps) | `[metadata].set_exif_gps`. |
| [--set-exif-rating](CLI‑set-exif-rating) | `[metadata].set_exif_rating`. |
| [--size](CLI‑size) | `[photos].resolution`, plus `edited` and `alternative` for extra variants. |
| [--skip-live-photos](CLI‑skip-live-photos) | `[photos].live_photo_mode = "skip"`. |
| [--skip-photos](CLI‑skip-photos) | `[filters].media`. |
| [--skip-videos](CLI‑skip-videos) | `[filters].media`. |
| [--smart-folder](CLI‑smart-folder) | `[filters].smart_folders`. |
| [--temp-suffix](CLI‑temp-suffix) | `[download].temp_suffix`. |
| [--threads-num](CLI‑threads-num) | `[download].threads`. |
| [--threads](CLI‑threads) | `[download].threads`. |
| [--unfiled](CLI‑unfiled) | `[filters].unfiled`. |
| [--username](CLI‑username) | `[auth].username`. |
| [--watch-with-interval](CLI‑watch-with-interval) | `[watch].interval`. |
| [--xmp-sidecar](CLI‑xmp-sidecar) | `[metadata].xmp_sidecar`. |

For supported one-run flags, use [Sync](Sync#runtime-flags) and command-specific help. This index is historical lookup, not a first-backup procedure.

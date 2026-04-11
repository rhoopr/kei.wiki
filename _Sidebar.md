**Commands**

- `sync` - download photos (default)
- `login` - authenticate / 2FA
- `list albums` / `list libraries`
- `status` / `verify`
- `password set|clear|backend`
- `config setup` / `config show`
- `reset state` / `reset sync-token`

**Getting Started**

- [[Migration from Python|Migration-from-Python]]

**Features**

- [[State Tracking|State-Tracking]]
- [[Authentication]]
- [[Credentials]]
- [[Download Pipeline|Download-Pipeline]]
- [[Content Validation|Content-Validation]]
- [[Live Photos|Live-Photos]]
- [[Content Filtering|Content-Filtering]]
- [[Retry & Resilience|Retry]]
- [[Watch Mode|Watch-Mode]]
- [[EXIF Handling|Exif]]
- [[Folder Structure|Folder-Structure]]
- [[Configuration]]
- [[Docker]]

**CLI Reference - Authentication**

- [[--username|CLI‑username]]
- [[--password|CLI‑password]]
- [[--password-file|CLI‑password-file]]
- [[--password-command|CLI‑password-command]]
- [[--save-password|CLI‑save-password]]
- [[--data-dir|CLI‑data-dir]]
- [[--auth-only|CLI‑auth-only]] (deprecated)
- [[--domain|CLI‑domain]]
- [[--cookie-directory|CLI‑cookie-directory]] (deprecated)
- [[--config|CLI‑config]]

**CLI Reference - Content Selection**

- [[--album|CLI‑album]]
- [[--library|CLI‑library]]
- [[--list-albums|CLI‑list-albums]]
- [[--list-libraries|CLI‑list-libraries]]
- [[--recent|CLI‑recent]]
- [[--skip-videos|CLI‑skip-videos]]
- [[--skip-photos|CLI‑skip-photos]]
- [[--live-photo-mode|CLI‑live-photo-mode]]
- [[--exclude-album|CLI‑exclude-album]]
- [[--filename-exclude|CLI‑filename-exclude]]
- [[--skip-created-before|CLI‑skip-created-before]]
- [[--skip-created-after|CLI‑skip-created-after]]

**CLI Reference - Download Options**

- [[--directory|CLI‑directory]]
- [[--size|CLI‑size]]
- [[--force-size|CLI‑force-size]]
- [[--align-raw|CLI‑align-raw]]
- [[--live-photo-size|CLI‑live-photo-size]]
- [[--live-photo-mov-filename-policy|CLI‑live-photo-mov-filename-policy]]
- [[--folder-structure|CLI‑folder-structure]]
- [[--file-match-policy|CLI‑file-match-policy]]
- [[--keep-unicode-in-filenames|CLI‑keep-unicode-in-filenames]]
- [[--set-exif-datetime|CLI‑set-exif-datetime]]
- [[--threads-num|CLI‑threads-num]]
- [[--max-retries|CLI‑max-retries]]
- [[--retry-delay|CLI‑retry-delay]]
- [[--no-progress-bar|CLI‑no-progress-bar]]
- [[--dry-run|CLI‑dry-run]]
- [[--only-print-filenames|CLI‑only-print-filenames]]

**CLI Reference - Operational**

- [[--watch-with-interval|CLI‑watch-with-interval]]
- [[--notify-systemd|CLI‑notify-systemd]]
- [[--pid-file|CLI‑pid-file]]
- [[--temp-suffix|CLI‑temp-suffix]]
- [[--no-incremental|CLI‑no-incremental]]
- [[--reset-sync-token|CLI‑reset-sync-token]]
- [[--notification-script|CLI‑notification-script]]
- [[--log-level|CLI‑log-level]]

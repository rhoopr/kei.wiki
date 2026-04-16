# --notification-script

```
--notification-script <path>
```

Path to a script that runs when sync events occur. Also configurable via `[notifications] script` in the TOML config.

## Events

| Event | When |
|-------|------|
| `2fa_required` | A 2FA code is needed (session expired in headless mode) |
| `sync_complete` | A sync cycle finished successfully |
| `sync_failed` | A sync cycle had failures |
| `session_expired` | Re-authentication failed |

## Environment variables

Every invocation receives these three variables:

| Variable | Example |
|----------|---------|
| `KEI_EVENT` | `2fa_required` |
| `KEI_MESSAGE` | `Two-factor authentication code required` |
| `KEI_ICLOUD_USERNAME` | `me@example.com` |

For `sync_complete` and `sync_failed` events, additional variables are set with sync statistics. They're absent for `2fa_required` and `session_expired` events, so existing scripts aren't affected.

**Core counts:**

| Variable | Description |
|----------|-------------|
| `KEI_ASSETS_SEEN` | Total assets reported by the API |
| `KEI_DOWNLOADED` | Assets downloaded this cycle |
| `KEI_FAILED` | Assets that failed to download |
| `KEI_SKIPPED` | Assets skipped (all reasons combined) |
| `KEI_INTERRUPTED` | `true` if sync was interrupted |

**Transfer stats:**

| Variable | Description |
|----------|-------------|
| `KEI_BYTES_DOWNLOADED` | Total bytes transferred from CDN |
| `KEI_DISK_BYTES` | Total bytes written to disk (post-EXIF) |
| `KEI_ELAPSED_SECS` | Sync duration in seconds |

**Errors:**

| Variable | Description |
|----------|-------------|
| `KEI_EXIF_FAILURES` | EXIF date-stamp write failures |
| `KEI_STATE_WRITE_FAILURES` | State DB write failures |
| `KEI_ENUMERATION_ERRORS` | API enumeration errors |

**Skip breakdown:**

| Variable | Description |
|----------|-------------|
| `KEI_SKIPPED_BY_STATE` | Already downloaded (in state DB) |
| `KEI_SKIPPED_ON_DISK` | File already exists on disk |
| `KEI_SKIPPED_BY_MEDIA_TYPE` | Filtered by `--skip-videos` / `--skip-photos` |
| `KEI_SKIPPED_BY_DATE_RANGE` | Filtered by `--skip-created-before` / `--skip-created-after` |
| `KEI_SKIPPED_BY_LIVE_PHOTO` | Filtered by `--live-photo-mode skip` |
| `KEI_SKIPPED_BY_FILENAME` | Filtered by `--filename-exclude` |
| `KEI_SKIPPED_BY_EXCLUDED_ALBUM` | Filtered by `--exclude-album` |
| `KEI_SKIPPED_LIVE_PHOTO_VARIANT` | Live photo companion file (AM/PM variant) |
| `KEI_SKIPPED_DUPLICATES` | Collision/dedup skips |
| `KEI_SKIPPED_RETRY_EXHAUSTED` | Exceeded `--max-download-attempts` |
| `KEI_SKIPPED_RETRY_ONLY` | Not failed (skipped in `--retry-failed` mode) |

## Behavior

- **Fire-and-forget** - the script runs in a background task and never blocks the sync.
- **30-second timeout** - if the script hasn't exited after 30 seconds, it's killed.
- **Non-zero exit** - logged as a warning, but doesn't affect the sync.
- **Missing script** - logged as a warning, no error.
- **stderr** - inherited from the parent process, so script errors show up in the kei logs.

## Example

A simple Slack webhook notification:

```bash
#!/bin/bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"kei [$KEI_EVENT]: $KEI_MESSAGE ($KEI_ICLOUD_USERNAME)\"}"
```

```sh
chmod +x notify.sh
kei sync -u me@example.com -d ~/Photos --notification-script ./notify.sh
```

Or in `config.toml`:

```toml
[notifications]
script = "/config/notify.sh"
```

## Related

- [Configuration](Configuration) - TOML config reference
- [Docker](Docker) - headless setup where notifications matter most
- [Authentication](Authentication) - headless MFA flow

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

### Extended variables (sync events only)

For `sync_complete` and `sync_failed` events, 21 additional variables are set. They're absent for `2fa_required` and `session_expired`, so existing scripts that don't reference them keep working.

**Counts:**

| Variable | Description |
|----------|-------------|
| `KEI_ASSETS_SEEN` | Total assets enumerated from the API |
| `KEI_DOWNLOADED` | Successfully downloaded |
| `KEI_FAILED` | Failed downloads |
| `KEI_SKIPPED` | Total skipped (sum of all skip reasons) |
| `KEI_INTERRUPTED` | `true` if the cycle was interrupted by a signal |

**Transfer:**

| Variable | Description |
|----------|-------------|
| `KEI_BYTES_DOWNLOADED` | Bytes received from Apple's CDN |
| `KEI_DISK_BYTES` | Bytes written to disk (includes EXIF) |
| `KEI_ELAPSED_SECS` | Wall-clock seconds for the sync cycle |

**Errors:**

| Variable | Description |
|----------|-------------|
| `KEI_EXIF_FAILURES` | EXIF datetime writes that failed |
| `KEI_STATE_WRITE_FAILURES` | State DB writes that failed |
| `KEI_ENUMERATION_ERRORS` | API enumeration errors |

**Skip breakdown:**

| Variable | Description |
|----------|-------------|
| `KEI_SKIPPED_BY_STATE` | Already downloaded (in state DB) |
| `KEI_SKIPPED_ON_DISK` | File exists on disk |
| `KEI_SKIPPED_BY_MEDIA_TYPE` | Filtered by `--skip-videos` / `--skip-photos` / `--live-photo-mode` |
| `KEI_SKIPPED_BY_DATE_RANGE` | Filtered by `--skip-created-before/after` |
| `KEI_SKIPPED_BY_LIVE_PHOTO` | Live photo skipped by `--live-photo-mode skip` |
| `KEI_SKIPPED_BY_FILENAME` | Matched `--filename-exclude` pattern |
| `KEI_SKIPPED_BY_EXCLUDED_ALBUM` | In an `--exclude-album` |
| `KEI_SKIPPED_LIVE_PHOTO_VARIANT` | AM/PM filename variant of an existing file |
| `KEI_SKIPPED_DUPLICATES` | Duplicate filename with same size |
| `KEI_SKIPPED_RETRY_EXHAUSTED` | Hit `--max-download-attempts` limit |
| `KEI_SKIPPED_RETRY_ONLY` | Skipped because `--retry-failed` is active |

## Behavior

- **Fire-and-forget** - the script runs in a background task and never blocks the sync.
- **30-second timeout** - if the script hasn't exited after 30 seconds, it's killed.
- **Non-zero exit** - logged as a warning, but doesn't affect the sync.
- **Missing script** - logged as a warning, no error.
- **stderr** - inherited from the parent process, so script errors show up in the kei logs.

## Examples

A simple Slack webhook notification:

```bash
#!/bin/bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"kei [$KEI_EVENT]: $KEI_MESSAGE ($KEI_ICLOUD_USERNAME)\"}"
```

A script that includes download stats when available:

```bash
#!/bin/bash
msg="kei [$KEI_EVENT]: $KEI_MESSAGE"
if [ -n "$KEI_DOWNLOADED" ]; then
  msg="$msg - ${KEI_DOWNLOADED} downloaded, ${KEI_SKIPPED} skipped, ${KEI_FAILED} failed"
fi
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"$msg\"}"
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

- [`--report-json`](CLI‑report-json) - structured JSON report with the same stats
- [Configuration](Configuration) - TOML config reference
- [Docker](Docker) - headless setup where notifications matter most
- [Authentication](Authentication) - headless MFA flow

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

The script receives three environment variables:

| Variable | Example |
|----------|---------|
| `ICLOUDPD_EVENT` | `2fa_required` |
| `ICLOUDPD_MESSAGE` | `Two-factor authentication code required` |
| `ICLOUDPD_USERNAME` | `me@example.com` |

## Behavior

- **Fire-and-forget** - the script runs in a background task and never blocks the sync.
- **30-second timeout** - if the script hasn't exited after 30 seconds, it's killed.
- **Non-zero exit** - logged as a warning, but doesn't affect the sync.
- **Missing script** - logged as a warning, no error.
- **stderr** - inherited from the parent process, so script errors show up in the icloudpd-rs logs.

## Example

A simple Slack webhook notification:

```bash
#!/bin/bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"icloudpd [$ICLOUDPD_EVENT]: $ICLOUDPD_MESSAGE ($ICLOUDPD_USERNAME)\"}"
```

```sh
chmod +x notify.sh
icloudpd-rs -u me@example.com -d ~/Photos --notification-script ./notify.sh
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

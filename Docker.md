# Docker

Multi-arch images (amd64 and arm64) are published to `ghcr.io/rhoopr/kei`. The image is based on `debian:bookworm-slim` with `bash` and `curl` included, so notification scripts work out of the box.

## Quick start

```sh
docker pull ghcr.io/rhoopr/kei:latest
```

Run interactively the first time to authenticate:

```sh
docker run -it --rm \
  --name kei \
  -e ICLOUD_USERNAME=me@example.com \
  -e TZ=America/New_York \
  -v ./config:/config \
  -v /path/to/photos:/photos \
  ghcr.io/rhoopr/kei:latest
```

kei prompts for your password, authenticates, and asks for your 2FA code. Once auth succeeds, Ctrl-C and switch to detached mode:

```sh
docker run -d \
  --name kei \
  --restart on-failure \
  --stop-timeout 30 \
  -e ICLOUD_USERNAME=me@example.com \
  -e TZ=America/New_York \
  -v ./config:/config \
  -v /path/to/photos:/photos \
  ghcr.io/rhoopr/kei:latest
```

See [Passwords](#passwords) for how to persist your password for headless operation.

## docker-compose

A `docker-compose.yml` is included in the repo:

```yaml
services:
  kei:
    image: ghcr.io/rhoopr/kei:latest
    container_name: kei
    restart: unless-stopped
    stop_grace_period: 30s
    environment:
      - ICLOUD_USERNAME=${ICLOUD_USERNAME}
      - TZ=${TZ:-UTC}
    volumes:
      - ./config:/config
      - /path/to/photos:/photos
```

Create a `.env` file next to it:

```
ICLOUD_USERNAME=me@example.com
TZ=America/New_York
```

```sh
docker compose up -d
```

The `stop_grace_period` gives in-flight downloads 30 seconds to finish before Docker sends SIGKILL.

## Passwords

The container needs a password to authenticate with Apple. On first run, the interactive prompt handles this (see [First run](#first-run) above). For headless operation afterward, configure a persistent password source.

See [Credentials](Credentials) for the full picture.

**Encrypted credential store** (recommended):

```sh
# Store interactively — run once, then kei decrypts from /config automatically
docker compose run -it --rm kei credential set
```

**Docker secrets:**

```yaml
services:
  kei:
    secrets:
      - icloud_password
    command: >-
      sync --config /config/config.toml
      --cookie-directory /config --directory /photos
      --password-file /run/secrets/icloud_password

secrets:
  icloud_password:
    file: ./icloud_password.txt
```

**Environment variable** (if you prefer simplicity over security):

```yaml
environment:
  - ICLOUD_PASSWORD=${ICLOUD_PASSWORD}
```

## Volumes

| Path | Purpose |
|------|---------|
| `/config` | Cookies, state database, `config.toml`, and `health.json` |
| `/photos` | Downloaded photos and videos |

The default entrypoint runs:

```
kei sync --config /config/config.toml --cookie-directory /config --directory /photos
```

So drop a `config.toml` in your `/config` volume and it gets picked up automatically. If the file doesn't exist, that's fine - the container falls back to environment variables and built-in defaults.

## Config file

A minimal `/config/config.toml` for Docker:

```toml
[watch]
interval = 3600

[notifications]
script = "/config/notify.sh"
```

Username, password, and directory are already handled by the environment variables and volume mounts, so you don't need to repeat them in the config file.

See [Configuration](Configuration) for the full reference.

## Notifications

To get alerted when 2FA is needed (or any other event), set up a notification script. The `./config` directory on your host is volume-mounted as `/config` inside the container, so scripts you place there are immediately available.

**1. Create the script on your host** - for example, a Slack webhook notifier:

```sh
cat > ./config/notify.sh << 'EOF'
#!/bin/bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"kei [$KEI_EVENT]: $KEI_MESSAGE\"}"
EOF
chmod +x ./config/notify.sh
```

**2. Pass any extra env vars** the script needs in your `docker-compose.yml`:

```yaml
    environment:
      - SLACK_WEBHOOK_URL=${SLACK_WEBHOOK_URL}
```

**3. Reference it in your config** (`./config/config.toml`):

```toml
[notifications]
script = "/config/notify.sh"
```

The image includes `bash` and `curl`, so shell scripts just work. See [`--notification-script`](CLI‑notification-script) for the full list of events and environment variables.

## First run

Run the container interactively the first time so kei can prompt for your password and 2FA code:

```sh
docker compose run -it --rm kei
```

This prompts for your password, authenticates with Apple, asks for your 2FA code, and starts an initial sync. Once it completes (or you Ctrl-C after confirming auth works), switch to detached mode:

```sh
docker compose up -d
```

Subsequent runs reuse the session until Apple invalidates it. To avoid entering your password again, store it in the encrypted credential store before going headless:

```sh
docker compose run -it --rm kei credential set
```

See [Credentials](Credentials) for other password options (Docker secrets, `--password-command`, etc.).

### Re-authenticating after session expiry

When Apple invalidates the session, kei fires a `2fa_required` notification and waits. Submit the code from outside the container:

```sh
docker exec kei kei get-code
docker exec -it kei kei submit-code 123456
```

kei detects the session update and automatically resumes syncing.

## Health checks

The Docker image includes a built-in HEALTHCHECK. kei writes a `health.json` file to `/config` after each sync cycle with fields like `last_sync_at`, `consecutive_failures`, and `last_error`.

The HEALTHCHECK marks the container unhealthy when:

- 5 or more consecutive sync failures, or
- No sync has completed in the last 2 hours

You can read the file directly for custom monitoring:

```sh
docker exec kei cat /config/health.json | jq .
```

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Most recent release |
| `v0.6.0` | Specific version |

## Related

- [Credentials](Credentials) - password sources and credential store
- [Configuration](Configuration) - TOML config reference
- [Authentication](Authentication) - 2FA and headless MFA details
- [`--notification-script`](CLI‑notification-script) - event notifications

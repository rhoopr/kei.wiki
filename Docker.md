# Docker

Multi-arch images (amd64 and arm64) are published to `ghcr.io/rhoopr/kei`. The image is based on `debian:bookworm-slim` with `bash` and `curl` included, so notification scripts work out of the box.

## Quick start

```sh
docker pull ghcr.io/rhoopr/kei:latest
```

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

On first run you'll be prompted for 2FA. See [Passwords](#passwords) below for how to provide your iCloud password.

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

The default compose file no longer includes `ICLOUD_PASSWORD` as an environment variable. Env vars are visible in `docker inspect` output, so there are better options. See [Credentials](Credentials) for the full picture.

**Encrypted credential store** (recommended):

```sh
# First run - store interactively
docker exec -it kei kei credential set --username my@email.address

# Subsequent runs decrypt from /config automatically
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

## Handling 2FA

The container can't prompt for a 2FA code interactively. When Apple requires 2FA, kei fires a `2fa_required` notification and waits — no restart loops, no repeated Apple API calls.

Submit the code from outside the container:

```sh
docker exec -it kei kei submit-code 123456
```

kei detects the session update and automatically retries authentication.

To get alerted when this happens, set up a notification script. The `./config` directory on your host is volume-mounted as `/config` inside the container, so scripts you place there are immediately available.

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

1. Start the container: `docker compose up -d`
2. Check logs: `docker logs -f kei`
3. kei authenticates, detects 2FA is needed, logs a hint, and waits
4. Submit the code: `docker exec -it kei kei submit-code 123456`
5. Sync begins. Subsequent runs reuse the session until Apple invalidates it.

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

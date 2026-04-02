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
  -e ICLOUD_USERNAME=me@example.com \
  -e ICLOUD_PASSWORD=mypassword \
  -e TZ=America/New_York \
  -v ./config:/config \
  -v /path/to/photos:/photos \
  ghcr.io/rhoopr/kei:latest
```

## docker-compose

A `docker-compose.yml` is included in the repo:

```yaml
services:
  kei:
    image: ghcr.io/rhoopr/kei:latest
    container_name: kei
    restart: on-failure
    environment:
      - ICLOUD_USERNAME=${ICLOUD_USERNAME}
      - ICLOUD_PASSWORD=${ICLOUD_PASSWORD}
      - TZ=${TZ:-UTC}
    volumes:
      - ./config:/config
      - /path/to/photos:/photos
```

Create a `.env` file next to it:

```
ICLOUD_USERNAME=me@example.com
ICLOUD_PASSWORD=mypassword
TZ=America/New_York
```

```sh
docker compose up -d
```

## Volumes

| Path | Purpose |
|------|---------|
| `/config` | Cookies, state database, and `config.toml` |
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

The container can't prompt for a 2FA code interactively. When Apple requires 2FA, kei fires a `2fa_required` notification and the container stops cleanly (exit 0). With `restart: on-failure`, Docker will not restart it — giving you time to submit the code without hammering Apple's auth endpoints.

Submit the code using a one-off container that shares the same config volume:

```sh
docker run --rm \
  -e ICLOUD_USERNAME=me@example.com \
  -e ICLOUD_PASSWORD=mypassword \
  -v ./config:/config \
  ghcr.io/rhoopr/kei:latest \
  kei submit-code 123456 --cookie-directory /config
```

Then restart the main container:

```sh
docker start kei
```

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
3. kei authenticates, detects 2FA is needed, logs a hint, and the container stops
4. Submit the code (see [Handling 2FA](#handling-2fa) above)
5. Restart the container: `docker start kei`
6. Sync begins. Subsequent runs reuse the session until Apple invalidates it.

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Most recent release |
| `v0.5.0` | Specific version |

## Related

- [Configuration](Configuration) - TOML config reference
- [Authentication](Authentication) - 2FA and headless MFA details
- [`--notification-script`](CLI‑notification-script) - event notifications

# Docker

Multi-arch images (amd64 and arm64) are published to `ghcr.io/rhoopr/icloudpd-rs`. The image is based on `debian:bookworm-slim` with `bash` and `curl` included, so notification scripts work out of the box.

## Quick start

```sh
docker pull ghcr.io/rhoopr/icloudpd-rs:latest
```

```sh
docker run -d \
  --name icloudpd-rs \
  --restart unless-stopped \
  -e ICLOUD_USERNAME=me@example.com \
  -e ICLOUD_PASSWORD=mypassword \
  -e TZ=America/New_York \
  -v ./config:/config \
  -v /path/to/photos:/photos \
  ghcr.io/rhoopr/icloudpd-rs:latest
```

## docker-compose

A `docker-compose.yml` is included in the repo:

```yaml
services:
  icloudpd-rs:
    image: ghcr.io/rhoopr/icloudpd-rs:latest
    container_name: icloudpd-rs
    restart: unless-stopped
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
icloudpd-rs sync --config /config/config.toml --cookie-directory /config --directory /photos
```

So drop a `config.toml` in your `/config` volume and it gets picked up automatically. If the file doesn't exist, that's fine — the container falls back to environment variables and built-in defaults.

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

The container can't prompt for a 2FA code interactively. When Apple requires one, the sync fires a `2fa_required` notification and waits.

Submit the code from outside the container:

```sh
docker exec icloudpd-rs icloudpd-rs submit-code 123456
```

To get alerted when this happens, set up a notification script. The `./config` directory on your host is volume-mounted as `/config` inside the container, so scripts you place there are immediately available.

**1. Create the script on your host** — for example, a Slack webhook notifier:

```sh
cat > ./config/notify.sh << 'EOF'
#!/bin/bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"icloudpd [$ICLOUDPD_EVENT]: $ICLOUDPD_MESSAGE\"}"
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

The image includes `bash` and `curl`, so shell-based scripts work out of the box. See [`--notification-script`](CLI‑notification-script) for the full list of events and environment variables.

## First run

1. Start the container
2. Check logs: `docker logs -f icloudpd-rs`
3. You'll see SRP authentication begin, then a 2FA prompt notification (authentication completes after 2FA)
4. Submit the code: `docker exec icloudpd-rs icloudpd-rs submit-code 123456`
5. Sync begins. Subsequent runs reuse the session until Apple invalidates it.

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Most recent release |
| `v0.3.0` | Specific version |

## Related

- [Configuration](Configuration) — TOML config reference
- [Authentication](Authentication) — 2FA and headless MFA details
- [`--notification-script`](CLI‑notification-script) — event notifications

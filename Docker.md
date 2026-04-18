# Docker

Multi-arch images (amd64 and arm64) are published to `ghcr.io/rhoopr/kei`. The image is based on `debian:bookworm-slim` with `bash` and `curl` included, so notification scripts work out of the box.

## Setup

> **Important:** kei needs a stored password **before** it can run in the background. Without one, the container exits immediately. Follow all three steps below before running headless.

### Step 1 - Create your volumes and config

Pick a directory for kei's config and one for your photos:

```sh
mkdir -p ./config /path/to/photos
```

Optionally create a `./config/config.toml` (see [Config file](#config-file) below). If you skip this, kei uses environment variables and built-in defaults.

### Step 2 - Store your password

<details>
<summary><b>docker compose</b> (recommended)</summary>

Create a `docker-compose.yml`:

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

Then store your password:

```sh
docker compose run -it --rm kei password set --data-dir /config
```

</details>

<details>
<summary><b>docker run</b></summary>

```sh
docker run -it --rm \
  -e ICLOUD_USERNAME=me@example.com \
  -v ./config:/config \
  ghcr.io/rhoopr/kei:latest \
  password set --data-dir /config
```

</details>

This prompts for your iCloud password and encrypts it to the `/config` volume. You only need to do this once.

### Step 3 - Authenticate and complete 2FA

<details>
<summary><b>docker compose</b></summary>

```sh
docker compose run -it --rm kei login --data-dir /config
```

</details>

<details>
<summary><b>docker run</b></summary>

```sh
docker run -it --rm \
  -e ICLOUD_USERNAME=me@example.com \
  -v ./config:/config \
  ghcr.io/rhoopr/kei:latest \
  login --data-dir /config
```

</details>

kei reads the stored password, authenticates with Apple, and prompts for your 2FA code. Exits once auth succeeds.

### Step 4 - Run headless

<details>
<summary><b>docker compose</b></summary>

```sh
docker compose up -d
```

</details>

<details>
<summary><b>docker run</b></summary>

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

</details>

kei runs in the background, syncing your photos. The session and stored credential persist in `/config`, so restarts and re-authentication work automatically.

## Re-authenticating after session expiry

When Apple invalidates the session, kei fires a `2fa_required` notification and waits - no restart loops, no repeated API calls. Submit the code from outside the container:

```sh
docker exec kei kei login get-code
docker exec -it kei kei login submit-code 123456
```

kei detects the session update and automatically resumes syncing. To get alerted when this happens, set up a [notification script](#notifications).

## Passwords

The encrypted credential store (step 2 above) is the recommended approach. There are alternatives if you prefer not to use it:

**Docker secrets:**

```yaml
services:
  kei:
    secrets:
      - icloud_password
    command: >-
      sync --config /config/config.toml
      --data-dir /config --directory /photos
      --password-file /run/secrets/icloud_password

secrets:
  icloud_password:
    file: ./icloud_password.txt
```

**Environment variable** (least secure - visible in `docker inspect`):

```yaml
environment:
  - ICLOUD_PASSWORD=${ICLOUD_PASSWORD}
```

With Docker secrets or `ICLOUD_PASSWORD`, you can skip step 2 and go straight to step 3.

See [Credentials](Credentials) for the full picture, including `--password-command` for external secret managers.

## Volumes

| Path | Purpose |
|------|---------|
| `/config` | Session data, state database, `config.toml`, and `health.json` |
| `/photos` | Downloaded photos and videos |

The default entrypoint runs:

```
kei sync --config /config/config.toml --data-dir /config --directory /photos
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

## Health checks

The Docker image includes a built-in HEALTHCHECK. kei writes a `health.json` file to `/config` after each sync cycle with fields like `last_sync_at`, `consecutive_failures`, and `last_error`.

The HEALTHCHECK marks the container unhealthy when:

- 5 or more consecutive sync failures, or
- No sync has completed in the last 2 hours

You can read the file directly for custom monitoring:

```sh
docker exec kei cat /config/health.json | jq .
```

## Prometheus metrics

For scrape-based monitoring, set [`--metrics-port`](CLI‑metrics-port) (or `KEI_METRICS_PORT`) to expose a Prometheus `/metrics` endpoint and a `/healthz` JSON endpoint on the same port. The image already sets `EXPOSE 9090` as a documentation hint; publish the port to use it:

```yaml
services:
  kei:
    ports:
      - "9090:9090"
    environment:
      - KEI_METRICS_PORT=9090
```

```sh
curl -s localhost:9090/metrics
curl -s localhost:9090/healthz
```

`/healthz` returns `200` when healthy and `503` when degraded, so it can double as a Kubernetes liveness probe. See [`--metrics-port`](CLI‑metrics-port) for the full metric list.

## JSON sync reports

For richer monitoring, use `--report-json` (or the `KEI_REPORT_JSON` env var) to write a structured JSON summary after each cycle. This includes download counts, byte totals, per-reason skip breakdowns, and the resolved config options.

```yaml
    environment:
      - KEI_REPORT_JSON=/config/report.json
```

The file is overwritten each cycle in watch mode, so it always reflects the latest sync. Written atomically (temp file + rename), so readers never see a partial write. See [`--report-json`](CLI‑report-json) for the full schema.

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Most recent release |
| `v0.7.0` | Specific version |

## Related

- [Credentials](Credentials) - password sources and credential store
- [Configuration](Configuration) - TOML config reference
- [Authentication](Authentication) - 2FA and headless MFA details
- [`--notification-script`](CLI‑notification-script) - event notifications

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
      - KEI_CONFIG=/config/config.toml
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
docker exec --user $(id -u):$(id -g) kei kei login get-code
docker exec -it --user $(id -u):$(id -g) kei kei login submit-code 123456
```

kei detects the session update and automatically resumes syncing. To get alerted when this happens, set up a [notification script](#notifications).

Use the same UID/GID that owns your mounted `/config` directory. This matters when the container uses `PUID` / `PGID`: `docker exec` bypasses the entrypoint, so without `--user` these commands can write root-owned session files that the running daemon can't read.

## Running one-off commands

Use `docker exec` to run any kei subcommand against the live container:

```sh
docker exec kei kei status
docker exec kei kei list albums
docker exec kei kei verify --checksums
```

These work because the compose environment sets `KEI_CONFIG=/config/config.toml`, which threads the stored credential and data dir through to whichever subcommand you run. If `KEI_CONFIG` isn't set in your compose file, add it (see step 2) or pass `--config /config/config.toml` on every call.

### Commands that need an exclusive session

`import-existing` authenticates against iCloud and takes the session lock for the duration of the run. Running it via `docker exec` while the main container is mid-sync will fail with a lock contention error.

The cleanest pattern is stop, one-shot, start:

```sh
docker compose stop
docker compose run --rm kei import-existing --download-dir /photos
docker compose start
```

`login get-code` and `login submit-code` are the exceptions - the watch loop releases the lock during its idle sleep, and those commands retry briefly on contention, so the `docker exec --user` recipes in the previous section work as written.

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
      --data-dir /config --download-dir /photos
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

## Run as a non-root user (PUID/PGID)

By default the container runs as root and writes root-owned files to your `/photos` mount. That's fine for most desktop setups but causes problems on NAS boxes (Synology, Unraid, TrueNAS Scale) where downstream indexers expect host-user-owned files.

Set `PUID` and `PGID` in your environment and the entrypoint will fix ownership on `/config` and `/photos`, then drop privileges via `gosu` before running kei:

```yaml
environment:
  - PUID=1000
  - PGID=1000
```

The chown step uses `find -not -uid` so it only touches files whose owner doesn't already match `PUID`. On steady-state restarts that's nothing, so a multi-TB photo volume isn't paying a recursive-chown cost on every container start. No user is created inside the container - `gosu` accepts the numeric `uid:gid` directly.

`PUID` and `PGID` must both be set and numeric. Setting only one, or passing a non-numeric value, exits with a clear error. Find your host user's IDs with `id <user>`. Synology Container Manager users: see the [Synology page](Synology) for the full setup, including the typical `PUID=1026 PGID=100`.

## Volumes

| Path | Purpose |
|------|---------|
| `/config` | Session data, state database, `config.toml`, and `health.json` |
| `/photos` | Downloaded photos and videos |

The image sets `KEI_WATCH_WITH_INTERVAL=86400` and the default command runs:

```
kei sync --config /config/config.toml --data-dir /config --download-dir /photos
```

So drop a `config.toml` in your `/config` volume and it gets picked up automatically. If the file does not exist, that is fine - the container falls back to environment variables and built-in defaults. A `[watch] interval` value in the file overrides the image's 24-hour `KEI_WATCH_WITH_INTERVAL` default.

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

The Docker image includes a built-in `HEALTHCHECK` that curls the container's own `/healthz` endpoint:

```
HEALTHCHECK CMD curl -f http://localhost:9090/healthz || exit 1
```

kei's HTTP server starts automatically in watch mode (the default image entrypoint) and binds `0.0.0.0:9090` inside the container. The check flips the container to `unhealthy` when `/healthz` returns 503 - either from several consecutive failed sync cycles or because the last success is older than roughly two watch intervals.

To move the server to another port, pass `--http-port` or set `KEI_HTTP_PORT`. The `HEALTHCHECK` curls `localhost:9090` literally, so if you change the port you also need to override the healthcheck (either in compose with `healthcheck:` or by rebuilding the image).

A parallel `health.json` file is written to `/config` after each sync cycle with the same fields served at `/healthz` (`last_sync_at`, `consecutive_failures`, `last_error`, ...), useful for tools that prefer a file over HTTP:

```sh
docker exec kei cat /config/health.json | jq .
```

## Prometheus metrics

The same HTTP server also exposes Prometheus metrics at `/metrics`. Nothing needs to be enabled - in watch mode (the default image entrypoint) the listener is already up on port 9090. Just publish the port:

```yaml
services:
  kei:
    ports:
      - "9090:9090"
```

```sh
curl -s localhost:9090/metrics
curl -s localhost:9090/healthz
```

`/healthz` returns `200` when healthy and `503` when degraded, so it can double as a Kubernetes liveness probe. Use `KEI_HTTP_PORT` to change the port; see [`--http-port`](CLI‑http-port) for the full metric list and deprecation notes on the old `--metrics-port` / `KEI_METRICS_PORT` names.

## JSON sync reports

For richer monitoring, use `--report-json`, `KEI_REPORT_JSON`, or `[report] json` to write a structured JSON summary after each cycle. This includes download counts, byte totals, per-reason skip breakdowns, and the resolved config options.

```yaml
    environment:
      - KEI_REPORT_JSON=/config/report.json
```

The file is overwritten each cycle in watch mode, so it always reflects the latest sync. Written atomically (temp file + rename), so readers never see a partial write. See [`--report-json`](CLI‑report-json) for the full schema.

## Tags

Published on release and on every push to `main`:

| Tag pattern | Example | Description |
|-------------|---------|-------------|
| `latest` | `latest` | Most recent release (only built from the default branch) |
| `X.Y.Z` | `0.11.0` | Specific release (semver, no `v` prefix) |
| `X.Y` | `0.11` | Latest patch of a given minor release |
| `<short-sha>` | `79ce1de` | Exact commit from `main` |

Pin to `X.Y.Z` in production so upgrades are intentional.

## Related

- [Credentials](Credentials) - password sources and credential store
- [Configuration](Configuration) - TOML config reference
- [Authentication](Authentication) - 2FA and headless MFA details
- [Synology](Synology) - Container Manager setup and Synology Photos integration
- [`--notification-script`](CLI‑notification-script) - event notifications

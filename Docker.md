# Docker

Multi-arch images are published to `ghcr.io/rhoopr/kei`. The image is based on `debian:bookworm-slim` with `bash` and `curl` included, so notification scripts work out of the box.

The current image runs:

```sh
kei service run --config /config/config.toml
```

It also sets:

```sh
KEI_DATA_DIR=/config
MALLOC_ARENA_MAX=2
```

`KEI_DATA_DIR` keeps sessions, the state DB, credentials, and health data on the mounted config volume. `MALLOC_ARENA_MAX=2` keeps glibc from reserving large per-thread malloc arenas during long watch runs. RSS is about the same; VSZ is lower.

## Setup

Create a config directory and a photo directory:

```sh
mkdir -p ./config /path/to/photos
```

Create `./config/config.toml`:

```toml
[auth]
username = "me@example.com"

[download]
directory = "/photos"

[watch]
interval = 86400
```

For every TOML option, default, and valid value, see [Configuration](Configuration) or the copy/paste [`example.config.toml`](https://github.com/rhoopr/kei/blob/main/example.config.toml).

Compose file:

```yaml
services:
  kei:
    image: ghcr.io/rhoopr/kei:latest
    container_name: kei
    restart: unless-stopped
    stop_grace_period: 30s
    environment:
      - TZ=${TZ:-UTC}
      # Already set by the image. Keep this for lower VSZ in long watch runs.
      # - MALLOC_ARENA_MAX=2
      # ICLOUD_USERNAME still works for automation if you prefer env over [auth].username.
      # - ICLOUD_USERNAME=${ICLOUD_USERNAME}
    volumes:
      - ./config:/config
      - /path/to/photos:/photos
```

Start it:

```sh
docker compose up -d
```

`service run` keeps the container alive. If `[watch].interval` is missing, it falls back to once per day.

## Passwords

Use one of these approaches.

### Stored credential

Run once, interactively:

```sh
docker compose run -it --rm kei password set
```

This stores the encrypted credential under `/config`.

### Docker secret

```yaml
services:
  kei:
    secrets:
      - icloud_password
    command:
      - service
      - run
      - --config
      - /config/config.toml
      - --password-file
      - /run/secrets/icloud_password

secrets:
  icloud_password:
    file: ./icloud_password.txt
```

### Environment variable

```yaml
environment:
  - ICLOUD_PASSWORD=${ICLOUD_PASSWORD}
```

This is the least private option because `docker inspect` can show env vars.

## First login and 2FA

Run a one-shot login before leaving the container headless:

```sh
docker compose run -it --rm kei login
```

When Apple later asks for 2FA, the running worker sends a `2fa_required` notification if configured and waits. Submit the code from outside the container:

```sh
docker exec --user $(id -u):$(id -g) kei kei login get-code
docker exec -it --user $(id -u):$(id -g) kei kei login submit-code 123456
```

Use the same UID/GID that owns your mounted `/config` directory. `docker exec` bypasses the entrypoint, so without `--user` these commands can write root-owned session files that the running daemon can't read.

## One-off commands

Use `docker exec` against the live container:

```sh
docker exec kei kei status
docker exec kei kei list albums
docker exec kei kei verify --checksums
docker exec kei kei import-existing --config /config/config.toml
```

For `docker run --rm`, override the default service command:

```sh
docker run --rm -v "$PWD/config:/config" -v "/path/to/photos:/photos" ghcr.io/rhoopr/kei:latest sync --config /config/config.toml --dry-run
```

## Run as a non-root user (PUID/PGID)

Set `PUID` and `PGID` when the container should write files as a host user, which is common on NAS installs:

```yaml
environment:
  - PUID=1000
  - PGID=1000
```

Both must be set and numeric. Find your host user's IDs with `id <user>`. Synology Container Manager users should see [Synology](Synology).

## Volumes

| Path | Purpose |
|------|---------|
| `/config` | Session data, state database, `config.toml`, credentials, and `health.json` |
| `/photos` | Downloaded photos and videos |

## Notifications

Place a script in the mounted config directory and reference it from TOML:

```toml
[notifications]
script = "/config/notify.sh"
```

The script receives `KEI_EVENT`, `KEI_MESSAGE`, `KEI_ICLOUD_USERNAME`, and sync summary variables.

## Health checks

The Docker image includes a `HEALTHCHECK` that curls the container's own `/healthz` endpoint:

```text
HEALTHCHECK CMD curl -f http://localhost:9090/healthz || exit 1
```

The HTTP server starts in watch/service mode and binds `0.0.0.0:9090` by default. Configure it in TOML:

```toml
[server]
bind = "0.0.0.0"
port = 9090
```

If you change the port, override the Docker healthcheck too. The packaged `HEALTHCHECK` curls port 9090 literally.

`/config/health.json` is also written after each sync cycle for tools that prefer a file.

## Prometheus metrics

The same HTTP server exposes `/metrics`. Publish the port if you want to scrape it from the host:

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

## JSON sync reports

Set a report path in TOML:

```toml
[report]
json = "/config/sync_report.json"
```

The file is overwritten atomically after each cycle.

See [Reports and Metrics](Reports-and-Metrics) for report fields, metrics, health, and notification script variables.

## Tags

Release tags publish semver tags plus `latest`. Source changes on `main` publish `main` and the commit short SHA.

| Tag pattern | Example | Description |
|-------------|---------|-------------|
| `latest` | `latest` | Most recent release from the default branch |
| `X.Y.Z` | `0.22.8` | Specific release |
| `X.Y` | `0.22` | Latest patch of a given minor release |
| `main` | `main` | Current default branch image |
| `<short-sha>` | `79ce1de` | Exact build commit |

Pin to `X.Y.Z` in production so upgrades are intentional.

## Foreground versus unattended authentication

Headless foreground login or one-shot sync exits with code 3 if 2FA needs action.
Use `kei login get-code` and `kei login submit-code <CODE>` with the same account
configuration, then retry the foreground command. Watch/service processes wait
and resume from saved session state. Stored password-file/command sources avoid
headless prompts. See [Authentication](Authentication) and [Credentials](Credentials).

## Version and upgrade checks

Main builds and release packages can differ. Merging source does not publish
archives or update Docker `latest` or Homebrew. Read [Upgrade](Upgrade) before
changing versions; back up state and keep historical migration guides scoped to
their release. Use [Backup maintenance](Backup-Maintenance) for repair commands.

## Related

- [v0.20 Migration](v0.20-Migration)
- [Credentials](Credentials)
- [Reports and Metrics](Reports-and-Metrics)
- [Configuration](Configuration)
- [Authentication](Authentication)
- [Synology](Synology)

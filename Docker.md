# Docker

> Guide links labeled "Draft" point to unmerged [PR #1018](https://github.com/rhoopr/kei/pull/1018), pinned to its documentation revision. Their procedures target released v0.25.3 behavior; they are not released documentation. Other release links remain pinned to v0.25.3.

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

For every TOML option, default, and valid value, see [Configuration](Configuration) or the copy/paste [`example.config.toml`](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/example.config.toml).

Compose file:

```yaml
services:
  kei:
    image: ghcr.io/rhoopr/kei:0.25.3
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

Complete password storage and first login below before starting the unattended worker. For a new installation, follow the [Draft: bounded first-backup lesson](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/docker-first-backup.md); it uses an empty destination and a one-shot trial before service mode.

`service run` keeps the container alive. If `[watch].interval` is missing, it falls back to once per day.

## Passwords

Use one of these approaches.

### Stored credential

Run once, interactively:

```sh
docker compose run -it --rm kei password set --config /config/config.toml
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
docker compose run -it --rm kei login --config /config/config.toml
```

After a one-shot trial and media checks, start the worker:

```sh
docker compose up -d
```

When Apple later asks for 2FA, the running worker sends a `2fa_required` notification if configured and waits. Submit the code from outside the container:

```sh
docker exec --user UID:GID kei kei login get-code --config /config/config.toml
docker exec -it --user UID:GID kei kei login submit-code 123456 --config /config/config.toml
```

Replace `UID:GID` with the numeric owner of the mounted `/config`: the configured PUID/PGID, or `0:0` for the default root setup. The host shell user can have different IDs, especially on a NAS. `docker exec` bypasses the entrypoint, so without `--user` these commands can write root-owned session files that the running daemon can't read.

## One-off commands

Use the same config owner as above. Local state inspection can migrate an older owned database, so follow [Upgrade](Upgrade) before using a newer image:

```sh
docker exec --user UID:GID kei kei status --config /config/config.toml
docker exec --user UID:GID kei kei verify --checksums --config /config/config.toml
```

Provider-backed listing/import should use a stopped worker and a separate one-off container. Run these on the Docker host in the Compose project directory:

```sh
docker compose stop kei
docker compose run --rm -it kei list albums --config /config/config.toml
docker compose run --rm -it kei import-existing --config /config/config.toml --dry-run
```

Follow [Import Existing](Import-Existing), inspect unmatched results and confirm the layout before actual adoption. Its real command is `docker compose run --rm -it kei import-existing --config /config/config.toml`. Restart unattended operation with `docker compose up -d` only after reviewing the intended operation's result. Do not run a second sync/import against the same active account.

For `docker run --rm`, override the default service command:

```sh
docker run --rm -v "$PWD/config:/config" -v "/path/to/photos:/photos" ghcr.io/rhoopr/kei:0.25.3 sync --config /config/config.toml --dry-run
```

That preview still initializes the wrapper and authenticates; review [PUID/PGID ownership effects](#run-as-a-non-root-user-puidpgid) before using a populated archive.

## Run as a non-root user (PUID/PGID)

Set `PUID` and `PGID` when the container should write files as a host user, which is common on NAS installs:

```yaml
environment:
  - PUID=1000
  - PGID=1000
```

Both must be set and numeric. Find the intended host owner's IDs with `id <user>`. Synology Container Manager users should see [Synology](Synology).

On ordinary startup, setting both IDs recursively traverses `/config` and `/photos` and repairs mismatched ownership before dropping privileges. This can change file ownership or take time on a populated archive. To keep photo ownership host-managed, set `KEI_CHOWN_PHOTOS=0` and prepare writable photo permissions yourself; `/config` still receives ownership initialization. Without PUID/PGID the image runs root without that repair. Review these effects before mounting an existing archive. Stable `support-export` skips volume ownership initialization; see [Support](Support).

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
HEALTHCHECK CMD curl -fsS "http://localhost:${KEI_HEALTHCHECK_PORT:-9090}/healthz" || exit 1
```

The HTTP server starts in watch/service mode and binds `0.0.0.0:9090` by default. Configure it in TOML:

```toml
[server]
bind = "0.0.0.0"
port = 9090
```

If you change `[server].port`, set the container environment variable `KEI_HEALTHCHECK_PORT` to the same port. Host port publishing is separate. The packaged check defaults to 9090, runs every 60 seconds and has a 15-minute start period. For a disabled/unreachable listener, review the deployment check explicitly; sync health is not process liveness. See [Incomplete backups](Incomplete-Backups).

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

Stable guidance here targets v0.25.3. Read [Upgrade](Upgrade) before opening existing state with a newer binary/image. Main and package versions can differ; [Development](Development) is revision-scoped. [Backup maintenance](Backup-Maintenance) distinguishes inspection from explicit repair.

## Related

- [v0.20 Migration](v0.20-Migration)
- [Credentials](Credentials)
- [Reports and Metrics](Reports-and-Metrics)
- [Configuration](Configuration)
- [Authentication](Authentication)
- [Synology](Synology)

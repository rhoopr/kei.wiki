# Synology

kei runs on a Synology NAS via Container Manager (DSM 7.2+). The image is the same multi-arch `ghcr.io/rhoopr/kei:latest` used everywhere else; this page covers the Synology-specific setup so kei's output ends up in the right place and Synology Photos can index it.

If you just want a working setup and don't need to know why each step exists, follow the [quickstart](#quickstart) below. The rest of the page is reference.

## Quickstart

1. **Pick a host directory inside the Synology Photos library.** For a personal library: `/volume1/homes/<your-user>/Photos/PhotoLibrary/kei`. For the shared library: `/volume1/photo/kei`. Create it from File Station or via SSH.

2. **Get your numeric UID and GID.** SSH into DSM and run `id <your-user>`. On a default DSM install you'll see `uid=1026(<user>) gid=100(users)`. Write these down; you'll need them as `PUID` and `PGID`.

3. **Create the kei config directory** under `/volume1/docker/kei/config` (or wherever you keep container configs).

4. **Open Container Manager > Project**, create a new project, and paste this `docker-compose.yml`:

    ```yaml
    services:
      kei:
        image: ghcr.io/rhoopr/kei:latest
        container_name: kei
        restart: unless-stopped
        stop_grace_period: 30s
        environment:
          - TZ=America/New_York
          # Already set by the image. Keep this for lower VSZ in long watch runs.
          # - MALLOC_ARENA_MAX=2
          - PUID=1026
          - PGID=100
        volumes:
          - /volume1/docker/kei/config:/config
          - /volume1/homes/your-user/Photos/PhotoLibrary/kei:/photos
    ```

5. **Create `/volume1/docker/kei/config/config.toml`:**

    ```toml
    [auth]
    username = "you@example.com"

    [download]
    directory = "/photos"

    [watch]
    interval = 86400
    ```

6. **Store your iCloud password.** From the DSM terminal or Container Manager's container terminal, with the project running:

    ```sh
    docker exec -it kei kei password set
    ```

7. **Complete first-run 2FA.** Same place:

    ```sh
    docker exec -it kei kei login
    ```

    Approve the 2FA prompt on a trusted Apple device, then enter the code.

8. **Restart the project from Container Manager.** kei picks up the stored credentials and starts syncing. Synology Photos's universal scanner picks up new files via inotify within seconds.

That's it for the common case. The rest of this page covers the parts that aren't obvious.

## Why PUID and PGID matter on Synology

Without these set, kei writes root-owned files into your `/photos` mount. Synology Photos indexes on behalf of a regular user account and won't see those files. See [Docker > Run as a non-root user](Docker#run-as-a-non-root-user-puidpgid) for the general mechanism. The Synology-specific bit: `PUID=1026 PGID=100` matches the first regular DSM user and the `users` group on a default install. Run `id <your-user>` on DSM if you're not sure.

## Directory layout choices

Three sensible places to point `/photos`:

| Mount target | Result | When to pick |
|--------------|--------|--------------|
| `/volume1/homes/<user>/Photos/PhotoLibrary/kei` | Synology Photos personal library | Single-user backup |
| `/volume1/photo/kei` (DSM 6) or under a Photos shared-space path (DSM 7) | Synology Photos shared library | Shared family library |
| `/volume1/docker/kei/photos` | Plain volume; not indexed by Photos | You don't want Synology Photos involved |

Inside that, kei's default `[download].folder_structure = "%Y/%m/%d"` writes year/month/day directories for unfiled photos. Album and smart-folder passes use their own templates. Synology Photos handles arbitrary subdirectory layouts; albums in the Photos UI are created from top-level folder names if you point at a directory it considers an album root.

## First-run 2FA from a NAS

Synology DSM defaults to SSH being available only to admins. Two options for running the interactive 2FA prompt:

- **Container Manager terminal.** Open the running container and pick "Terminal > Bash". Run `kei login`. Enter the code when prompted.
- **SSH.** Enable SSH in Control Panel > Terminal & SNMP, log in as an admin user, then `sudo docker exec -it kei kei login`.

Once 2FA is done, kei stores the session in `/config` and reauths automatically until Apple invalidates the session (every few months). Set up a [notification script](#notify-on-session-expiry) so you find out as soon as it does.

## Sync completion notifications and reindexing

Synology Photos's universal scanner uses inotify and picks up new files within seconds, so for most setups you don't need to do anything explicit. If you want a DSM notification when a sync finishes, set `[notifications].script`.

A starter is in the kei repo at [`scripts/notify-synology-photos.sh`](https://github.com/rhoopr/kei/blob/main/scripts/notify-synology-photos.sh). It sends a DSM notification (using the documented `SYNO.Core.Notification.Mail` API, stable since DSM 6) with the sync stats. To use it, drop it in `/volume1/docker/kei/config/notify.sh`, make it executable, and add to your config:

```toml
[notifications]
script = "/config/notify.sh"
```

You'll need to set `SYNOLOGY_URL`, `SYNOLOGY_USERNAME`, and `SYNOLOGY_PASSWORD` (or pass via Docker secrets) for the script to authenticate.

For explicit reindexing, the safest path is SSH from the host to the NAS and run `synoindex -R /volume1/photo/kei`. The script has a commented-out section that does this if you set up key-based SSH from the container; the Synology Photos web reindex API exists but the exact endpoint varies across DSM versions and isn't officially documented for third-party use, so sending an explicit reindex via the web API isn't recommended.

## Notify on session expiry

When Apple invalidates the session, kei fires a `session_expired` or `2fa_required` event and waits for you to submit a code. Wire `[notifications].script` to a script that filters on `$KEI_EVENT` and posts to DSM Notification Center. The [included Synology example](https://github.com/rhoopr/kei/blob/main/scripts/notify-synology-photos.sh) is a copy-and-adapt starting point.

## Health checks and metrics port

Container Manager respects the image's `HEALTHCHECK` and surfaces the same `/healthz` and `/metrics` endpoints documented in [Docker > Health checks](Docker#health-checks) and [Prometheus metrics](Docker#prometheus-metrics). Some older DSM 6.x setups used 9090 for Cockpit; if that conflicts, set `[server].port = 9091`, republish the port, and override the Docker healthcheck because the packaged check curls 9090.

## Troubleshooting

**"Permission denied" writing to `/photos`.** PUID/PGID don't match the directory owner. SSH in and run `ls -ln /volume1/homes/<user>/Photos/PhotoLibrary/kei` to see the actual UID, then update `PUID`/`PGID` in the compose file and recreate the container.

**Synology Photos doesn't see new files.** Universal scanner may be paused or excluded. Settings > Photos > Library > make sure the path containing kei's output is included. If it is, try a manual reindex via the script above; inotify can lag on heavily loaded volumes.

**Container restart loop with "no stored password".** kei needs a stored password before running headless. Re-run step 5 from the quickstart.

**ARM-based DS218j or older.** Image is `linux/arm64`; ARMv7 is not published. Either run on a modern ARM64 unit (DS220+, DS920+, etc.) or build from source on the older NAS.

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

- [Docker](Docker) - general Docker setup, Compose, password options
- [Configuration](Configuration) - TOML config
- [Configuration](Configuration) - `[notifications].script`
- [Authentication](Authentication) - 2FA flow details
- [Credentials](Credentials) - password backends

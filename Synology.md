# Synology

> Guide links labeled "Draft" point to unmerged [PR #1018](https://github.com/rhoopr/kei/pull/1018), pinned to its documentation revision. Their procedures target released v0.25.3 behavior; they are not released documentation. Other release links remain pinned to v0.25.3.

kei runs on a Synology NAS via Container Manager (DSM 7.2+). The draft examples pin the multi-arch stable image `ghcr.io/rhoopr/kei:0.25.3`; this page covers the Synology-specific setup so kei's output ends up in the right place and Synology Photos can index it.

For a new empty destination, follow the [quickstart](#quickstart) below after reviewing [account compatibility](Authentication). The remaining sections contain task details, reference and background. These DSM/platform instructions were reviewed against source but have not been executed on a physical NAS for this documentation pass.

## Quickstart

1. **Pick a host directory inside the Synology Photos library.** For a personal library: `/volume1/homes/<your-user>/Photos/PhotoLibrary/kei`. For the shared library: `/volume1/photo/kei`. Create it from File Station or via SSH.

2. **Get your numeric UID and GID.** SSH into DSM and run `id <your-user>`. On a default DSM install you'll see `uid=1026(<user>) gid=100(users)`. Write these down; you'll need them as `PUID` and `PGID`.

3. **Create the kei config directory** under `/volume1/docker/kei/config` (or wherever you keep container configs).

4. **Prepare the project Compose file** with these mounts and the numeric IDs you checked. Keep unattended startup stopped until password, login and the trial below are complete. Container Manager project controls vary by DSM version; the one-off commands below run on the Docker host in the directory containing this file, not inside a container terminal:

    ```yaml
    services:
      kei:
        image: ghcr.io/rhoopr/kei:0.25.3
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

5. **Create `/volume1/docker/kei/config/config.toml` before starting the worker:**

    ```toml
    [auth]
    username = "you@example.com"

    [download]
    directory = "/photos"

    [watch]
    interval = 86400
    ```

6. **Store your iCloud password before starting the worker.** From a Docker-host terminal in the project directory:

    ```sh
    docker compose run --rm -it kei password set --config /config/config.toml
    ```

7. **Complete first-run 2FA.** Same place:

    ```sh
    docker compose run --rm -it kei login --config /config/config.toml
    ```

    Approve the 2FA prompt on a trusted Apple device, then enter the code.

8. **Try one small foreground sync before service mode.** For this trial, temporarily omit `[watch].interval` from the saved TOML so plain `sync` remains one-shot:

    ```sh
    docker compose run --rm -it kei sync --config /config/config.toml --recent 10
    docker compose run --rm kei status --config /config/config.toml
    ```

    Inspect warnings and pending work, then open expected selected media under the host photo path. Ten asset candidates can produce more or fewer than ten files. Follow the [Draft: complete Docker lesson](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/docker-first-backup.md) for checks and credential alternatives.

9. **Restore the intended watch interval, then start the project.** The unattended worker uses the saved selection without the trial's one-run recent cap. Synology Photos indexing is separate from Kei completion; verify it on your DSM/library setup.

That's it for the common case. The rest of this page covers the parts that aren't obvious.

## Why PUID and PGID matter on Synology

Without these set, the container runs as root and may leave media that the intended Synology Photos user cannot read. Visibility also depends on DSM permissions and indexing configuration. See [Docker > Run as a non-root user](Docker#run-as-a-non-root-user-puidpgid) for the general mechanism. `PUID=1026 PGID=100` is an example from a default DSM setup, not a universal owner. Always use `id <your-user>` on your NAS and replace the example values.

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

- **Container Manager terminal.** Check which numeric user the terminal uses before any auth/state-writing command. It must match the owner of `/config`. If the UI cannot select that owner, use the host SSH route below.
- **SSH on the Docker host.** If you already use an authorized DSM host terminal, run `docker exec -it --user UID:GID kei kei login --config /config/config.toml`. Replace `UID:GID` with the project's actual numeric PUID/PGID, not the SSH administrator's IDs. Use the host's required Docker privileges; this guide does not require changing SSH/security settings for a trial.

Once 2FA is done, kei stores the session in `/config` and reauths automatically until Apple invalidates the session (with no guaranteed lifetime). Set up a [notification script](#notify-on-session-expiry) so you find out as soon as it does.

## Sync completion notifications and reindexing

Synology Photos commonly uses inotify to discover new files. Timing and visibility depend on DSM, permissions and library configuration; confirm results on your NAS rather than treating an indexing delay as a failed Kei download. If you want a DSM notification when a sync finishes, set `[notifications].script`.

A starter is in the kei repo at [`scripts/notify-synology-photos.sh`](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/scripts/notify-synology-photos.sh). It sends a DSM notification (using the documented `SYNO.Core.Notification.Mail` API, stable since DSM 6) with the sync stats. To use it, drop it in `/volume1/docker/kei/config/notify.sh`, make it executable, and add to your config:

```toml
[notifications]
script = "/config/notify.sh"
```

You'll need to set `SYNOLOGY_URL`, `SYNOLOGY_USERNAME`, and `SYNOLOGY_PASSWORD` (or pass via Docker secrets) for the script to authenticate.

For explicit reindexing, the safest path is SSH from the host to the NAS and run `synoindex -R /volume1/photo/kei`. The script has a commented-out section that does this if you set up key-based SSH from the container; the Synology Photos web reindex API exists but the exact endpoint varies across DSM versions and isn't officially documented for third-party use, so sending an explicit reindex via the web API isn't recommended.

## Notify on session expiry

When Apple invalidates the session, kei fires a `session_expired` or `2fa_required` event and waits for you to submit a code. Wire `[notifications].script` to a script that filters on `$KEI_EVENT` and posts to DSM Notification Center. The [included Synology example](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/scripts/notify-synology-photos.sh) is a copy-and-adapt starting point.

## Health checks and metrics port

Container Manager respects the image's `HEALTHCHECK` and surfaces the same `/healthz` and `/metrics` endpoints documented in [Docker > Health checks](Docker#health-checks) and [Prometheus metrics](Docker#prometheus-metrics). Some older DSM 6.x setups used 9090 for Cockpit; if that conflicts, set `[server].port = 9091`, set `KEI_HEALTHCHECK_PORT=9091` in the container environment, and publish the intended host port. These are separate settings.

## Troubleshooting

**"Permission denied" writing to `/photos`.** PUID/PGID don't match the directory owner. SSH in and run `ls -ln /volume1/homes/<user>/Photos/PhotoLibrary/kei` to see the actual UID, then update `PUID`/`PGID` in the compose file and recreate the container.

**Synology Photos doesn't see new files.** Universal scanner may be paused or excluded. Settings > Photos > Library > make sure the path containing kei's output is included. If it is, try a manual reindex via the script above; inotify can lag on heavily loaded volumes.

**Container restart loop with "no stored password".** kei needs a stored password before running headless. Re-run the password-storage step 6 with the same config and intended owner.

**Unsupported CPU architecture.** Published Docker platforms are `linux/amd64` and `linux/arm64`; ARMv7 is not published. Check the exact NAS model against vendor CPU specifications and the image platform. Model names such as DS218j, DS220+ or DS920+ are not interchangeable architecture labels. Source builds and runtime on older NAS models remain unqualified here.

## Foreground versus unattended authentication

Headless foreground login or one-shot sync exits with code 3 if 2FA needs action.
Use `kei login get-code` and `kei login submit-code <CODE>` with the same account
configuration, then retry the foreground command. Watch/service processes wait
and resume from saved session state. Stored password-file/command sources avoid
headless prompts. See [Authentication](Authentication) and [Credentials](Credentials).

## Version and upgrade checks

Stable guidance here targets v0.25.3. Read [Upgrade](Upgrade) before opening existing state with a newer binary/image. Main and package versions can differ; [Development](Development) is revision-scoped. [Backup maintenance](Backup-Maintenance) distinguishes inspection from explicit repair.

## Related

- [Docker](Docker) - general Docker setup, Compose, password options
- [Configuration](Configuration) - TOML config
- [Configuration](Configuration) - `[notifications].script`
- [Authentication](Authentication) - 2FA flow details
- [Credentials](Credentials) - password backends

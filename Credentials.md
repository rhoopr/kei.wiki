# Credentials

kei supports multiple ways to provide your iCloud password, from interactive prompts to external secret managers.

## Password sources

These are checked in order. The first one that provides a value wins.

| Source | Flag / env var | When it's evaluated |
|--------|---------------|---------------------|
| CLI flag | `--password` or `ICLOUD_PASSWORD` | Once at startup |
| File | `--password-file` | Each auth attempt |
| Command | `--password-command` | Each auth attempt |
| Credential store | `--save-password` or `password set` | Each auth attempt |
| Interactive prompt | (none) | Each auth attempt |

"Each auth attempt" matters in watch mode. If Apple invalidates the session mid-run, kei re-authenticates by evaluating the password source again. For `--password-file` and `--password-command`, this means you can rotate secrets without restarting.

`--password`, `--password-file`, and `--password-command` are mutually exclusive. Clap rejects them at parse time.

## Credential store

The `password` subcommand manages stored passwords:

```sh
# Store a password (prompts interactively)
kei password set --username my@email.address

# Remove a stored password
kei password clear --username my@email.address

# Show which backend is active
kei password backend
```

> The old `credential` subcommand still works as an alias.

### Backends

On native platforms, kei uses the OS keyring:

- **macOS** - Keychain (via Security framework)
- **Linux** - Secret Service D-Bus API (GNOME Keyring, KDE Wallet)
- **Windows** - Credential Manager

In environments without a keyring - Docker containers, headless servers, SSH sessions - kei falls back to an AES-256-GCM encrypted file in the data directory. The encryption key is stored alongside the ciphertext, so this protects against casual exposure (`grep`, `cat`, accidental backups) but not against an attacker with filesystem access. For stronger protection, use `--password-command` with an external secret manager.

`password backend` tells you which one is active.

## Docker

The `docker-compose.yml` includes commented examples for each approach. From most to least secure:

**Encrypted credential store** (recommended for Docker)

```sh
# Store the password interactively - run once, then kei decrypts from /config automatically
docker compose run -it --rm kei password set --data-dir /config
```

**Docker secrets**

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

**Environment variable** (least secure - visible in `docker inspect`)

```yaml
environment:
  - ICLOUD_PASSWORD=${ICLOUD_PASSWORD}
```

## Password security

Regardless of source, passwords are handled as `SecretString` values internally. They're auto-zeroized when dropped and redacted from `Debug` / `Display` output. The `ICLOUD_PASSWORD` environment variable is cleared from the process after reading.

Config files containing a `password` field log a warning if they're group/world-readable.

## Related

- [`--password`](CLI‑password)
- [`--password-file`](CLI‑password-file)
- [`--password-command`](CLI‑password-command)
- [`--save-password`](CLI‑save-password)
- [Authentication](Authentication)

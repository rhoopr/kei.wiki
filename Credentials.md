# Credentials

kei supports multiple ways to provide your iCloud password, from interactive prompts to external secret managers.

## Password sources

These are checked in order. The first one that provides a value wins.

| Source | Flag / env var | When it's evaluated |
|--------|---------------|---------------------|
| Direct input (not recommended) | `--password` or `ICLOUD_PASSWORD` | Once at startup |
| File | `--password-file` | Each auth attempt |
| Command (Unix only; unsupported on native Windows) | `--password-command` | Each auth attempt |
| Credential store | `--save-password` or `password set` | Each auth attempt |
| Interactive prompt | (none) | Each auth attempt |

"Each auth attempt" matters in watch mode. If Apple invalidates the session mid-run, kei re-authenticates by evaluating the password source again. For `--password-file` and `--password-command`, this means you can rotate secrets without restarting.

`--password`, `--password-file`, and `--password-command` are mutually exclusive. Clap rejects them at parse time.

## Credential store

The `password` subcommand manages stored passwords:

```sh
# Store a password (prompts interactively)
kei password set

# Remove a stored password
kei password clear

# Show which backend is active
kei password backend
```

The account comes from `[auth].username` in the config file, or from `ICLOUD_USERNAME` for automation.

### Backends

On native platforms, kei uses the OS keyring:

- **macOS** - Keychain (via Security framework)
- **Linux** - Secret Service D-Bus API (GNOME Keyring, KDE Wallet)
- **Windows** - Credential Manager

Native installs should use the OS keyring. Passwords are protected by your OS login credentials and hardware-backed storage where the platform supports it.

In environments without a keyring - Docker containers, headless servers, WSL without D-Bus, SSH sessions without a secret service - kei falls back to an AES-256-GCM encrypted file in the data directory. The encryption key is stored alongside the ciphertext, so this protects against casual exposure (`grep`, `cat`, `docker inspect`, accidental backups) but not against an attacker with filesystem access to the config volume. For stronger protection, use `--password-command` with an external secret manager.

`password backend` tells you which one is active.

## Docker

The `docker-compose.yml` includes commented examples for each approach.

**Encrypted credential store** (easy Docker setup)

```sh
# Store the password interactively - run once, then kei decrypts from /config automatically
docker compose run -it --rm kei password set
```

This is fine for a personal container on a trusted host. Don't treat it as a strong boundary on shared infrastructure, since the decryption key lives on the same mounted volume.

**Docker secrets**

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

**Not recommended: environment variable.** kei still reads `ICLOUD_PASSWORD`, but don't put the password in the Compose `environment:` section. Anyone who can run `docker inspect` on the host can read it there. Use the credential store or a Docker secret instead.

## Recommendations

| Environment | Best fit |
|-------------|----------|
| Desktop or laptop | `kei password set` with the OS keyring |
| Docker or NAS | `--password-command` with a secret manager, or `--password-file` with Docker secrets |
| Cron or systemd | `--password-file` or `--password-command`, so secrets aren't stored in service files |

The encrypted file fallback is convenient when no keyring exists. It's a fallback, not a replacement for a real secret manager.

## Password security

Regardless of source, passwords are handled as `SecretString` values internally. They're auto-zeroized when dropped and redacted from `Debug` / `Display` output. The `ICLOUD_PASSWORD` environment variable is cleared from the process after reading.

Redaction also covers passwords that are split across adjacent log writes. If a password file is missing or secure at startup and later becomes readable but too permissive, kei still warns at the time it can inspect the file.

Plaintext `[auth].password` is not supported. Use `kei password set`, or for unattended runs `[auth].password_file` or `[auth].password_command`.

## Set a stored password without a terminal

```sh
kei password --password-file /run/secrets/icloud_password set
kei password --password-command 'op read op://vault/icloud/password' set
```

Choose one source. Without a usable source, headless `password set` fails before
prompting. `--password` and `ICLOUD_PASSWORD` still work, but they expose the
password in process listings, shell history or `docker inspect`. Use the
credential store, a password file or a password command instead.

## Related

- [`--password`](CLI‑password)
- [`--password-file`](CLI‑password-file)
- [`--password-command`](CLI‑password-command)
- [`--save-password`](CLI‑save-password)
- [Authentication](Authentication)

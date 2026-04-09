# `--password-file`

Read the iCloud password from a file.

## Usage

```sh
kei sync -u my@email.address -d /photos --password-file /run/secrets/icloud_password
```

## Details

- **Default**: None
- **Type**: File path
- **TOML key**: `auth.password_file`

The file is read on each authentication attempt, not just at startup. In watch mode, if Apple invalidates the session and re-auth is needed, the file is read again - so you can rotate the password without restarting kei.

Trailing newlines are stripped. The file should contain just the password, nothing else.

Conflicts with `--password` and `--password-command`. Pick one.

## Docker secrets

This is the recommended way to pass passwords in Docker Compose:

```yaml
services:
  kei:
    image: ghcr.io/rhoopr/kei:latest
    secrets:
      - icloud_password
    command: >-
      sync --config /config/config.toml
      --cookie-directory /config --directory /photos
      --password-file /run/secrets/icloud_password

secrets:
  icloud_password:
    file: ./icloud_password.txt
```

## See Also

- [`--password`](CLI‑password)
- [`--password-command`](CLI‑password-command)
- [`--save-password`](CLI‑save-password)
- [Credentials](Credentials)

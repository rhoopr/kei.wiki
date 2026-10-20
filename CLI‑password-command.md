# `--password-command`

Run a Unix `sh -c` command to get the iCloud password on each auth attempt. Native Windows does not support this source; use a password file or credential store instead.

## Usage

```sh
kei sync --password-command "op read 'op://vault/icloud/password'"
kei sync --password-command "vault kv get -field=password secret/icloud"
kei sync --password-command "pass icloud/password"
```

## Details

- Default: none
- Type: shell command string
- Env var: `KEI_PASSWORD_COMMAND`
- TOML key: `[auth].password_command`
- Conflicts with `--password` and `--password-file`

The command runs through the system shell. stdout becomes the password; trailing newlines are stripped. A non-zero exit makes auth fail; stderr is inherited by the process. The command has a 30-second timeout. Do not print secrets on stderr.

The command is run every time kei needs to authenticate, so temporary tokens and rotated secrets work without restarting watch mode.

## Related

- [`--password`](CLI‑password)
- [`--password-file`](CLI‑password-file)
- [`--save-password`](CLI‑save-password)
- [Credentials](Credentials)

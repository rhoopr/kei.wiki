# `--password-command`

Execute a shell command to obtain the iCloud password.

## Usage

```sh
# 1Password
kei sync -u my@email.address -d /photos \
  --password-command "op read 'op://vault/icloud/password'"

# HashiCorp Vault
kei sync -u my@email.address -d /photos \
  --password-command "vault kv get -field=password secret/icloud"

# pass (Unix password manager)
kei sync -u my@email.address -d /photos \
  --password-command "pass icloud/password"
```

## Details

- **Default**: None
- **Type**: Shell command string
- **TOML key**: `auth.password_command`

The command is executed via the system shell on each authentication attempt. In watch mode, if the session expires and re-auth is needed, the command runs again - so temporary tokens or rotated secrets work without restarting.

The command's stdout is captured and used as the password. Trailing newlines are stripped. If the command exits non-zero, auth fails with the stderr output.

Conflicts with `--password` and `--password-file`. Pick one.

## See Also

- [`--password`](CLI‑password)
- [`--password-file`](CLI‑password-file)
- [`--save-password`](CLI‑save-password)
- [Credentials](Credentials)

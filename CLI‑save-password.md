# `--save-password`

Persist the password to the credential store after successful authentication.

## Usage

```sh
kei -u my@email.address --auth-only --save-password
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

After a successful SRP authentication, the password is saved to the OS keyring (macOS Keychain, Linux Secret Service, Windows Credential Manager). If no keyring backend is available - Docker containers, headless servers - it falls back to an AES-256-GCM encrypted file in the cookie directory.

On subsequent runs, if no `--password`, `--password-file`, or `--password-command` is provided and no `ICLOUD_PASSWORD` env var is set, kei checks the credential store before prompting interactively.

You can also store a password directly with `kei credential set`.

## See Also

- [`--password`](CLI‑password)
- [Credentials](Credentials)

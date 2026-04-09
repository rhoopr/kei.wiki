# `--auth-only`

> **Deprecated:** use `kei login` instead. This flag still works but prints a warning.

Authenticate with iCloud and exit without downloading anything.

## Usage

```sh
kei -u my@email.address --auth-only
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

Conflicts with `--watch-with-interval`, `--list-albums`, and `--list-libraries`.

Useful for:

- Verifying your credentials work before a long download
- Completing 2FA setup and establishing a trusted session
- Re-establishing a session if Apple has invalidated the trust token

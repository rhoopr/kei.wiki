# `--save-password`

Store the password after successful authentication.

## Usage

```sh
kei login --save-password
kei sync --save-password
```

## Details

- Default: `false`
- Type: boolean flag

After successful SRP authentication, kei stores the password through the credential backend. Native platforms use the OS keyring. Headless environments without a keyring fall back to an encrypted file in the data directory.

You can also store a password directly:

```sh
kei password set
```

On later runs, if no explicit password source is provided, kei checks the credential store before prompting.

## Related

- [`--password`](CLI‑password)
- [Credentials](Credentials)
- [`password`](Password)

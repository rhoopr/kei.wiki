# `--save-password`

Persist a direct CLI/environment password after successful authentication during `sync` or `service run`.

## Usage

For a prompted password or a file/command source, use the credential-store command instead:

```sh
kei password set
kei password --password-file /run/secrets/icloud_password set
```

`kei login --save-password` is not supported. `login` authenticates and saves session material, while `password set` manages the stored password.

## Details

- Default: `false`
- Type: boolean flag
- Available on `sync` and `service run`
- Only a direct `--password` / `ICLOUD_PASSWORD` source is persisted by this flag after authentication.
- Interactive, file, command and already-stored sources produce a warning/no-op for this flag. A rotating file/command source should remain external.

On later runs without an explicit password source, Kei checks the credential store before prompting. Native platforms use the OS keyring when available; headless environments fall back to an encrypted file.

Direct password arguments can appear in shell history and process listings. Prefer `password set` or an appropriate file/command source. Native credential backends and the headless encrypted-file fallback have different trust limits; see [Credentials](Credentials).

## Related

- [`--password`](CLI‑password)
- [Credentials](Credentials)
- [`password`](Password)

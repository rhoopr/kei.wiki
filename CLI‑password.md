# `--password` / `-p`

Provide the iCloud password for this process. Not recommended: the password shows in process listings and shell history. Use `kei password set`, [`--password-file`](CLI‑password-file) or [`--password-command`](CLI‑password-command) instead.

## Usage

```sh
kei sync -p 'my-password'
```

## Details

- Required: no
- Type: string
- Env var: `ICLOUD_PASSWORD`
- Conflicts with `--password-file` and `--password-command`

If no password source is set and no stored credential is available, kei prompts interactively.

Passing passwords as command-line arguments can expose them in shell history and process listings. `ICLOUD_PASSWORD` avoids those but shows in `docker inspect` and in the environment of the shell or service that sets it. Prefer `kei password set`, [`--password-file`](CLI‑password-file) or [`--password-command`](CLI‑password-command).

Passwords are redacted from logs and debug output. The `ICLOUD_PASSWORD` environment variable is cleared from the process after reading.

## Related

- [`--password-file`](CLI‑password-file)
- [`--password-command`](CLI‑password-command)
- [`--save-password`](CLI‑save-password)
- [Credentials](Credentials)

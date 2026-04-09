# `--cookie-directory`

> **Deprecated:** use [`--data-dir`](CLI‑data-dir) instead. This flag still works but prints a warning.

Directory for storing session cookies and authentication tokens.

## Usage

```sh
# Preferred
kei -u my@email.address -d /photos --data-dir /path/to/sessions

# Still works (deprecated)
kei -u my@email.address -d /photos --cookie-directory /path/to/sessions
```

## Details

- **Default**: `~/.config/kei/cookies`
- **Type**: String (path)
- **Replacement**: [`--data-dir`](CLI‑data-dir)

The directory stores:

- Session cookies
- Trust tokens (from 2FA)
- Account authentication state
- SQLite state database
- Encrypted credential key file

Files are created with `0o600` permissions. Tilde (`~`) is expanded to your home directory.

> [!TIP]
> If migrating from the Python version, that tool stores sessions at `~/.pyicloud/` in LWPCookieJar format, which is not compatible with kei. You will need to re-authenticate.

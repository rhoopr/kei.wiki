# `--cookie-directory`

Directory for storing session cookies and authentication tokens.

## Usage

```sh
kei -u my@email.address -d /photos --cookie-directory /path/to/sessions
```

## Details

- **Default**: `~/.config/kei/cookies`
- **Type**: String (path)

The directory stores:

- Session cookies
- Trust tokens (from 2FA)
- Account authentication state

Files are created with `0o600` permissions. Tilde (`~`) is expanded to your home directory.

> [!TIP]
> If migrating from the Python version, that tool stores sessions at `~/.pyicloud/` in LWPCookieJar format, which is not compatible with kei. You will need to re-authenticate.

# Authentication & 2FA

kei authenticates with Apple's iCloud services using the same protocol as icloud.com.

## SRP-6a

Authentication uses Apple's custom SRP-6a (Secure Remote Password) implementation. Your password is never sent to Apple's servers - instead, a zero-knowledge proof is exchanged.

The flow:

1. Client sends username to Apple's auth endpoint
2. Apple returns a salt and server public value
3. Client computes a proof using the password, salt, and server value
4. Apple verifies the proof and returns a session token
5. Both sides derive a shared key without the password crossing the wire

## Two-Factor Authentication

After SRP authentication, Apple may require a 2FA code. kei supports trusted device codes - a 6-digit code is pushed to your other Apple devices, and you enter it at the prompt.

Once verified, the session can be trusted so that future runs don't require 2FA again. Apple controls trust token lifetime server-side and can invalidate tokens at any time.

> [!NOTE]
> SMS-based 2FA is not yet supported. See the project roadmap for planned features.

### Headless MFA (Docker / Cron)

When stdin isn't a terminal - inside a Docker container, a cron job, or a systemd service - kei can't prompt for a 2FA code interactively. Instead, it fires a `2fa_required` notification (if a `--notification-script` is configured) and waits for the session file to be updated.

Use `login get-code` to trigger a push notification, then `login submit-code` to complete 2FA:

```sh
# Locally
kei login get-code
kei login submit-code 123456

# Docker
docker exec --user $(id -u):$(id -g) kei kei login get-code
docker exec -it --user $(id -u):$(id -g) kei kei login submit-code 123456
```

`login get-code` performs SRP authentication (if needed) and triggers Apple to push a 2FA code to your trusted devices. `login submit-code` authenticates and submits the code in one step, updating the session file. The running sync process detects the session update and resumes automatically.

For Docker, use the same UID/GID that owns the mounted config directory. This avoids root-owned session files when the container uses `PUID` / `PGID`.

Both accept `-u` if you're running multiple accounts, and `--config` / `--data-dir` to find the right session.

A typical Docker workflow:

1. Complete first-time setup (see [Docker - Setup](Docker#setup))
2. The container runs headless, syncing on an interval
3. Apple's session token expires (usually after a few weeks)
4. The next sync cycle detects the expired session and fires `2fa_required`
5. You get an alert from your notification script (Slack, email, push, whatever)
6. Run `login get-code` then `login submit-code` from your phone or laptop
7. Sync resumes

## Session Persistence

After successful authentication, session cookies and trust tokens are saved to the [`--data-dir`](CLI‑data-dir) directory (default `~/.config/kei/`). On subsequent runs, these are loaded to avoid re-authentication. The old `--cookie-directory` flag still works as an alias.

Files are written with `0o600` permissions. Corrupt files are detected and recovered automatically.

### Validation Cache

After a successful `/validate` or `/accountLogin` call, the response is cached to a file alongside the session data. If kei runs again within 10 minutes, it loads the cache and skips the `/validate` call entirely. If the session has actually gone stale, the first CloudKit call will 421 and trigger re-auth, so this is safe.

Useful in practice for test suites, watch mode with short intervals, and Docker containers that restart frequently.

### Auth Flow Order

When a session token exists on disk, kei tries to reuse it before falling back to a full SRP handshake. The order:

1. **Validation cache** - if the session was validated in the last 10 minutes, skip straight to CloudKit
2. `/validate` - Apple's session validation endpoint
3. `/accountLogin` - sends `dsWebAuthToken` + `trustToken`, more lenient than `/validate` and succeeds for most persisted sessions
4. **SRP** - full password-based authentication (last resort)

`/accountLogin` is the key optimization here. `/validate` is strict and often rejects sessions that `/accountLogin` accepts (e.g. post-2FA trusted sessions loaded from disk). Since Apple rate-limits SRP to roughly 10 handshakes per rolling window, avoiding unnecessary SRP calls matters.

At each step, a 503 (rate limited) bails immediately instead of cascading to the next strategy. A 421 (misdirected request) triggers a connection pool reset before escalating.

### Lock Files

A per-account lock file (`{data_dir}/{username}.lock`) prevents multiple kei instances from running against the same account simultaneously. The lock is advisory and held for the lifetime of the process. If a second instance is started for the same account, it fails immediately with an error message.

### Proactive Session Refresh

In watch mode (`--watch-with-interval`), the session is validated before each download cycle. If the session has expired, kei automatically re-authenticates using the stored password or prompts for credentials. This prevents long-running syncs from failing silently due to expired sessions.

### Mid-Sync Session Recovery

Apple can invalidate a session at any time, including during an active download. When this happens, downloads start failing with HTTP 401 or 403 errors.

kei detects these auth errors during downloads and automatically triggers re-authentication:

1. After 3 consecutive auth errors, the download pass is paused
2. The session is re-validated and re-authenticated if needed
3. The download pass resumes from where it left off (already-downloaded files are skipped)
4. Up to 3 re-authentication attempts are made before giving up

This ensures large syncs (which can run for hours) survive session invalidation without manual intervention.

> [!NOTE]
> In headless mode (non-interactive stdin), 2FA prompts won't work. If re-authentication requires 2FA, you'll see a message suggesting to run `kei login` interactively first, then restart the sync.

### Cookie Expiry

Cookies with past expiry dates are pruned on load and skipped when persisting new Set-Cookie headers. This prevents stale cookies from accumulating in the cookie jar.

## Advanced Data Protection (ADP)

Apple's [Advanced Data Protection](https://support.apple.com/en-us/108756) encrypts iCloud data end-to-end, which blocks the web API that kei and other tools (like icloudpd) use. This affects any tool that talks to iCloud through the CloudKit web service.

### How to fix it

kei needs both of these settings configured on your iPhone/iPad. The toggle names vary by OS version.

**1. Disable ADP**

| Platform | Path |
|---|---|
| iPhone/iPad | Settings > [your name] > iCloud > Advanced Data Protection > **Turn Off** |
| Mac | System Settings > [your name] > iCloud > Advanced Data Protection > **Turn Off** |

**2. Enable web access**

| Platform | Path |
|---|---|
| iPhone/iPad (26.4+) | Settings > [your name] > iCloud > iCloud.com > **Allow Data Access** |
| iPhone/iPad (older) | Settings > [your name] > iCloud > **Access iCloud Data on the Web** |
| Mac (26.4+) | System Settings > [your name] > iCloud > Data Access on iCloud.com > **Allow Data Access** |
| Mac (older) | System Settings > [your name] > iCloud > **Access iCloud Data on the Web** |

See [Apple's support page](https://support.apple.com/en-us/102630) for details.

Web access alone isn't enough if ADP is on. icloudpd has the same requirement - both settings are needed for any tool that uses the iCloud web API.

### How it looks when ADP blocks kei

kei may fail in different ways depending on how far the request gets:

- **421 Misdirected Request** or **403 Forbidden** at the HTTP level, before zone discovery runs ([#199](https://github.com/rhoopr/kei/issues/199))
- **`ZONE_NOT_FOUND`**, **`AUTHENTICATION_FAILED`**, **`ACCESS_DENIED`**, or **`private db access disabled`** from CloudKit, caught during zone discovery

kei checks the `iCDPEnabled` field from Apple's auth response and bails early with a clear message when ADP is detected. If the field isn't present (older sessions or edge cases), kei catches the resulting HTTP 403 or CloudKit error and shows the same ADP guidance.

## Hardware Security Keys (FIDO / WebAuthn)

kei does not yet support Apple IDs with hardware security keys (YubiKey, passkey, Titan, etc.) registered. Apple's auth flow on these accounts requires a WebAuthn assertion that kei can't perform headless, and sessions minted through any other path get rejected by CloudKit with `HTTP 401 AUTHENTICATION_FAILED "no auth method found"`.

### How it looks

Starting in v0.9.1, kei detects this case at sign-in and bails with a clear error naming the registered keys. Prior versions would succeed at the 2FA prompt and then loop through CloudKit 401s until the re-auth threshold stopped the sync.

### How to fix it

To use kei with a FIDO-enabled account, remove the security keys:

| Platform | Path |
|---|---|
| iPhone/iPad | Settings > [your name] > Sign-In & Security > Security Keys > **Remove All Security Keys** |
| Mac | System Settings > [your name] > Sign-In & Security > Security Keys > **Remove All Security Keys** |

Tracking issue: [#221](https://github.com/rhoopr/kei/issues/221).

## Password Handling

Passwords are never stored as plain strings in memory. kei uses `SecretString` values that are auto-zeroized when dropped and redacted from debug/log output.

Multiple password sources are supported - interactive prompt, environment variable, file, shell command, or OS keyring. See [Credentials](Credentials) for the full breakdown.

## Related Flags

- [`--username`](CLI‑username)
- [`--password`](CLI‑password)
- [`--password-file`](CLI‑password-file)
- [`--password-command`](CLI‑password-command)
- [`--save-password`](CLI‑save-password)
- [`--data-dir`](CLI‑data-dir)
- [`kei login`](Login)
- [`--domain`](CLI‑domain)

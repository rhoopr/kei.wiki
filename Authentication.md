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
docker exec kei kei login get-code
docker exec -it kei kei login submit-code 123456
```

`login get-code` performs SRP authentication (if needed) and triggers Apple to push a 2FA code to your trusted devices. `login submit-code` authenticates and submits the code in one step, updating the session file. The running sync process detects the session update and resumes automatically.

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

kei needs iCloud web access to be enabled. Apple has two independent settings that control this, and either one can block kei. The toggle name and location vary by OS version.

**Check 1: Make sure web access is on**

This is the most common fix. Even with ADP off, web access can be disabled separately.

| Platform | Path |
|---|---|
| iPhone/iPad (26.4+) | Settings > [your name] > iCloud > iCloud.com > **Allow Data Access** |
| iPhone/iPad (older) | Settings > [your name] > iCloud > **Access iCloud Data on the Web** |
| Mac (26.4+) | System Settings > [your name] > iCloud > Data Access on iCloud.com > **Allow Data Access** |
| Mac (older) | System Settings > [your name] > iCloud > **Access iCloud Data on the Web** |

See [Apple's support page](https://support.apple.com/en-us/102630) for details.

**Check 2: If ADP is on, either allow web access or turn ADP off**

When ADP is enabled, web access is off by default. You can re-enable it without turning ADP off - the toggle is just below the ADP setting on your device. This is the best option if you want to keep E2E encryption.

If you'd rather turn ADP off entirely: Settings > [your name] > iCloud > Advanced Data Protection > **Turn Off**.

### How it looks when ADP blocks kei

kei may fail in different ways depending on how far the request gets:

- **421 Misdirected Request** or **403 Forbidden** at the HTTP level, before zone discovery runs ([#199](https://github.com/rhoopr/kei/issues/199))
- **`ZONE_NOT_FOUND`**, **`AUTHENTICATION_FAILED`**, **`ACCESS_DENIED`**, or **`private db access disabled`** from CloudKit, caught during zone discovery

As of v0.7.5, kei checks the `iCDPEnabled` field from Apple's auth response and bails early with a clear message when ADP is detected. If the field isn't present (older sessions or edge cases), the error message after failed recovery attempts also mentions ADP as a likely cause.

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
- [`--auth-only`](CLI‑auth-only) (deprecated)
- [`--domain`](CLI‑domain)
- [`--cookie-directory`](CLI‑cookie-directory) (deprecated)

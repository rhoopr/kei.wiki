# Authentication & 2FA

kei authenticates with Apple's iCloud services using the same protocol as icloud.com.

Before changing account protection or logging in, check [ADP](#advanced-data-protection-adp) and [registered hardware security keys](#hardware-security-keys-fido--webauthn). Kei needs web access and ADP disabled; disabling ADP changes the protection of its covered categories. Keeping ADP enabled means Kei cannot back up that library. App-specific passwords and SMS-only 2FA are unsupported. For a new setup, start with [Home](Home#getting-started).

## Sign in

Use the same configuration and account as your backup worker. Store a password using [Password](Password) if you want unattended operation, then sign in without downloading media:

```sh
kei login --config /path/to/config.toml
```

Complete the trusted-device prompt. For a new backup, continue with the [small trial](Home#getting-started). To renew a worker's 2FA or recover a rejected session, use the task sections below. Password-source and storage policy belongs in [Credentials](Credentials).

## Two-Factor Authentication

After SRP authentication, Apple may require a 2FA code. kei supports trusted device codes - a 6-digit code is pushed to your other Apple devices, and you enter it at the prompt.

Once verified, the session can be trusted so that future runs don't require 2FA again. Apple controls trust token lifetime server-side and can invalidate tokens at any time.

> [!NOTE]
> SMS-based 2FA is not yet supported. See the project roadmap for planned features.

### Headless MFA (Docker / Cron)

When stdin is not a terminal, foreground login and one-shot sync exit with authentication code 3 when 2FA requires operator action. Watch/service processes instead wait for saved session updates and can send a configured `2fa_required` notification.

Use `login get-code` to trigger a push notification, then `login submit-code` to complete 2FA:

```sh
# Locally
kei login get-code
kei login submit-code 123456

# Docker
docker exec --user UID:GID kei kei login get-code --config /config/config.toml
docker exec -it --user UID:GID kei kei login submit-code 123456 --config /config/config.toml
```

`login get-code` performs SRP authentication (if needed) and triggers Apple to push a 2FA code to your trusted devices. `login submit-code` authenticates and submits the code in one step, updating the session file. A waiting watch/service process detects the session update and resumes. Retry a foreground command that already exited.

For Docker, replace `UID:GID` with the numeric config owner: configured PUID/PGID, or `0:0` for default root. The SSH/host user can have different IDs. This avoids root-owned session files when the container uses `PUID` / `PGID`.

Both commands use the same `--config` path as the running worker. For multiple accounts, use the config whose `[auth].username` matches the session you want to update.

A typical Docker workflow:

1. Complete first-time setup (see [Docker - Setup](Docker#setup))
2. The container runs headless, syncing on an interval
3. Apple's session token expires (with no guaranteed lifetime)
4. The next sync cycle detects the expired session and fires `2fa_required`
5. You get an alert from your notification script (Slack, email, push, whatever)
6. Run `login get-code` then `login submit-code` from your phone or laptop
7. Sync resumes

## Stale sessions

A 403 rejection of persisted state during 2FA delivery gets one clean-state
retry. For explicit recovery use
`kei reset session --yes`, then log in again. This preserves the stored password
and state database while clearing local cookies, session, caches, and trust.
The account lock prevents reset during active use; restart a sleeping worker
that stops on reset-generation drift. See [Reset](Reset). Do not delete the
state database for authentication recovery. Terminal Apple states need operator
action, not a promise of automatic recovery.

## Advanced Data Protection (ADP)

Apple's [Advanced Data Protection](https://support.apple.com/en-us/108756) encrypts iCloud data end-to-end, which blocks the web API that kei and other tools (like icloudpd) use. This affects any tool that talks to iCloud through the CloudKit web service.

### How to fix it

Disabling ADP removes end-to-end encryption for the data categories it protects. Read [Apple's explanation](https://support.apple.com/en-us/108756) before deciding. Keeping your existing protection and stopping setup is a valid choice; web access alone does not make ADP compatible.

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

kei does not yet support Apple IDs with hardware security keys (such as YubiKey or Titan) registered. Apple's auth flow on these accounts requires a WebAuthn assertion that kei can't perform headless, and sessions minted through any other path get rejected by CloudKit with `HTTP 401 AUTHENTICATION_FAILED "no auth method found"`.

### How it looks

Starting in v0.9.1, kei detects this case at sign-in and bails with a clear error naming the registered keys. Prior versions would succeed at the 2FA prompt and then loop through CloudKit 401s until the re-auth threshold stopped the sync.

### How to fix it

Kei cannot authenticate this account type. Removing registered keys changes your account's protection; do not treat it as a routine troubleshooting step. If you decide to change that protection after reviewing Apple's guidance, the settings paths are:

| Platform | Path |
|---|---|
| iPhone/iPad | Settings > [your name] > Sign-In & Security > Security Keys > **Remove All Security Keys** |
| Mac | System Settings > [your name] > Sign-In & Security > Security Keys > **Remove All Security Keys** |

Tracking issue: [#221](https://github.com/rhoopr/kei/issues/221).

## Password Handling

Passwords are never stored as plain strings in memory. kei uses `SecretString` values that are auto-zeroized when dropped and redacted from debug/log output.

Multiple password sources are supported - interactive prompt, environment variable, file, shell command, or OS keyring. See [Credentials](Credentials) for the full breakdown.

## Understand session reuse

The remaining sections explain protocol, caching, concurrency and session recovery. They are reference for an existing setup.

## SRP-6a

Authentication uses Apple's custom SRP-6a (Secure Remote Password) implementation. Your password is never sent to Apple's servers - instead, a zero-knowledge proof is exchanged.

The flow:

1. Client sends username to Apple's auth endpoint
2. Apple returns a salt and server public value
3. Client computes a proof using the password, salt, and server value
4. Apple verifies the proof and returns a session token
5. Both sides derive a shared key without the password crossing the wire

## Session Persistence

After successful authentication, session cookies and trust tokens are saved to the data directory. By default, that is the config directory. Set top-level `data_dir` in TOML when you need a different location. Docker uses `KEI_DATA_DIR=/config` as runtime glue.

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

An advisory per-account lock uses the hashed exact-username/realm namespace described in [account-state adoption](Migrate-State). Active operations require account ownership. Watch mode releases the session lock during idle sleep and must reacquire it before a new cycle; failure stops that worker. Do not start a second sync/import against an active account or infer the filename from the raw username.

### Proactive Session Refresh

In watch mode, the session is validated before each download cycle. If the session has expired, kei automatically re-authenticates using the stored password or prompts for credentials. This prevents long-running syncs from failing silently due to expired sessions.

### Mid-Sync Session Recovery

Apple can invalidate a session at any time, including during an active download. When this happens, downloads start failing with HTTP 401 or 403 errors.

kei detects these auth errors during downloads and automatically triggers re-authentication:

1. After a pass reaches its threshold of 3 auth errors, the download pass is paused
2. The session is re-validated and re-authenticated if needed
3. The download pass resumes from where it left off (already-downloaded files are skipped)
4. Up to 3 re-authentication attempts are made before giving up

This lets large syncs, which can run for hours, survive session invalidation without manual intervention.

> [!NOTE]
> For headless 2FA, use `kei login get-code` and `kei login submit-code <CODE>`. Foreground commands exit with code 3 and need retry; watch/service waits and resumes.

### Cookie Expiry

Cookies with past expiry dates are pruned on load and skipped when persisting new Set-Cookie headers. This prevents stale cookies from accumulating in the cookie jar.

## Related Flags

- [Configuration](Configuration)
- [Credentials](Credentials)
- [`kei login`](Login)
- [Docker](Docker)

# Download Pipeline

kei uses a streaming, concurrent download architecture designed for large libraries.

## Streaming Enumeration

Assets flow from the iCloud API directly into the download pipeline. The API is paginated, and while one page of results is being downloaded, the next page is being fetched. Downloads begin as soon as the first page of photos is returned, without waiting to count the total library size first.

For a library with 100k+ photos, downloads begin within seconds of authentication completing.

On subsequent runs, the pipeline checks for changes using a CloudKit sync token before enumerating. Without provider changes, pending capture, output, reconciliation, and retry work can still require processing. When changes exist, only the delta is processed - new assets go through the download pipeline, deletions are logged and skipped. Clear sync tokens with `kei reset sync-token` when you need the next sync to do a full enumeration. See [State Tracking](State-Tracking#incremental-sync).

## Concurrent Downloads

Multiple files can be downloaded simultaneously. Set `[download].threads` in TOML. Stable v0.25.3 divides the total worker budget across concurrent full-enumeration passes, rounding down. The historical #817 budget defect is fixed in this release. Downloads use `buffer_unordered` - files complete in whatever order they finish, not the order they were started.

## Separate Download Client

File downloads use a dedicated HTTP client with no total request timeout. This prevents large files (e.g., 500MB MOV videos) from being killed mid-transfer when sharing bandwidth with many concurrent downloads. The download client uses:

- **30s connect timeout** - fast failure for unreachable hosts
- **120s read timeout** - detects stalled connections (no bytes received for 120s) without killing slow-but-progressing transfers

API calls (authentication, album enumeration) continue to use a 30s total timeout for fast failure on errors.

## Resumable Downloads

If a download is interrupted, the partially downloaded temp file is kept. On the next run, the existing bytes are verified and the download resumes from where it left off using HTTP Range requests. The locally-stored SHA-256 checksum covers the entire file (existing + new bytes) and is used by `verify --checksums`.

Resume hashing uses a 256KB buffer for fast re-verification of large partial files.

If the server does not support Range requests and returns HTTP 200 instead of 206, the download restarts from the beginning. This is logged at info level so you can see when a resume was reset.

When the server does return partial content, kei validates `Content-Range` before appending to the existing `.kei-tmp` file. A mismatched range resets the partial file rather than stitching unrelated byte ranges together.

### Temp File Suffix

Partial downloads use `.kei-tmp` as the temp file suffix by default (changed from `.part` in v0.2.0). This avoids conflicts with Nextcloud, Seafile, and other WebDAV sync clients that reject or ignore `.part` files. The suffix is configurable with `[download].temp_suffix`.

### Content-Length Verification

Before comparing checksums, the pipeline verifies that the number of bytes received matches the `Content-Length` header from Apple's CDN. This catches truncated downloads (e.g., Apple silently cutting off large videos at ~1 GB) early and triggers an automatic retry, avoiding wasted time computing a checksum on incomplete data.

## Two-Phase Cleanup

After the main download pass, any failed downloads get a second attempt. The cleanup pass re-fetches CDN URLs from iCloud before retrying, which fixes failures caused by expired download URLs on large files.

Deferred unfiled passes also reopen their iCloud stream after album passes finish. That keeps signed CDN URLs fresher and avoids spending a long run on URLs that expired while album work was still active.

## Session Recovery

If Apple invalidates the session mid-sync (common on very large libraries that run for hours), downloads start failing with HTTP 401/403 errors. The pipeline detects these auth errors and, after a threshold is reached, pauses downloads and triggers automatic re-authentication.

Once re-authenticated, the download pass resumes. Already-downloaded files are naturally skipped, so progress isn't lost. See [Authentication](Authentication#mid-sync-session-recovery) for details.

## Download Verification

Downloads check expected sizes and recognize known media signatures. A non-error media signature mismatch warns and can still be saved; HTML/JSON CDN error payloads are hard-rejected. These CDN error payloads trigger retry. See [Content Validation](Content-Validation) for the exact boundary.

> **Note:** Apple's `fileChecksum` field in the CloudKit API is an MMCS (MobileMe Chunked Storage) compound signature used for internal chunk routing - it is not a SHA-1 or SHA-256 content hash. It cannot be used to verify downloaded file content. File integrity after download is checked by `verify --checksums`, which compares a locally-computed SHA-256 (stored at download time) against the file on disk.

## Crash Safety

Verified media publishes without overwriting a conflicting destination, followed
by parent-directory fsync and durable state finalization. A file can be safe on
disk while a failed state write still makes the cycle partial. Retry evidence
must survive that boundary.

Metadata writers have separate stable-input, fingerprint, and ownership checks.
A metadata failure can leave a successful media download with pending output
work. See [Metadata output](Metadata-Output).

## Graceful Shutdown

When a shutdown signal is received (Ctrl+C, SIGTERM, SIGHUP), the pipeline finishes any downloads already in flight, then stops processing new ones. Partial `.kei-tmp` files from interrupted downloads are preserved and resumed on the next run via HTTP Range requests.

After 30 seconds, remaining in-flight downloads are cancelled. A second signal force-exits immediately.

## File Collision Handling

When multiple iCloud assets share the same filename (common with generic names like `IMG_0001.jpg`), the default `[photos].file_match_policy = "name-size-dedup-with-suffix"` keeps both files:

- If a file exists with the **same size**, it's considered already downloaded and skipped
- If a file exists with a **different size**, the new file is saved with a size suffix (e.g., `photo-12345.jpg`)

These naming rules do not override durable asset/rendition reservations or recorded checksum evidence. Another owner's path cannot be adopted merely because its size matches. A destination race with different bytes fails without overwrite. See [Backup maintenance](Backup-Maintenance) for reconciliation reservations.

### AM/PM Filename Variants

macOS screenshots include time-of-day in the filename, with the AM/PM separator varying by locale: a regular space (`1.40.01 PM`), a narrow no-break space U+202F (`1.40.01 PM`), or no space (`1.40.01PM`). kei normalizes these variants when checking for existing files, so a screenshot downloaded with one locale setting won't be re-downloaded after switching locales.

## Filename Handling

Invalid filesystem characters in filenames are replaced with `_`. A file named `photo:/name` becomes `photo__name`.

Filenames exceeding the 255-byte filesystem limit are truncated while preserving the extension.

## Path Traversal Protection

Album names and folder template values are sanitized to prevent directory traversal. The sanitizer strips `../` sequences, Windows reserved names (`CON`, `NUL`, etc.), and leading dots that could create hidden directories.

## WEBP Recognition

WEBP images (`org.webmproject.webp`) are correctly classified as images. Previously they defaulted to the movie type, which caused video-skip media filters to incorrectly exclude WEBP photos.

## Atomic Writes

Downloads use temporary media paths and verified no-overwrite publication.
Different-byte destination races fail before sidecar/state finalization. Explicit
reconcile-marked truncated-file repair is the consented replacement exception.
Metadata writers use separate unique temporary paths and guarded replacement.

Stale cleanup requires durable ownership evidence. Suffix and age alone never
authorize removal; do not blanket-delete `.kei-tmp` files or metadata siblings.
See [Backup maintenance](Backup-Maintenance).

## Sync Summary

After each cycle, kei logs a human-readable summary:

```
50 downloaded, 350 skipped, 0 failed (400 total)
```

Stable v0.25.3 includes #887, which fixed the demonstrated #818 streaming transfer/media counter aggregation defect. Historical reports from affected builds remain affected; corrected counters still do not prove completeness or clear metadata/state failures.

For machine-readable output with per-reason skip breakdowns and byte totals, set `[report].json`. The same stats are available to notification scripts as environment variables.

Full-enumeration runs include `full_enumeration_reason` in the JSON report and logs. Prometheus exposes the same bounded vocabulary through `kei_sync_full_enumeration_reason_total{reason="..."}`.

## Progress Bar

The main streaming bar tracks assets examined by the producer against the pass's advertised asset total; it can advance while file downloads are still running. It auto-hides when stdout is not a TTY (e.g., cron jobs or piped output) or when [`--no-progress-bar`](CLI‑no-progress-bar) is set. For a persistent setting, use `[ui].progress_bar = false`.

Skipped/already-recorded assets also advance that producer counter. It is an enumeration/dispatch indicator, not a count of verified downloaded files or a cloud-completeness measure.

The streaming producer advances once for an examined asset, not once per Live Photo/RAW output file; multiple files per asset do not explain ordinary bar overshoot. Provider estimates, pass selection and shared bars need their own scope. The later cleanup bar is different: its total is the number of explicit file tasks and it advances per completed task. Read the final summary and pending-work evidence instead of using either bar as a completion proof.

## Related

- [Configuration](Configuration)
- [Retry & Resilience](Retry)
- [Folder Structure](Folder-Structure)
- [`kei reset sync-token`](Reset)
- [`--dry-run`](CLI‑dry-run)

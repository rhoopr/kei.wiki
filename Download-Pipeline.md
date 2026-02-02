# Download Pipeline

icloudpd-rs uses a streaming, concurrent download architecture designed for large libraries.

## Streaming Enumeration

Assets flow from the iCloud API directly into the download pipeline. The API is paginated, and while one page of results is being downloaded, the next page is being fetched. This eliminates the multi-minute startup delay that the Python version experiences on large libraries.

For a library with 100k+ photos, downloads begin within seconds of authentication completing.

## Concurrent Downloads

Multiple files can be downloaded simultaneously using [`--threads-num`](CLI‑threads-num). Downloads use `buffer_unordered` — files complete in whatever order they finish, not the order they were started.

## Resumable Downloads

If a download is interrupted, the partially downloaded `.part` file is kept. On the next run, the existing bytes are verified and the download resumes from where it left off using HTTP Range requests. The final SHA256 checksum covers the entire file (existing + new bytes).

## Two-Phase Cleanup

After the main download pass, any failed downloads get a second attempt. The cleanup pass re-fetches CDN URLs from iCloud before retrying, which fixes failures caused by expired download URLs on large files.

## Checksum Verification

Every download is verified against the SHA256 checksum provided by iCloud. Both Apple's 32-byte raw format and 33-byte prefixed format are handled.

## Graceful Shutdown

When a shutdown signal is received (Ctrl+C, SIGTERM, SIGHUP), the pipeline finishes any downloads already in flight, then stops processing new ones. Partial `.part` files from interrupted downloads are preserved and resumed on the next run via HTTP Range requests.

A second signal force-exits immediately.

## Atomic Writes

Downloads write to a temporary `.part` file, then atomically rename to the final path. This prevents partial files from appearing in the download directory.

## Progress Bar

A progress bar tracks downloads in real time, showing the number of assets processed out of the total. It auto-hides when stdout is not a TTY (e.g., cron jobs or piped output) or when [`--no-progress-bar`](CLI‑no-progress-bar) is set.

The total is based on photo count. Each photo can produce multiple files (live photo MOVs, RAW alternates), so the counter may slightly overshoot the total..

## Related Flags

- [`--threads-num`](CLI‑threads-num)
- [`--max-retries`](CLI‑max-retries)
- [`--retry-delay`](CLI‑retry-delay)
- [`--no-progress-bar`](CLI‑no-progress-bar)
- [`--dry-run`](CLI‑dry-run)

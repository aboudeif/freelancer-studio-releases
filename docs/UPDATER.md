# Update mechanism (market standard — decision 12, 2026-12-26)

Pattern (Docker / Chrome / VS Code): periodic check, non-blocking
notice, release-notes link, snooze, signed artifacts, never forced,
previous versions stay downloadable for rollback.

## Studio (Tauri updater)

Endpoint baked into Studio:

    https://github.com/aboudeif/freelancer-studio-releases/releases/latest/download/latest.json

Every release here carries the installers **and** a `latest.json`
asset in Tauri format (see `../latest.json.example`):

- `version`, `notes`, `pub_date`
- `platforms.<target>.signature` — minisign signature of the bundle
- `platforms.<target>.url` — versioned asset URL in this repo

Rules:

1. Signed or it does not install (Tauri verifies against the pubkey
   in Studio; the private key never enters any repo).
2. Non-blocking + snoozable notice; install on user action/restart.
3. Rollback: old releases remain; `latest.json` points only at the
   newest stable; assets are never silently replaced.
4. Stable channel only during validation; beta would be a second
   `latest-beta.json`, not a second repo.
5. A real `latest.json` ships only with a real signed release —
   `latest.json.example` documents the shape and is never installed.

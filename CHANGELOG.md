# Changelog

All notable changes to Local App Manager are documented in this file.

## [1.1.0] - 2026-12-22

### Added
- Per-application **Local protocol** override (`Default`, `HTTP`, or `HTTPS`) in the Add/Edit Application dialog, backed by SQLite schema migration v5 (`applications.local_protocol`, nullable to inherit `Settings → Default local protocol`).
- Fast TLS protocol mismatch detection (`WRONG_VERSION_NUMBER` / `EPROTO`) in `waitForHealth()`: probing `HTTPS` against a plain `HTTP` server now confirms HTTP and fails fast with an actionable message instead of waiting until the full startup timeout.
- **Stop** action in the Applications row overflow menu while an application is `starting`, `running`, or has an active PID.
- Automated tests covering TLS mismatch fail-fast detection, per-application `localProtocol` override (and v4 → v5 migration), and intentional stop during startup.

### Fixed
- Applications table row button now disables and shows a spinner with `Starting` / `Stopping` labels during transitions instead of staying enabled as `Start` (matching Dashboard behavior).
- Header `Start all` / `Start <project>` button now continues showing a spinner while any scoped application is still `starting`, even after navigating away and back to Applications.
- Intentionally stopping an application while it is still `starting` no longer overwrites its status to `error`.
- Live broadcast of updated application `localUrl` values when `Settings → Default local protocol` changes.
- Increased minimum HTTP health-check probe timeout from `1000ms` to `2500ms` to reduce false timeouts when starting multiple applications in parallel.

## [1.0.2] - 2026-11-25

### Security
- Upgraded `zod` to `^4.6.7` to address `GHSA-mrhx-c7xc-m3w5`.

## [1.0.1] - 2026-11-25

### Added
- Improved application manager service, port auto-detection, health-check probing (IPv4/IPv6 loopback handling), and process lifecycle management with expanded automated tests.

## [1.0.0] - 2026-11-24

### Added
- Initial release of Local App Manager with local application management, Cloudflare Quick/Named Tunnel integration, port management, log viewer, activity logs, settings, system tray, and auto-updater.

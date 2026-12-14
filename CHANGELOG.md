# Changelog

## [Unreleased]

### Security

- `cross-spawn` 7.1.2, `minimatch` 11.0.11 and `ws` 8.23.1 are pinned through npm overrides for GHSA-ghv9-86vm-4v8m, GHSA-c859-jr93-m5j4 and GHSA-37g9-w4hg-h9qr.

## [0.2.3]

### Changed

- Updated dependencies and GitHub Actions, including Vite 8.3.4.

### Security

- Updated undici to patched version 7.30.1.

## [0.2.2]

### Security

- Responses carry `Content-Security-Policy` (`frame-ancestors 'none'; object-src 'none'; base-uri 'self'`), `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`.
- Manifest, install page and share-preview tags use the request URL host instead of a client-supplied `X-Forwarded-Host`.
- Calendar exports strip carriage returns from shared-link labels and fold long lines per RFC 5545.
- The Release workflow refuses a tag that is not newer than every other release tag, matching Cut release.

### Changed

- Dependencies and GitHub Actions updated.

### Removed

- Unused peer-to-peer multiplayer module.

## [0.2.1]

### Changed

- Production releases publish without first requiring a healthy production response, so the first deployment needs no separate bootstrap. The post-publication version check reports only, and there is no automatic rollback.
- Browser tests run in the pinned Playwright image on Ubuntu 24.04.

### Fixed

- Meeting details: Start and End time pickers share one width, and row labels align with their first control.
- Production re-runs no longer fail on an expired build artifact; it is kept for 7 days.

## [0.2.0]

### Added

- Worldwide city search with on-demand catalog shards and IANA timezone choices.
- Independent settings for cities sharing a timezone and native touch timeline scrolling.
- WebGPU mesh gradient behind the header. It loads only where a GPU adapter is available and motion is allowed; elsewhere a still CSS gradient shows.
- Undo for a removed city is announced to screen readers, waits while focused or hovered, and responds to Ctrl/Cmd+Z.

### Changed

- Flat, token-based redesign with one blue accent in light and dark themes.
- Work hours and meeting start/end use time pickers that follow the board's 24/12-hour setting and skip times that do not exist on daylight-saving days.

### Removed

- The Background preference (Quiet, Glass, Full). The saved `time-material:background` value is cleared on load.

### Fixed

- Legacy timezone names such as Europe/Kiev resolve to the current city in search, saved boards and shared links instead of a duplicate row.
- City search handles responses already decompressed by the browser.
- City picker stays within the viewport and preserves focus after outside clicks.
- Opening the calendar on phones no longer scrolls the page in WebKit.

### Security

- `sharp` is pinned to 0.35.5 through an npm override for GHSA-wq5f-xc86-pv6w.

## [0.1.0]

### Added

- Timezone day board with per-city working hours and meeting overlap calculations.
- Glass date picker, shareable boards, and calendar exports.
- Cloudflare Worker production and named stage preview delivery configuration.

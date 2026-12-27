# Changelog

All notable changes to this project will be documented in this file.

Note: If only the date suffix at the end of the version changes (e.g., v1.3.0.YYYYMMDD), it represents a release with only third-party package (Electron) updates.


## [v1.7.0] - 2026-12-27
- fix: Enforce HTTPS and apply navigation guards to Facebook auth popup windows without the app preload script
- fix: Validate main-window source for `copy-to-clipboard` (with type and length checks) and `get-hide-top-bar` IPC handlers
- fix: Escape dynamic values in the load-failure error page HTML
- fix: Keep references to active native `Notification` instances so Windows does not garbage-collect them before click handling
- fix: Write `config.json` atomically via a temporary file and rename to avoid corruption on crash
- fix: Normalize Scoop launch-at-startup login item paths to `current` and clean up the Run entry in Scoop `pre_uninstall`
- improve: Localize remaining dialog buttons and error titles (`OK`, `Update Check Failed`, `Startup Error`)
- improve: Hide Facebook notifications using language-independent `href` selectors with a banner-scoped multi-language `aria-label` fallback list
- refactor: Remove redundant `ready-to-show` listener since the window opens with `show: true`
- perf: Replace `MutationObserver` debounce with a 500ms trailing throttle, relax fallback polling to 3s, and reduce layout/DOM queries in unread dot detection
- test: Verify Scoop login item path normalization, atomic config writes, and preload performance optimizations (53 tests)
- build: Use an explicit allowlist in `electron-builder` `files` config so tests, docs, and unused files are excluded from packaged builds
- build: Bump Electron to 45.8.2

## [v1.6.0] - 2026-10-10
- improve: Drive Windows taskbar unread artwork from conversation blue dots, with a stable clear delay and unavailable-list state preservation
- fix: Scan blue dots independently of preview parsing and keep queued preview notifications when dismissing the taskbar indicator
- fix: Remove page-title-based notification fallback to prevent repeated generic alerts for existing unread messages
- improve: Send the first conversation notification immediately and reduce the cooldown between later notifications to one second
- improve: Combine available message previews when multiple conversation notifications are grouped
- improve: Use the sender or conversation name as the notification title when available
- improve: Add configurable notification intervals: off, 0.5, 1 or 2 seconds
- test: Verify persistence and scheduling for each notification interval
- refactor: Centralize main-frame IPC validation and remove redundant selectors
- test: Expand notification coverage to 47 cases for blue-dot monitoring, dismissal, unavailable lists and IPC validation
- test: Verify page-title changes do not trigger Messenger notifications

## [v1.5.2] - 2026-10-09
- fix: Include Facebook end-to-end encrypted `/messages/e2ee/t/` conversations in row discovery and notification IPC validation
- test: Add end-to-end coverage for E2EE conversation notification routing

## [v1.5.1] - 2026-10-09
- fix: Recognize trailing blue unread dots in conversation layouts with regular-weight previews, including delayed dot updates
- fix: Detect unread styling that updates after message previews and distinguish repeated preview transitions
- fix: Reset badge notification baselines after stable decreases and delay distinct arrivals during toast cooldown
- fix: Cancel pending notifications on confirmed read/zero unread and prevent stale badges from restoring cleared app alerts
- improve: Acknowledge unidentified title/badge alerts after a focused rescan, validate empty badge signals, and refresh state on mode changes
- test: Expand notification coverage to 38 cases, including blue-dot detection, renderer/main-process reconciliation and timed races

## [v1.5.0] - 2026-09-27
- feat: Add persisted notification modes for original web notifications or Messenger-only app notifications
- feat: Detect new messages through conversation changes, with unread badges and page titles as fallback signals
- feat: Add optional message previews and a persistent Windows taskbar unread indicator with manual clearing
- fix: Deduplicate signals for the same message while allowing later new messages to notify again
- build: Bump Electron to 44.4.5

## [v1.4.0] - 2026-09-05
- feat: Add "Hide Top Bar" toggle in View menu with preference persistence
- style: Support hiding Facebook web top navigation bar and remove window-level outer scrollbar for a clean desktop experience
- build: Bump Electron to 44.2.0

## [v1.3.2] - 2026-09-02
- build: Upgrade build workflow to Node.js 24
- build: Bump Electron to 44.1.1 and electron-builder to 26.15.3
- build: Pin dependency versions in package.json instead of using wildcard / latest

## [v1.3.1] - 2026-07-10
- feat: Dynamically generate User-Agent and add User-Agent header when fetching updates from GitHub API
- feat: Implement safe URL opening checks to allow only http/https external links and enable renderer sandboxing
- fix: Enhance Facebook authentication popup security with strict subdomain allowlisting
- performance: Debounce DOM MutationObserver in preload script to reduce CPU usage

## [v1.3.0.20260707] - 2026-07-07
- build: Bump Electron to 43.0.0 (along with other dependency updates)

## [v1.3.0.20260425] - 2026-04-25
- feat: Add option to ignore current update version in update dialog

## [v1.2.2] - 2026-03-27
- fix: Resolve ERR_TOO_MANY_REDIRECTS (-310) load failure by clearing session storage and retrying

## [v1.2.1] - 2026-03-17
- fix: Resolve issue where copying entire message sometimes only copies the link

## [v1.2.0] - 2026-03-11
- feat: Change appId to `com.heresy.fbmessenger`
- feat: Add "Send Test Notification" option to Debug menu
- improve: Overall stability improvements

## [v1.1.2] - 2026-03-03
- fix: Fix message selection and copying behaviors

## [v1.1.1] - 2026-03-02
- improve: Decrease duplicate notifications and improve notification status check

## [v1.1.0.20260224] - 2026-02-24
- build: Bump Electron from 40.4.1 to 40.6.0

## [v1.1.0.20260222] - 2026-02-22
- main page URL changed to https://www.facebook.com/messages
- If redirected to Facebook homepage after login, please restart the app

## [v1.0.10.20260107] - 2026-01-07
- feat: improve context menu to distinguish between editable and non-editable areas
- feat: add "Copy Entire Message" option to context menu

## [v1.0.9-20251229] - 2025-12-29
- fix: fix shortcuts issue on macOS
- build: bump github actions dependencies

## [v1.0.8-20251223] - 2025-12-23
- feat: localize no-update-available message
- feat: move update settings to help menu and add manual check
- feat: use semver-compatible date version and add auto update check
- feat: add GitHub repository link to About dialog

## [v1.0.7] - 2025-12-19
- feat: upgrade to v1.0.7, add multi-language support (English/Traditional Chinese)
- feat: context menu enhancements (copy image, open link in browser)
- docs: update README with installation instructions for macOS

## [v1.0.6] - 2025-12-16
- feat: add more information to About dialog
- docs: fix typo in project name

## [v1.0.5] - 2025-12-15
- Initial release

# Changelog

All notable user-facing changes to SHANEX Print Manager Pro are documented here.

## v6.0.0 - 2026-12-23

### Major Release — Native Windows Experience

- Introduced the V6 native Windows experience and a refreshed unified workspace for print-shop operations.
- Brought online, kiosk, WhatsApp and walk-in work into a unified job-management workflow, with job visibility, priorities and progress tracking.
- Added a smart print-estimation workflow for preparing estimates and quotations.
- Expanded document preparation with improved print controls, Quick Look, PDF handling and print-layout tools.
- Improved Image Studio with free transform, proportional scaling, rotation and per-copy positioning.
- Added PDF Link Manager workflows for linking and unlinking related files using file hashes.
- Improved POS checkout and payment workflows, including a redesigned take-payment experience, tier discounts and receipt handling.
- Expanded customer communication and intake workflows across WhatsApp, Telegram, connected email and supported social imports.
- Added customizable customer-card templates, presets, live previews and theme-aware layouts.
- Refreshed Settings with improved navigation, search and shared controls across application sections.
- Improved print-shop reliability through WhatsApp media recovery, customer identity handling, queue performance, database maintenance and backup verification.
- Added workflow refinements including numbered duplicate jobs, Ctrl+J shortcuts, optional PDF page numbering and drag-to-separate PDF pages.

> Feature availability depends on the configured services and the installed build. See the V6 README and tagged release for current download and upgrade information.

## v5.1.4 - 2026-11-03

### Improved

- Reduced disruptive error and warning pop-ups for non-critical background issues.
- Routine background errors are now recorded in logs rather than repeatedly interrupting the user interface.

> This change improves error presentation; it does not mean all underlying errors have been eliminated.

## v5.0.4 - 2026-08-28

### Added

- Expanded Server Mode foundations for shared and multi-PC print-shop workflows.
- Added a live photocopy auto-counter workflow.
- Added live photocopy counter UI updates and state synchronization.
- Added stronger thermal receipt rendering with high-contrast output support.

### Improved

- Improved SNMP printer/copier polling and monitoring reliability.
- Refined the center panel and general UI behavior.
- Improved receipt generation and thermal-printer visibility.
- Improved live photocopy UI synchronization.
- Improved operating-mode settings visibility by hiding kiosk-only controls when kiosk mode is disabled.

### Fixed

- Fixed Native AOT pipe response serialization used by native/helper components.
- Strengthened duplicate file-import suppression to prevent repeated imports of the same incoming file.
- Improved printing behavior related to light or low-contrast output.

## v5.0.1 - 2026-08-14

### Major V5 Update

- Introduced the SHANEX V5 interface and additional theme options.
- Added and improved scanner integration, scan presets, and scan-to-file workflows.
- Expanded Printer Monitor, printer status, counter, and reporting workflows.
- Improved PDF printing, Quick Look, fillable-PDF handling, and print-template reliability.
- Improved POS, payments, receipts, credit, and Ready-for-Pickup workflows.
- Improved WhatsApp customer workflow, media recovery, customer search, and profile-picture handling.
- Improved Image Studio and Imposition Tools.
- Added LAN/server-mode groundwork and multi-PC workflow foundations.
- Reduced unnecessary preview/media processing and improved general performance and update reliability.

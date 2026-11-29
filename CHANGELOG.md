# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-11-28

### Added
- Initial release: single-file personal-contract tool.
- Six article types (Quit, Start, Habit, Limit, Deadline, Custom) with optional reason and lapse protocol.
- Counsel's notes linter gating signature.
- Typed-name + drawn signature, optional witness co-signature.
- SHA-256 seal over canonical terms with in-app verification.
- Ledger with streaks, per-period quotas, undo, and record log.
- Amend/release via request + cooling-off period; version history.
- Sealed letter to self, opened on review date.
- Print/PDF, `.ics` calendar export, JSON backup/import, stale-backup reminder.
- localStorage key `pact.store`, schema v1 with migration hook.

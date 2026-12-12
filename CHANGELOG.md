# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.2] - 2026-12-12

### Added
- **Custom icon** for the browser tab and the iPhone Home Screen: signed contract with a red wax seal (it had no icon before). Files: `icons/icon.svg` (source), `icons/apple-touch-icon.png` (180), `icons/icon-192.png`, `icons/icon-512.png`. `index.html` links `icons/icon.svg` and `icons/apple-touch-icon.png`.

### Notes
- iOS takes the Home Screen icon only when the shortcut is added. If one already exists, remove it and add it again.

## [1.1.1] - 2026-11-28

### Changed
- Cooling-off setting follows irrevocability: hidden ("Not applicable") when every article is irrevocable; relabelled "Cooling-off · other articles" with a scoped hint when some are.
- Signing notice reflects irrevocable articles instead of implying everything can be amended.

## [1.1.0] - 2026-11-28

### Added
- Irrevocable articles: per-article checkbox. Once sealed, the article can never be amended, released, or removed.
- Amendments carry irrevocable articles forward read-only ("sealed in version N"); they can't be edited, retyped, or deleted.
- Release is unavailable while any irrevocable article stands; amendment is unavailable when every article is irrevocable; "Declare fulfilled" waits until every irrevocable term has ended (never, for perpetual terms).
- Signing requires an extra acknowledgement naming the irrevocable articles.
- Document marks irrevocable articles and states the terms in the Terms section; ledger cards show an Irrevocable tag.
- Counsel: irrevocable articles require a lapse protocol (blocking); warns that sealed irrevocable text can't be corrected; warns about irrevocable medication/alcohol terms and taper plans.

### Fixed
- "Delete draft" during an amendment deleted the whole pact and its history. Amendment drafts now only offer "Discard amendment".

### Notes
- No schema change: `irrevocable` is an optional clause field, absent when false, so seals on existing pacts still verify.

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

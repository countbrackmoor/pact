# Pact

Draft, sign, and seal a personal contract with yourself. Track it after signing.

**Live:** https://gorgon.live/pact/

- **Articles:** Quit, Start, Habit (N× per period for a duration), Limit (≤ N per period), Deadline, Custom. Each takes an optional *Whereas* (reason) and *Lapse protocol*.
- **Counsel's notes:** linter that blocks incomplete pacts and flags brittle terms (forever-terms with no lapse protocol, too many articles, no review date, abrupt-withdrawal substances).
- **Signing:** typed name must match the party, plus a hand-drawn signature (pointer events, touch-friendly) and an optional witness co-signature.
- **Seal:** SHA-256 of the canonical terms (WebCrypto; FNV-1a fallback, labelled). "Verify seal" detects any later edit.
- **Ledger:** streaks for Quit, per-period quotas for Habit/Limit, due/achieved for Start/Deadline. Logging never touches the seal.
- **Amend / release:** formal request, then a cooling-off period (0h / 24h / 72h / 7d / 30d). Prior versions are archived and viewable.
- **Irrevocable articles:** optional per article. Once sealed they can never be amended, released, or removed; amendments carry them forward locked, and the pact can't be released while one stands. A lapse protocol is required.
- **Sealed letter:** hidden until the review date.
- **Export:** Print / Save as PDF (print stylesheet), calendar `.ics` of key dates, JSON backup / import.

## Storage

`localStorage` key `pact.store`, schema-versioned (`schema: 1`), migration in `migrate()`. No backend. A backup reminder appears when signed pacts exist and no export has been made in 14 days.

## Icon

`icons/icon.svg` is the source (signed contract with a red wax seal). The PNGs are renders of it: `apple-touch-icon.png` (180, iPhone Home Screen), `icon-192.png` and `icon-512.png`. Re-render them when the SVG changes.

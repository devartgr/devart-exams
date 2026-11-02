# DevArt Exams — Current State

## Development Source

Current manifest version:

`1.0.9`

The source contains:

- Package `pkg_devartexams`
- Component `com_devartexams`
- No module extensions
- No plugin extensions

## Implemented Source

The current source includes:

- Administrator management for exam packages, levels, sections, questions,
  answers, results, imports, data tools, and component options
- Frontend exam, learning, and result views
- CSV import and CSV/JSON export
- English, Greek and 13 additional administrator and site language files
  (`fr-FR`, `de-DE`, `es-ES`, `it-IT`, `pt-BR`, `cs-CZ`, `nl-NL`, `pl-PL`,
  `ru-RU`, `uk-UA`, `ja-JP`, `tr-TR`, `zh-CN`)
- Language generation/validation tooling under `scripts/i18n/`
- Component install, uninstall, and update SQL (`updates/mysql` through `1.0.9.sql`)
- Component installer schema maintenance (`repairSchema`) and uninstall data policy
- Exam-only `max_attempts`, fail-closed submit with attempt-token restore,
  transactional question save, section quota total cap (500)
- Conditional public cache headers on the package/level landing only;
  active exam / result / submit remain `no-store`
- Options: `learning_max_questions`, `guest_results_retention_days`
- Opportunistic guest-results prune from Data Tools when retention days > 0

## Deferred (not in 1.0.9 product path yet)

- Inline frontend JS → WebAssetManager / template partials
- ImportController split into dedicated services
- Participation restrictions (Access / IP / email / captcha) — roadmap feature

## Repository Tooling

- Validation and build tooling follows the package manifest.
- Build output belongs under `builds/` and must never overwrite an existing build.
- The package and component metadata require PHP 8.3.0 or newer and Joomla 6.0+.
- Unit tests live under `qa/` (not packaged into installable ZIPs).

## Verification Status

See `PROJECT_STATUS.md` for the last VPS-confirmed package path and SHA-256.
GitHub release publication is separate from milestone close.

## Exam timeout policy (1.0.8+)

In exam mode, a server-side timeout sets `timed_out=1` and forces `passed=0`.
The scored percentage is still stored. Learning mode keeps the scored pass/fail.

## Attempt quota policy (1.0.9+)

`max_attempts` counts only rows with `attempt_mode = exam`. Learning / practice
attempts do not consume the exam quota.

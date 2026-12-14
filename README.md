# DevArt Exams

Modern examination and quiz package for Joomla 6, designed for certification systems, training platforms, learning portals, educational websites, and large question banks.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-1.0.10-orange)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-red)

---

## Overview

DevArt Exams is a modern Joomla 6 examination and quiz package built for secure, scalable and production-ready exam delivery.

It is designed for certification systems, radio amateur preparation platforms, employee training programs, educational websites, online testing environments and large question banks.

The package focuses on clean Joomla 6 architecture, frontend usability, production reliability, secure exam handling and efficient administration workflows.

---

## Features

### Exam Engine

- Real exam mode
- Learning / practice mode
- Configurable pass percentage
- Configurable question limits per level
- Configurable attempt limits
- Optional guest access
- Timer support with server-side enforcement
- Automatic pass / fail evaluation
- Official exam result storage
- Instant feedback in learning mode
- Answer explanations support
- Flagged questions for review
- Progress tracking
- Section-based performance analytics
- Weak area analysis
- Duplicate submission protection
- Attempt question whitelist and session integrity protections
- Cache-safe exam session handling (`Cache-Control: no-store`)

### Learning Mode

- Random exam-sized practice sessions
- Full level question bank learning
- Menu-controlled learning behavior
- Optional frontend user mode selection

### Question Bank Management

Structured hierarchy:

- Packages
- Levels
- Sections
- Questions
- Answers

Features:

- Multiple choice question workflows
- Unlimited answer options per question
- Image support for questions and answers
- CSV import with validation preview
- JSON import/export for site-to-site migrations
- Data tools for diagnostics and safe cleanup
- ACL-aware administrator workflow
- Hub-style administrator dashboard

---

## Requirements

- Joomla 6.0+
- PHP 8.3.0+
- MySQL/MariaDB with utf8mb4 support

---

## Current version (1.0.10)

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Full GPL-3.0 license text shipped in the package ZIP and every inner extension ZIP
- GitHub repository renamed to `devart-exams`; package installer migrates the update site URL
- Administrator dashboard hubs: GitHub, JED, and Demo

## Installation

Download the latest package ZIP from [GitHub Releases](https://github.com/devartgr/devart-exams/releases/latest) and install it through Joomla Extensions → Install.

The package contains only `com_devartexams`.

Joomla native updates use a single package update URL:

https://raw.githubusercontent.com/devartgr/devart-exams/main/update.xml

---

## Languages

Bundled locales:

`en-GB`, `el-GR`, `fr-FR`, `de-DE`, `es-ES`, `it-IT`, `pt-BR`, `cs-CZ`,
`nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`, `ja-JP`, `tr-TR`, `zh-CN`

---

## Cloudflare / full page cache

Active exam runner, submit and result pages must remain excluded from Cloudflare full page cache.

Recommended bypass: frontend `option=com_devartexams` (or the exam menu item).

Excluding only the submit URL is **not** sufficient for real exam mode.

Also configure:

- **Behind Load Balancer / reverse proxy** so Joomla sees the real client IP (needed for IP anonymization).
- A Cloudflare **Rate Limiting** rule on the exam submit endpoint. The in-app submit rate guard is session-based and can be bypassed by clearing cookies.
- Do not use Edge Cache TTL / “cache everything” rules that ignore origin `no-store`.
- Do not enable temporary/edge caching of the exam page itself.

### Joomla System – Page Cache

`plg_system_cache` ignores component `Cache-Control: no-store`. If enabled, exclude `option=com_devartexams` (or at least `start_exam=1` and `view=result`, including SEF menu URLs). Otherwise guests can receive another visitor’s attempt token or result page.

See `docs/roadmap.md` for the full site-ops checklist.

---

## Uninstall data policy

The component option **Keep Data on Uninstall** defaults to **No**. When disabled, uninstall removes DevArt Exams database tables. Enable it only when you intentionally want to preserve data across uninstall/reinstall.

---

## License

GNU General Public License version 3 or later.

## Author

Stathopoulos Kostas - DevArt  
https://devart.gr

> DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
> Joomla! is a registered trademark of Open Source Matters, Inc.

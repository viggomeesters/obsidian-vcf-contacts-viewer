# Changelog

## [0.1.3] - 2026-12-15

- The active view button, the selected contact and the warnings use the theme's accent and warning colours instead of fixed colours, so the viewer follows the theme and light or dark mode.

## 0.1.2 - 2026-11-16

- Adapt compact layouts to viewer pane width while retaining the existing viewport fallback.
- Verify behavior on Obsidian 1.15.1 using isolated synthetic fixtures.

## 0.1.1 - 2026-10-25

- Cross-platform production build.
- Current Community installation documentation.


## 0.1.0

- Initial read-only `.vcf` viewer.
- Added vCard 3.0 and 4.0 parsing for common contact fields.
- Added multi-contact file support.
- Added contact list, detail view, raw source view, search, warnings, and refresh.
- Added import-preflight warnings for unsupported fields, malformed cards, version mismatches, folded-line issues, encoded fields, and PHOTO handling.

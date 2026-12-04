# Changelog

## [1.6.2] - 2026-12-04

### Changed

- Minimum WordPress version is now 7.0.
- Updated dependencies, including Plugin Update Checker 5.7 and development tooling (WPCS 3.4.1, PHP_CodeSniffer 3.13.6, PHPCSUtils 1.2.3, Pest 4.7).

## [1.6.1] - 2026-12-04

### Changed

- Tested up to WordPress 7.2.

## [1.6.0] - 2026-10-26

### Changed

- Styles use WordPress Design System (`--wpds-*`) tokens, so the UI follows WordPress 7.0+ styling automatically. With Virtual Media Folders 2.2.0+ on WordPress 6.8–6.9, the classic admin palette is used.
- Every token has an inline WP 7 fallback value, so the add-on manager still renders correctly with Virtual Media Folders < 2.2.0 on WordPress < 7.
- Accent colors follow the admin color scheme on all supported WordPress versions.
- The admin stylesheet depends on the `vmfo-tokens` style when Virtual Media Folders registers it.

### Removed

- Separate WordPress 7 override stylesheet (`assets/css/wp7-compat.css`).

## 1.5.5

### Added

- Search add-on (`vmfa-search`) in the add-on catalog — typo-tolerant Media Library search powered by Loupe.

### Changed

- Tested up to WordPress 7.1.

## 1.5.4

### Changed

- Renamed "Add-on Manager" menu to "VMF Add-ons" for consistency.
- Moved VMF Add-ons menu to bottom of Media submenu (position 901).

## 1.5.3

### Fixed

- Add-on installation now correctly renames extracted directories, preventing discovery issues and duplicate installs

## 1.5.2

### Changed

- Updated AI Ability add-on description to reflect all MCP-ready abilities and add-on workflows

## 1.5.1

### Changed

- Updated Rules Engine add-on description to mention EXIF and IPTC condition matchers

## 1.5.0

### Added

- AI Ability add-on to the catalog — registers MCP tools for AI agents via WordPress Abilities API

## 1.4.0

### Added

- Migrate add-on to the catalog — import folders from Enhanced Media Library, FileBird, Real Media Library, HappyFiles, WP Media Folder, Media Library Assistant, and CatFolders

## 1.3.0

### Added

- WP 7.0+ design-token style overrides for the add-on manager admin page

### Fixed

- Cache failed GitHub release lookups as empty string to avoid repeated null transient misses

## 1.2.4

### Fixed

- Fixed: Cache failed GitHub release lookups for 15 minutes to prevent hitting unauthenticated API rate limit (60/hr).

## 1.2.3

### Security

- Updated dependencies.

## 1.2.2

- Changed: Tested up to WordPress 7.0

## 1.2.1

- Updated: Norwegian (nb_NO) translations for new issue-link strings.

## 1.2.0

- Added: "Report bug" and "Request feature" links per add-on card, linking directly to GitHub issue templates.
- Added: GitHub issue templates (bug report & feature request) for all add-on repositories.

## 1.1.0

- Added: Norwegian (nb_NO) translation.
- Added: i18n build scripts via package.json.

## 1.0.1

- Tested up to WordPress 6.9.

## 1.0.0

- Added: "View details" modal using WordPress core's native plugin information renderer.
- Added: Client-side tab switching for instant navigation within the modal.
- Added: Patch-level version normalization for "Tested up to" to prevent false compatibility warnings.
- Removed: Activate/install button from the modal footer (managed from the card grid instead).
- Removed: Screenshots tab from the modal.

## 0.2.0

- Show update count badge on the Add-on Manager menu item (red bubble, same pattern as Editorial Workflow review count).

## 0.1.0

- Initial release with add-on catalog and manager UI.
- Install, activate, update, deactivate, and delete supported add-ons.
- Manual "Check updates now" action.
- 3-column card grid with custom CSS (no WordPress plugin-install style dependencies).
- Cards sorted alphabetically by title.
- GitHub Updater integration for self-updates via plugin-update-checker.
- GitHub Actions workflows for automated zip builds on release.
- Pest + Brain Monkey test suite (27 tests, 84 assertions).

=== Virtual Media Folders - Add-On Manager ===
Contributors: soderlind
Tags: media, folders, addons, manager
Requires at least: 7.0
Tested up to: 7.2
Requires PHP: 8.3
Stable tag: 1.6.2
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Install and manage add-ons that extend Virtual Media Folders.

== Description ==

Adds a Media Library admin screen for installing, activating, updating, deactivating, and deleting supported Virtual Media Folders add-ons.

== Installation ==

1. Upload the `vmfa` folder to `wp-content/plugins/`.
2. Activate the plugin through the "Plugins" menu in WordPress.
3. Go to Media -> Add-on Manager.

== Frequently Asked Questions ==

= Does this plugin install add-ons automatically? =

It lets you install add-ons and then activate them manually.

= Where do updates come from? =

Update checks use the latest GitHub releases for each supported add-on.

== Changelog ==

= 1.6.2 =
* Changed: Minimum WordPress version is now 7.0.
* Changed: Updated dependencies, including Plugin Update Checker 5.7.

= 1.6.1 =
* Changed: Tested up to WordPress 7.2.

= 1.6.0 =
* Changed: Styles use WordPress Design System tokens, so the UI follows WordPress 7 styling. On WordPress 6.8–6.9 with Virtual Media Folders 2.2.0+, the classic admin palette is used.
* Changed: Built-in token fallbacks keep the add-on looking right with older Virtual Media Folders versions.
* Changed: Accent colors follow the admin color scheme.
* Removed: Separate WordPress 7 override stylesheet.

= 1.5.5 =
* Added: Search add-on (vmfa-search) to the catalog — typo-tolerant Media Library search powered by Loupe.
* Changed: Tested up to WordPress 7.1.

= 1.5.4 =
* Changed: Renamed "Add-on Manager" menu to "VMF Add-ons" for consistency.
* Changed: Moved VMF Add-ons menu to bottom of Media submenu.

= 1.5.3 =
* Fixed: Add-on installation now correctly renames extracted directories, preventing discovery issues and duplicate installs.

= 1.5.2 =
* Changed: Updated AI Ability add-on description to reflect all MCP-ready abilities and add-on workflows.

= 1.5.1 =
* Changed: Updated Rules Engine add-on description to mention EXIF and IPTC condition matchers

= 1.5.0 =
* Added: AI Ability add-on to the catalog — registers MCP tools for AI agents via WordPress Abilities API.

= 1.4.0 =
* Added: Migrate add-on to the catalog — import folders from Enhanced Media Library, FileBird, Real Media Library, HappyFiles, WP Media Folder, Media Library Assistant, and CatFolders.

= 1.3.0 =
* Added: WP 7.0+ design-token style overrides for the add-on manager admin page
* Fixed: Cache failed GitHub release lookups as empty string to avoid repeated null transient misses

= 1.2.4 =
* Fixed: Cache failed GitHub release lookups for 15 minutes to prevent hitting unauthenticated API rate limit.

= 1.2.3 =
* Security: Updated dependencies.

= 1.2.2 =
* Changed: Tested up to WordPress 7.0

= 1.2.1 =
* Updated: Norwegian (nb_NO) translations for new issue-link strings.

= 1.2.0 =
* Added: "Report bug" and "Request feature" links per add-on card, linking directly to GitHub issue templates.
* Added: GitHub issue templates (bug report & feature request) for all add-on repositories.

= 1.1.0 =
* Added: Norwegian (nb_NO) translation.
* Added: i18n build scripts via package.json.

= 1.0.0 =
* Added: "View details" modal using WordPress core's native plugin information renderer.
* Added: Client-side tab switching for instant navigation within the modal.
* Added: Patch-level version normalization for "Tested up to" to prevent false compatibility warnings.
* Removed: Activate/install button from the modal footer.
* Removed: Screenshots tab from the modal.

= 0.2.0 =
* Added: Update count badge on the Add-on Manager menu item.

= 0.1.0 =
* Initial release with add-on catalog and manager UI.
* Install, activate, update, deactivate, and delete supported add-ons.
* Manual "Check updates now" action.
* 3-column card grid with custom CSS (no WordPress plugin-install style dependencies).
* Cards sorted alphabetically by title.
* GitHub Updater integration for self-updates via plugin-update-checker.
* GitHub Actions workflows for automated zip builds on release.
* Pest + Brain Monkey test suite (27 tests, 84 assertions).

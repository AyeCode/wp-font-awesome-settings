# Changelog

All notable changes to the AyeCode Font Awesome Settings will be documented in this file.

## [3.0.6-beta] - 2026-12-16
- SVG sanitizer library updated from 0.22 to 1.1.1, which fixes a stored XSS and other security issues - FIXED
- `composer/installers` requirement, which a library package does not use - REMOVED
- Developer docs and tooling files are left out of release archives - CHANGED

## [3.0.5-beta] - 2026-12-15
- Release builds were missing the YAML parser, so changing the version or Pro settings caused a fatal error when the free icon libraries were generated; it moved from `build/` to `src/Lib/`, which always ships - FIXED
- A failed GitHub version check could load Font Awesome from a `v0` CDN address; the bundled version is now used until the check works again - FIXED
- An icon that could not be fetched was requested again on every page view; the failure is now remembered for an hour when the icon does not exist and five minutes otherwise - FIXED
- An icon title or attribute containing `$1` broke the inline SVG markup - FIXED
- Invalid attribute names passed to `ayecode_get_icon()` are dropped from inline SVG output - FIXED
- Clear Cache now covers every Pro sharp and sharp duotone style, and no longer empties the whole site's object cache - FIXED
- A YAML parse error or JSON encoding failure while generating icon libraries is now reported correctly - FIXED
- Unused `enqueue_editor_styles()` and `enqueue_editor_scripts()` methods - REMOVED
- Inline SVG icons no longer carry the `xmlns` attribute, which an HTML document ignores - CHANGED
- `ayecode_get_icon()` dropped the `title` option when rendering an `<i>` tag, so a tooltip set on an icon (the review form's rating stars) only showed in SVG mode; the attribute is now set in every mode - FIXED
- The Loading Method field on the settings page shows the effective method, so a default set through the `wp-font-awesome-settings` filter (BlockStrap sets SVG) is what the page selects when nothing has been saved - CHANGED
- The Kit URL field showed as required in SVG mode, but SVG mode never used it for free icons (they come from the CDN; Pro icons use the API key); the field now appears only for the KIT method or SVG with Pro, where the admin loads it for Pro icons, and is no longer marked required - FIXED
- Every icon rendered read and parsed the plugin settings and parsed its identifier twice, about 9 ms for the 400 icons of a listing page; the settings are built once per request and each identifier is parsed once - CHANGED

## [3.0.4-beta] - 2026-09-30
- Inline SVG icons no longer include the XML declaration and are minified - FIXED

## [3.0.3-beta] - 2026-05-18
- Added `title` as a allowed param for `ayecode_icon()` - ADDED

## [3.0.2-beta] - 2026-04-22
- Changed to new AyeCode package autoloader standards - CHANGED

## [3.0.1-beta] - 2026-04-08
- Autoloader fix - CHANGED

## [3.0.0-beta] - 2026-04-07
* Settings page now uses AyeCode-UI - CHANGED
* Custom icons option added - ADDED
* Helper functions added  which should always be used ayecode_get_icon() and ayecode_icon() - ADDED
* Added our own icon picker - ADDED

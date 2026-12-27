# Common WordPress Edge Cases

[Home](../../README.md) · [Good vs. Bad Examples](examples.md) · [Release Checklist](88-control-checklist.md) · [References](references.md)

These are recurring problems seen in WordPress development. They are not expected behavior. They do not happen in every plugin, and this guide does not rank how often they occur.

Use this page if your plugin has the related feature. It explains how to spot problems and avoid them. It adds no new rules to WPDF. The 88 control IDs remain the source of release requirements.

## 1. Blocks that break after an update

**Applies when:** A plugin registers blocks or stores block content.

**Problem:** A change to a saved block's HTML or attributes can make old posts fail block validation in the editor. The public page may still render while editing the post fails.

**Better approach:** Keep old saved content working. For static blocks, use the Block Editor's deprecation and migration tools where needed, or keep the old block type available. Use the documented API for dynamic blocks too. Check data formats before changing them.

**Check:** Open posts made with older supported plugin versions. Edit and save them. Check their public display and confirm the content remains intact.

**Related rules:** WP-01, DL-03, VR-01.

[Block metadata](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/) · [Block deprecation](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-deprecation/)

## 2. Private information in interactive blocks

**Applies when:** The plugin sends server data into browser scripts, attributes, or interactive block state.

**Problem:** A value may be absent from the visible page but still be present in its source or browser data. The Interactivity API can send state and context from PHP to the browser. Hiding a value from view does not protect it.

**Better approach:** Send only the data the current user may receive. Use safe encoding for the output context and keep secrets on the server. Check the user's permission again before protected actions.

**Check:** Inspect page source, script data, responses, and interactive state as a visitor and as users with different access rights. Confirm that no private values are served through a shared public cache.

**Related rules:** SE-02, SE-03, SE-08, PF-04.

[Interactivity API](https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/) · [Client-side navigation and embedded state](https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/core-concepts/client-side-navigation/)

## 3. Bundled libraries conflict with other plugins

**Applies when:** The plugin includes PHP libraries, such as packages installed with Composer.

**Problem:** Active plugins share a PHP runtime. Two plugins can load different versions of a library with the same class names. The result may be a fatal error or a call to an incompatible method. A lockfile helps reproduce your own build but does not isolate other plugins.

**Better approach:** Track versions and test for conflicts. Use a suitable way to isolate library names, use an agreed compatible shared library, or avoid a library that is not needed. A class-exists check alone does not prove the loaded version works. No particular scoping tool is required.

**Check:** Test with common supported plugins that bundle the same library, in both load orders. Check the final package and its licenses.

**Related rules:** WP-03, WP-04, SE-11, VR-05.

[WordPress plugin best practices](https://developer.wordpress.org/plugins/plugin-basics/best-practices/) · [Plugin Directory guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/)

## 4. Data exposed through WordPress features

**Applies when:** The plugin adds content types, taxonomies, metadata, REST routes, or abilities.

**Problem:** A developer may enable REST support to use the Block Editor and forget that WordPress now has routes for the content. Exposure depends on the content settings, REST controller, post status, permissions, and the registered fields. Search, revisions, feeds, and sitemaps have their own rules. The Abilities API also has its own access rules and opt-in settings.

**Better approach:** Decide what can be public and what is private. Do not expose sensitive meta fields to public responses. Use suitable capabilities and field-level checks. The meta auth_callback helps with permission checks such as changes to meta values; it is not a general filter for hiding readable fields. Only opt in to abilities that are intended to be available, on WordPress versions that support them.

**Check:** Inspect the routes and the content output as an anonymous user, a user with limited access, and a user with the right access. Test reading and writing separately. Check related search, feeds, sitemaps, revisions, and abilities where relevant. Confirm private records and fields stay private.

**Related rules:** SE-03, SE-06, DS-05, PR-04.

[Custom content types](https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-rest-api-support-for-custom-content-types/) · [REST response fields](https://developer.wordpress.org/rest-api/extending-the-rest-api/modifying-responses/) · [Abilities REST endpoints](https://developer.wordpress.org/apis/abilities-api/rest-api-endpoints/)

## 5. Multisite setup and removal

**Applies when:** The plugin supports a network of WordPress sites.

**Problem:** Running setup or cleanup for every site in one request may exhaust time or memory on a large network. New sites created after network activation may be missing needed resources. Forgetting to restore the previous site after a switch can mix up data and access checks.

**Better approach:** Identify network-wide and site-specific resources. Use bounded batches or safe setup when each site first needs the feature. Handle site creation and removal with the right hooks if needed. Restore site context after each switch. If removal needs a long cleanup, provide a safe process before deleting the plugin files; do not depend on its scheduled tasks after removal.

**Check:** Test single-site and network activation, create another site, check isolation, then test updates and removal. Test a network size within your support scope, including interrupted work and recovery.

**Related rules:** PF-03, DL-05, DL-07, DL-09.

[Site initialization hook](https://developer.wordpress.org/reference/hooks/wp_initialize_site/) · [Site removal](https://developer.wordpress.org/reference/functions/wp_uninitialize_site/) · [Restore site context](https://developer.wordpress.org/reference/functions/restore_current_blog/)

## 6. Repeated startup work and leftover access rights

**Applies when:** The plugin stores options, adds URL routes, or changes roles and capabilities.

| Problem | Better approach | Check |
|---|---|---|
| Large options load on every request. | Set autoload to false for options not needed on most requests. Use supported option APIs. | Measure autoloaded option size and request costs before and after. |
| Rewrite rules refresh on every page load. | Refresh only after the rules change, such as at the right stage of activation or deactivation. Register rules first when adding them. | Check that ordinary requests do not repeatedly flush rules. |
| Plugin-only permissions remain after removal. | Track plugin-owned roles and grants. Remove unneeded ones at the right lifecycle stage; preserve shared roles and access other features need. | Test activation, deactivation, upgrades, and uninstall. Check the remaining rights. |

**Related rules:** PF-02, DL-05, DL-06, DL-07, SE-03.

[Option autoload API](https://developer.wordpress.org/reference/functions/wp_set_option_autoload_values/) · [Rewrite rules](https://developer.wordpress.org/reference/classes/wp_rewrite/flush_rules/) · [Role capabilities](https://developer.wordpress.org/reference/classes/wp_role/remove_cap/) · [User capabilities](https://developer.wordpress.org/reference/classes/wp_user/remove_cap/)

## 7. Work without a browser and unattended updates

**Applies when:** The plugin runs scheduled work, supports WP-CLI, upgrades saved data, or is distributed outside WordPress.org.

**Problem:** CLI, cron, and background jobs may have no browser cookies, request host, remote address, or admin screen. Upgrades may also run before anyone opens the admin area. A private plugin with a matching name in the public directory may receive the wrong update.

**Better approach:** Check the execution context before using browser-only values. Schedule work safely and handle delays, including sites that use a system scheduler. Run versioned, repeat-safe upgrades before a feature uses changed data. Test unattended updates. Use the Update URI header for non-directory plugins where supported to avoid an accidental directory update; it does not create a trusted updater by itself.

**Check:** Run the relevant tasks from the command line, scheduler, web requests, and unattended updates. Turn on debug logging in a test environment and look for plugin errors and lifecycle warnings. Test without first visiting wp-admin. Confirm that the correct update source is used.

**Related rules:** WP-02, WP-04, WP-06, DL-03, DL-08, VR-01.

[Plugin headers](https://developer.wordpress.org/plugins/plugin-basics/header-requirements/) · [WP-Cron](https://developer.wordpress.org/plugins/cron/) · [WP-CLI](https://developer.wordpress.org/cli/commands/) · [Translation timing in WordPress 6.7](https://make.wordpress.org/core/2024/10/21/i18n-improvements-6-7/)

## Use this page in a review

Record the related control IDs, the feature you tested, and the results. A failure in a case that applies should be assessed under the existing rules. Do not add extra release requirements just because an unrelated case appears here.

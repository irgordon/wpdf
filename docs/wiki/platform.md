# WordPress Platform (WP)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Build on WordPress rather than changing its core. An API is a supported way for your code to use a platform feature. A hook lets your plugin run when WordPress reaches a given point or change a value before WordPress uses it.

| ID | Requirement |
|---|---|
| WP-01 | MUST use documented WordPress APIs and hooks. MUST NOT change WordPress core or files owned by other plugins or themes. |
| WP-02 | MUST include a valid plugin header with a unique name, version, description, and minimum WordPress and PHP versions. Include license and dependency details when they apply. For plugins sold or shared outside WordPress.org, SHOULD use the Update URI header where supported. |
| WP-03 | MUST use unique prefixes or namespaces to avoid conflicts. Apply them to functions, classes, settings, hooks, asset handles, routes, scheduled jobs, and database resources as needed. Address conflicts from bundled libraries under SE-11. |
| WP-04 | MUST check required versions and dependencies before using them. Avoid fatal errors from missing or unsupported components where possible. Document any limits. |
| WP-05 | SHOULD keep file and code layout simple by avoiding unused layers, empty wrappers, and tools that add work without a clear benefit. Classes, autoloading, containers, and build tools are optional. |
| WP-06 | MUST load code at the right stage of WordPress startup or operation. Use the right hooks. Handle supported web, command-line, scheduled, and update contexts without assuming a browser or admin screen is present. MUST NOT rely on undocumented behavior when a public API is available. |
| WP-07 | MUST follow relevant WordPress PHP, HTML, CSS, and JavaScript coding conventions in your own code. Use platform APIs as defined in WP-01 and WP-06. Do not rewrite third-party code just to match your formatting. Security and accessibility outcomes are assessed under SE and AX. |
| WP-08 | SHOULD use WordPress APIs for settings, users, content, metadata, media, HTTP, REST, scheduled work, caching, and privacy when they meet the need. |
| WP-09 | MUST state which environments you support. PHP 8.3 or newer is the recommended starting point for new plugins in this edition. Test newer supported PHP versions with your chosen WordPress versions. State the limits of any older version support. |
| WP-10 | MUST work with the active theme and other site features within your stated support limits. MUST NOT take over unrelated site behavior without notice. |

## File layout

The main plugin file is the starting point. Add folders for admin screens, public features, assets, templates, translations, tests, or shared code only when needed. Add an uninstall file if the plugin needs one. A one-file plugin is valid. WPDF does not require a fixed layout or framework.

## Modern WordPress tools

Use the [Block Editor](https://developer.wordpress.org/block-editor/), [block.json](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/), and [Interactivity API](https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/) if your feature needs them. Use [WP-Cron](https://developer.wordpress.org/plugins/cron/) or [WP-CLI](https://developer.wordpress.org/cli/commands/) where useful. Declare supported environments and dependencies. The Requires Plugins header uses WordPress.org-style plugin slugs; still check versions and required features at runtime.

See [common WordPress edge cases](common-edge-cases.md) for examples of problems to look for. WPDF does not require these APIs or tools in every plugin.

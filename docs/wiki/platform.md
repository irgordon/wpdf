# Platform foundation (WP)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

| ID | Requirement |
|---|---|
| WP-01 | MUST use documented WordPress APIs and hooks. MUST NOT change WordPress core or files owned by other plugins or themes. |
| WP-02 | MUST include a valid plugin header with a unique name, version, description, minimum WordPress and PHP versions, and relevant license and dependency details. |
| WP-03 | MUST use unique prefixes or namespaces for functions, classes, settings, hooks, asset handles, routes, scheduled jobs, and database resources where applicable. |
| WP-04 | MUST check required versions and dependencies before using them. Handle missing or incompatible components without fatal errors where possible. Explain any limits. |
| WP-05 | SHOULD use the simplest file and code organization appropriate to the functionality. Classes, autoloading, containers, and build tooling are optional. |
| WP-06 | MUST load code on appropriate WordPress lifecycle hooks; MUST NOT rely on undocumented behavior where a public API exists. |
| WP-07 | MUST conform to applicable WordPress PHP, HTML, CSS, JavaScript, security, and accessibility coding guidance for owned code. Where third-party code follows a separate style, do not rewrite it solely for formatting. |
| WP-08 | SHOULD prefer WordPress settings, user, content, metadata, media, HTTP, REST, cron, caching, and privacy APIs when they satisfy requirements. |
| WP-09 | MUST declare supported environments. PHP 8.3+ is the recommended new-development baseline as of this edition; test newer supported releases with the declared WordPress versions. Legacy support must be explicit and bounded. |
| WP-10 | MUST keep customer-facing content and presentation compatible with the active theme and existing site features within the documented support limits. MUST NOT silently take over unrelated site behavior. |

### Organization

The main plugin file is the entry point. Additional directories may include includes/, admin/, public/, assets/, templates/, languages/, and tests/ when needed. An uninstall.php file may be included where appropriate. A single-file plugin is valid. No fixed directory structure or framework is mandated.

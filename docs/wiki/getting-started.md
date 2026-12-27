# How to Use WPDF

[Home](../../README.md) · [Engineering Examples](examples.md) · [Release Checklist](release-checklist.md)

WPDF helps you build a plugin that does its job well without adding needless complexity. It does not tell you which framework, design, folder layout, or coding pattern to use.

## Before you write code

1. Define what the plugin does and who uses it.
2. List supported WordPress and PHP versions, required plugins, and any limits.
3. Decide whether the plugin creates public content, handles user data, calls outside services, runs scheduled work, supports multisite, or handles money.
4. Read the relevant topics in the [development guide](../../README.md#development-guide).

## How to read requirements

Each rule has an ID. Use it when writing tests or reviewing code.

- **MUST:** Required when the rule applies.
- **SHOULD:** Recommended. Explain any meaningful reason for doing it differently.
- **MAY:** Optional.

A rule about payments does not apply to a plugin without payments. A rule about accessibility applies when the plugin creates an interface. Do not treat an untested requirement as passed.

## Work with WordPress

Use WordPress features when they meet your needs. Keep code understandable. Add libraries, classes, and build tools only when they make the plugin easier to build or maintain.

Functionality, usability, and speed are key goals. Accessibility, security, compatibility, privacy, and data integrity are essential safeguards. A fast plugin that loses data or excludes users is not ready.

## Before release

Use the [release checklist](release-checklist.md). Record test results, limits, and the exact version you checked. Install and test the same package you plan to distribute. Check the complete website where the plugin will be used.

Plugin developers control their own software. Site owners control the active theme, hosting, content, and other installed plugins. Some outcomes, including full website accessibility and search performance, need both.

WPDF does not override laws, payment requirements, or WordPress.org distribution rules. See the [official references](references.md).


## Common terms

- **API:** A supported way for software to use another feature.
- **Hook:** A point where WordPress lets a plugin run code or change a value.
- **Dependency:** A library or other plugin your plugin needs.
- **Authentication:** Checking who a user is.
- **Authorization:** Checking what a user may do.
- **Nonce:** A WordPress token that helps protect certain requests from forgery. It does not grant access.
- **Validation:** Checking whether input follows the rules. Sanitizing cleans accepted input. Escaping makes output safe for where it is displayed.
- **REST and AJAX:** Common ways for a browser or another application to send requests to WordPress.
- **Cache:** Stored results used to avoid repeating work.
- **WCAG:** Web Content Accessibility Guidelines.
- **SEO:** Search engine optimization, or helping search engines find and understand content.
- **PCI DSS:** Payment Card Industry Data Security Standard.
- **CI:** Continuous integration, or automated checks when code changes.
- **UTC:** A common time standard used across time zones.

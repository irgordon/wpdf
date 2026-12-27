# How to Use WPDF

[Home](../../README.md) · [Engineering Examples](examples.md) · [Release Checklist](release-checklist.md)

WPDF helps you build a plugin that does its job well without adding needless complexity. It does not tell you which framework, design, folder layout, or coding pattern to use.

## Before you write code

1. Define what the plugin does and who uses it.
2. List supported WordPress and PHP versions, required plugins, and any limits.
3. Decide whether the plugin creates public content, handles user data, calls outside services, runs scheduled work, supports multisite, or handles money.
4. Read the relevant topics in the [development guide](../../README.md#development-guide).

## How to read requirements

Each rule has an ID. Use it when writing tests or reviewing code. The capitalized words follow [BCP 14](https://www.rfc-editor.org/info/bcp14/) (RFC 2119 and RFC 8174). Lowercase words have their usual meaning.

- **MUST:** Required when the rule applies.
- **MUST NOT:** Forbidden when the rule applies.
- **SHOULD:** Recommended. Explain a meaningful reason for doing it differently.
- **SHOULD NOT:** Usually avoid. Explain a meaningful reason for doing it.
- **MAY:** Optional.

A rule about payments does not apply to a plugin without payments. A rule about accessibility applies when the plugin creates an interface. Do not treat an untested requirement as passed. If a rule has more than one clause, check each one. A recommended choice does not waive a mandatory clause. Use one piece of evidence for related rules when it covers them. Mark a whole rule NOT APPLICABLE only if none of its clauses apply. If only some apply, record which ones. For example, when a plugin uses no cache, the caching safeguards in PF-04 do not apply; still consider whether caching would help. A decision not to use caching does not waive safeguards if a cache is later added.

## Choose a starting profile

| Profile | Examples | Start with |
|---|---|---|
| 1. Core or utility | Admin tools, command-line tools, small integrations | WP, FU, SE, DL, VR; add AX for interfaces, PF for affected tasks, and PR or DS where relevant |
| 2. Public or interactive | Blocks, shortcodes, public forms | Profile 1 plus relevant AX, PF, DS, PR |
| 3. Commercial or sensitive | Payments, orders, memberships, sensitive data | Profile 1 or 2 plus TR for financial features and deeper checks where needed |

A profile helps you decide where to start. It never waives an applicable rule. A small utility with an admin screen still needs accessibility checks. A free plugin that handles payments still needs transaction checks.

## Work with WordPress

Use WordPress features when they meet your needs. Keep code understandable. Add libraries, classes, and build tools only when they make the plugin easier to build or maintain.

Functionality, usability, and speed are key goals. Accessibility, security, compatibility, privacy, and data integrity are essential safeguards. A fast plugin that loses data or excludes users is not ready.

## Before release

Use the [release checklist](release-checklist.md) and the [88-control assessment](88-control-checklist.md). Record results, limits, and the exact package you checked. Test a representative site first. Plan and record the live checks separately once deployed. See [Testing and Release](verification.md) for the two stages. The [common WordPress edge cases](common-edge-cases.md) page can help you spot issues when they apply.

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

# How to Use WPDF

[Home](../../README.md) · [Engineering Examples](examples.md) · [Release Checklist](release-checklist.md)

WPDF helps you build the smallest plugin that does its job well. It does not tell you which framework, design, folder layout, or programming pattern to use.

## Before you write code

1. Define what the plugin does and who uses it.
2. List supported WordPress and PHP versions, required plugins, and any limits.
3. Decide whether the plugin creates public content, handles user data, calls outside services, runs scheduled work, supports multisite, or handles money.
4. Read the relevant topics in the [development guide](../../README.md#development-guide).

## How to read requirements

Each requirement has an ID so you can refer to it during development and review.

- **MUST:** Required when the rule applies.
- **SHOULD:** Recommended. Explain any meaningful reason for doing it differently.
- **MAY:** Optional.

A rule about payments does not apply to a plugin without payments. A rule about accessibility applies when the plugin creates an interface. Do not treat an untested requirement as passed.

## Work with WordPress

Use WordPress features when they meet your needs. Keep code understandable. Add libraries, classes, and build tools only when they make the plugin easier to build or maintain.

Functionality, usability, and speed are key goals. Accessibility, security, compatibility, privacy, and data integrity are essential safeguards. A fast plugin that loses data or excludes users is not ready.

## Before release

Use the [release checklist](release-checklist.md). Record test results, limitations, and the actual version checked. Install and test the same package you plan to distribute. Check the complete website where the plugin will be used.

Plugin developers control their own software. Site owners control the active theme, hosting, content, and other installed plugins. Some outcomes, including full website accessibility and search performance, need both.

WPDF does not override laws, payment requirements, or WordPress.org distribution rules. See the [official references](references.md).

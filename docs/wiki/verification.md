# Testing and Release (VR)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Test what your plugin does before release. Check that the package users receive is the same one you tested.

| ID | Requirement |
|---|---|
| VR-01 | MUST test supported software versions, installation, activation, features, errors, and upgrades as relevant. |
| VR-02 | MUST check your own code against applicable WordPress Coding Standards (WPCS). Explain justified exclusions. Use PHPCompatibilityWP or similar checks and runtime tests when needed. |
| VR-03 | MUST test important actions that should succeed and those that should fail. Include requests without permission, bad input, repeated actions, and important failure cases when relevant. |
| VR-04 | MUST test accessibility and speed using the AX and PF rules. Test relevant search behavior under DS. |
| VR-05 | MUST check the plugin package. Include libraries and assets needed to run it. Leave out secrets and files used only during development. |
| VR-06 | SHOULD use WordPress Plugin Check for relevant public and private plugins. Follow WordPress.org rules when you publish there. Automated checks do not replace manual review. |
| VR-07 | MUST record the release version, changes, supported settings, test results, known problems, and how to upgrade or recover. Test the exact package you plan to publish. |
| VR-08 | MUST NOT release with open bugs that break core features, put data or access rights at risk, or block key supported tasks. This framework cannot waive applicable legal or contract duties. |
| VR-09 | SHOULD automate repeated code checks, library checks, tests, and package checks when useful. No specific CI tool or branch style is required. |
| VR-10 | MUST check relevant features after the plugin goes live. Provide a way to maintain the plugin and release security updates. |

## Record your release checks

For each rule or group of rules that applies, record:

- The rule ID or group.
- What you tested and which versions or settings you used.
- Result: PASS, FAIL, NOT APPLICABLE, or NOT VERIFIED.
- Evidence, such as test output, inspection results, measurements, or confirmation from the site owner.
- Any limits, reasons, who is responsible, and what needs to change.

PASS requires evidence. Do not release if a mandatory rule that applies still has a FAIL or NOT VERIFIED result. If you do not follow a SHOULD rule, explain the reason and impact when it matters.

If real-user performance data is missing, record that fact and the lab results you have. Missing data is not a pass. Testing a plugin alone does not establish that the full site meets every standard.

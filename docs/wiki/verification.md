# Testing and Release (VR)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Test the exact package before release. Then check the deployed plugin on a live site. The two stages need different evidence.

| ID | Requirement |
|---|---|
| VR-01 | MUST test supported software versions, installation, activation, features, errors, and upgrades as relevant. |
| VR-02 | MUST check your own code against applicable WordPress Coding Standards (WPCS). Explain justified exclusions. Use PHPCompatibilityWP or similar checks and runtime tests when needed. |
| VR-03 | MUST test important actions that should succeed and those that should fail. Include requests without permission, bad input, repeated actions, and important failure cases when relevant. |
| VR-04 | MUST review the integration results for applicable AX, PF, and DS rules before release, using their existing evidence. Confirm key tasks work together on a representative site. This is a sign-off, not a second set of identical tests. |
| VR-05 | MUST check the plugin package. Include libraries and assets needed to run it. Leave out secrets and files used only during development. Review bundled licenses and the inventory from SE-11. |
| VR-06 | SHOULD use WordPress Plugin Check for relevant public and private plugins. When distributing on WordPress.org, MUST follow its applicable rules. Automated checks do not replace manual review. |
| VR-07 | MUST record the release version, changes, supported settings, test results, known problems, and how to upgrade or recover. Test the exact package you plan to publish. |
| VR-08 | MUST NOT release with open bugs that break core features, put data or access rights at risk, or block key supported tasks. This framework cannot waive applicable legal or contract duties. |
| VR-09 | SHOULD automate repeated code checks, library checks, tests, and package checks when useful. No specific CI tool or branch style is required. |
| VR-10 | Before release, MUST record a live verification plan and a way to issue fixes and security updates. Name who checks, when, and what to do if a check fails. After release or deployment, MUST check relevant features under that plan and record results. |

## Useful test tools

- Use WPCS with PHP_CodeSniffer to check PHP code. Use WordPress JavaScript lint rules through [WordPress scripts](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-scripts/) or other suitable checks if you ship JavaScript.
- [Plugin Check](https://wordpress.org/plugins/plugin-check/) can flag common plugin mistakes. Use PHP compatibility checks when relevant.
- Automated tests can check protected REST routes, denied requests, missing nonces, cached results across users, and scheduled tasks. Run integration tests with a real WordPress installation. Capture plugin errors and lifecycle warnings with debug settings in a test environment.
- Static checks may find missing permission checks, but cannot prove that a permission check grants the right access. Use runtime and manual tests too.

## Record your release checks

For each rule or group of rules that applies, record:

- The rule ID or group.
- What you tested and which versions or settings you used.
- Result: PASS, FAIL, NOT APPLICABLE, or NOT VERIFIED.
- Evidence, such as test output, inspection results, measurements, or confirmation from the site owner.
- Any limits, reasons, who is responsible, and what needs to change.

PASS requires evidence. Record a reason for every NOT APPLICABLE result. If a SHOULD or SHOULD NOT rule is not followed, explain the reason and effect. A rule may contain both mandatory and recommended parts. Check each part and use the mandatory results for the release decision.

## Before release

- All applicable mandatory pre-release clauses need to pass. A FAIL or NOT VERIFIED result for one of these blocks release.
- Use a representative WordPress installation. Staging can stand in for production during this stage. Test the exact package you plan to distribute.
- DS-07 checks public page behavior under the intended configuration. Keep staging protected from public indexing. Check the rules intended for production without making staging public.
- PF-07 and PF-08 use repeatable lab measurements and interaction tests when field data is missing. Do not label these as real-user measurements.
- VR-10 needs a written live check plan and a way to issue fixes before release. Record planned checks, responsible person, when they are due, and how to respond to failure.

## After release or deployment

Complete the live checks in VR-10. Record a separate result and evidence. Do not mark the live checks PASS before they happen. A planned, not-yet-due live check does not block the initial release if its pre-release plan passes. Once it is due, a missing or failed result remains open. Act on failures based on their impact; stop rollout, disable the affected feature, recover, or issue a fix when needed.

Check the public search behavior from DS-07 using the actual site when it is available. Review real-user speed data under PF-08 when there is enough data. Record limits and follow up. A missing field metric remains unmeasured; a passing lab test does not prove good field results.

For public plugins without access to customer sites, the developer checks a reference installation of the published package and provides site-level instructions. The site owner checks the actual deployment. Neither claims evidence from a site they did not test.

A shared test or record can support multiple controls. Record its reference under each relevant ID; do not repeat the work just to create separate records. VR-04 checks how the existing results fit together. Testing a plugin alone does not prove the full site meets every standard.

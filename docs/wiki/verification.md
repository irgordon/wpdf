# Verification and release (VR)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

| ID | Requirement |
|---|---|
| VR-01 | MUST validate supported runtime versions, installation, activation, feature behavior, errors, and upgrade paths as applicable. |
| VR-02 | MUST check owned code against applicable WPCS rules. Document justified exclusions. Use PHPCompatibilityWP or equivalent compatibility checks and runtime tests where relevant. |
| VR-03 | MUST test critical positive and negative operations, including unauthorized requests, invalid inputs, repeated operations, and important failure paths where applicable. |
| VR-04 | MUST test accessibility and performance as defined by AX and PF. Test applicable discovery behavior under DS. |
| VR-05 | MUST check plugin packaging; include required production dependencies and assets, exclude secrets and unnecessary development artifacts. |
| VR-06 | SHOULD use WordPress Plugin Check for relevant public and private plugins; apply relevant WordPress.org requirements when distributing there. Automated checks are not substitutes for manual assessment. |
| VR-07 | MUST record the release version, changes, supported configuration, validation results, known problems, and upgrade/recovery guidance. Verify the exact distributed package. |
| VR-08 | MUST NOT release with unresolved bugs that prevent intended core functionality, compromise data or authorization, or deny access to critical supported workflows. Unmet applicable legal or contractual obligations cannot be waived by this framework. |
| VR-09 | SHOULD automate repeatable lint, dependency, test, and packaging checks when appropriate. No specific CI vendor or branching methodology is mandated. |
| VR-10 | MUST verify relevant functionality after deployment and provide a appropriate maintenance and security update process. |

### Release acceptance record

For each applicable control or group of controls, record:

- Control ID or group.
- Scope and supported environments.
- Result: PASS, FAIL, NOT APPLICABLE, or NOT VERIFIED.
- Evidence: test output, inspection result, measurement, or confirmation from the site operator.
- Any limitation, rationale, owner, and action to fix the problem.

PASS requires evidence. A release is not eligible if a mandatory applicable control remains FAIL or NOT VERIFIED. For SHOULD controls, document material deviations and their impact. A performance measurement unavailable in field data is not a lab test pass; record the field limitation and available evidence. A plugin-only assessment cannot establish site-wide conformance.

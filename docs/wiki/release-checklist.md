# Release Checklist

[Home](../../README.md) · [Testing and Release](verification.md)

Use this checklist for the features your plugin actually provides. Record the version, supported environments, and evidence. Mark a non-applicable item with a reason; do not treat an untested item as passed.

| Result | Meaning |
| --- | --- |
| PASS | Checked and satisfied |
| FAIL | Checked and did not meet the requirement |
| NOT APPLICABLE | The requirement does not apply |
| NOT VERIFIED | The evidence is missing |

- [ ] Plugin installs, activates, updates, and deactivates in supported environments.
- [ ] Core features work, including relevant error and repeated-submission cases.
- [ ] Code meets applicable WordPress coding standards.
- [ ] Unauthorized requests and invalid input are rejected.
- [ ] Dependencies and data handling are reviewed.
- [ ] Interface works with keyboard, screen reader, mobile view, and zoom when applicable.
- [ ] Performance is measured on representative pages and operations.
- [ ] Public indexing, links, and metadata behave as intended.
- [ ] Data migrations and recovery are tested, where applicable.
- [ ] Privacy and transaction controls are checked, where applicable.
- [ ] Release package contains required files and no secrets or unnecessary development files.
- [ ] Exact package is tested; version, known limits, and upgrade instructions are documented.
- [ ] Applicable mandatory controls pass; material deviations from recommended controls are documented.

Do not claim site-wide WCAG conformance, legal compliance, or search ranking guarantees based on this checklist alone.

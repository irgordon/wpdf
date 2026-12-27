# Release Checklist

[Home](../../README.md) · [Testing and Release](verification.md)

Use this checklist for the features your plugin provides. Record the version, supported software, and test results. If an item does not apply, write down why. Untested items do not pass.

| Result | Meaning |
| --- | --- |
| PASS | Checked and satisfied |
| FAIL | Checked and did not meet the requirement |
| NOT APPLICABLE | The requirement does not apply |
| NOT VERIFIED | The evidence is missing |

- [ ] Plugin installs, activates, updates, and deactivates in supported environments.
- [ ] Core features work. Errors and repeated submissions are handled where relevant.
- [ ] Code meets applicable WordPress coding standards.
- [ ] Requests without permission and bad input are rejected.
- [ ] Dependencies and data handling are reviewed.
- [ ] Interface works with keyboard, screen reader, mobile view, and zoom when applicable.
- [ ] Speed is measured on typical pages and tasks.
- [ ] Search indexing, public links, and page details work as intended.
- [ ] Data upgrades and recovery are tested where relevant.
- [ ] Privacy and transaction controls are checked, where applicable.
- [ ] Release package contains required files and no secrets or unnecessary development files.
- [ ] Exact package is tested; version, known limits, and upgrade instructions are documented.
- [ ] All required rules that apply pass. Major differences from recommended rules are documented.

This checklist alone cannot prove site-wide WCAG conformance or legal compliance. It cannot guarantee search rankings.

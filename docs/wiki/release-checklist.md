# Release Checklist

[Home](../../README.md) · [Testing and Release](verification.md) · [88-Control Assessment](88-control-checklist.md)

Use this short checklist to plan a release. Record detailed results in the [88-control assessment](88-control-checklist.md). If an item does not apply, write down why. Untested items do not pass.

| Result | Meaning |
| --- | --- |
| PASS | Checked and satisfied |
| FAIL | Checked and did not meet the requirement |
| NOT APPLICABLE | The requirement does not apply |
| NOT VERIFIED | The evidence is missing |

## Before release

- [ ] Plugin installs, activates, updates, and deactivates in supported environments.
- [ ] Core features work. Errors and repeated submissions are handled where relevant.
- [ ] Code meets applicable WordPress coding standards.
- [ ] Requests without permission and bad input are rejected.
- [ ] Dependencies and data handling are reviewed.
- [ ] Interface works with keyboard, screen reader, mobile view, and zoom when applicable.
- [ ] Speed is measured on typical pages and tasks.
- [ ] Search behavior, public links, and page details work as intended on a representative site. Staging is not publicly indexed.
- [ ] Data upgrades and recovery are tested where relevant.
- [ ] Privacy and transaction controls are checked, where applicable.
- [ ] Release package contains required files and no secrets or unnecessary development files.
- [ ] Exact package is tested; version, known limits, and upgrade instructions are documented.
- [ ] All applicable pre-release mandatory clauses pass. Important differences from recommended rules are documented.
- [ ] VR-10 live verification plan is recorded, with an owner, due date or trigger, and response to failure.

## After release or deployment

- [ ] Check the released package on a live or reference installation. Record separate live results under VR-10.
- [ ] Check intended public search behavior on the deployed site where applicable.
- [ ] Review available real-user speed data; record missing field data and follow up.
- [ ] Respond to any failures and record the owner, next action, and status.

This checklist alone cannot prove site-wide WCAG conformance or legal compliance. It cannot guarantee search rankings.

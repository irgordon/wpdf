# WPDF v1.0.1 — 88-Control Assessment

[Home](../../README.md) · [How to Use WPDF](getting-started.md) · [Testing and Release](verification.md) · [Common Edge Cases](common-edge-cases.md)

**Edition:** 2026  
**License:** BSD-3-Clause

Copy this checklist for each release. The requirements below match the ten development guide pages. The method tags are suggestions, not added rules.

## Release details

- Plugin and version:
- Package identifier or checksum:
- Reviewer and date:
- Supported WordPress and PHP versions:
- Test environment:
- Features and data handled:
- Distribution channel and intended market:
- Starting profile (1 Utility / 2 Public or interactive / 3 Commercial or sensitive):
- Other applicable duties:

## How to use this checklist

1. Decide which clauses of each rule apply. Use the [starting profiles](getting-started.md#choose-a-starting-profile) to focus your work; they do not waive any rule.
2. Check each mandatory and recommended clause. Record scope, result, and evidence. If a whole rule does not apply, explain why. For mixed rules, record each applicable clause's result and any justified difference from a SHOULD rule.
3. Reuse evidence across related controls when it covers them. For a whole row, mark FAIL if any applicable clause fails, NOT VERIFIED if none fails but some lack evidence, and PASS only if all applicable clauses pass. Mark NOT APPLICABLE only when no clause applies.
4. For mixed rules, list the separate mandatory and recommended clause results in the notes. A failed or untested recommended clause alone does not block release; explain the difference and impact. All applicable mandatory pre-release clauses still need PASS evidence.
5. Before release, all applicable mandatory pre-release clauses need evidence and a passing result. Record the VR-10 live-check plan separately from the live-check result. After release, complete the live checks and act on failures.

| Result | Meaning |
|---|---|
| PASS | Evidence shows that the rule or clause is met. |
| FAIL | Evidence shows that the rule or clause is not met. |
| NOT APPLICABLE | The rule or clause does not apply; record why. |
| NOT VERIFIED | Evidence is missing or incomplete. |

**Suggested methods:** A = automated code or test check locally or in CI; R = runtime test or inspection on a running site; M = manual review. A tool that finds a missing permission callback cannot prove the callback grants the right permissions. Use negative tests and manual review too.

All rows start as NOT VERIFIED. All rows are pre-release checks except the separate live-check portion of VR-10. DS-07 and PF-08 use representative site and lab evidence before release; live search and field results are checked later under VR-10. Keep field data separate from lab data.

## Controls

### WordPress Platform (WP) (10 controls)

[Source](platform.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| WP-01 | MUST use documented WordPress APIs and hooks. MUST NOT change WordPress core or files owned by other plugins or themes. | M, A | NOT VERIFIED |  |
| WP-02 | MUST include a valid plugin header with a unique name, version, description, and minimum WordPress and PHP versions. Include license and dependency details when they apply. For plugins sold or shared outside WordPress.org, SHOULD use the Update URI header where supported. | M, A | NOT VERIFIED |  |
| WP-03 | MUST use unique prefixes or namespaces to avoid conflicts. Apply them to functions, classes, settings, hooks, asset handles, routes, scheduled jobs, and database resources as needed. Address conflicts from bundled libraries under SE-11. | A, M | NOT VERIFIED |  |
| WP-04 | MUST check required versions and dependencies before using them. Avoid fatal errors from missing or unsupported components where possible. Document any limits. | R, M | NOT VERIFIED |  |
| WP-05 | SHOULD keep file and code layout simple by avoiding unused layers, empty wrappers, and tools that add work without a clear benefit. Classes, autoloading, containers, and build tools are optional. | M | NOT VERIFIED |  |
| WP-06 | MUST load code at the right stage of WordPress startup or operation. Use the right hooks. Handle supported web, command-line, scheduled, and update contexts without assuming a browser or admin screen is present. MUST NOT rely on undocumented behavior when a public API is available. | A, R, M | NOT VERIFIED |  |
| WP-07 | MUST follow relevant WordPress PHP, HTML, CSS, and JavaScript coding conventions in your own code. Use platform APIs as defined in WP-01 and WP-06. Do not rewrite third-party code just to match your formatting. Security and accessibility outcomes are assessed under SE and AX. | A, M | NOT VERIFIED |  |
| WP-08 | SHOULD use WordPress APIs for settings, users, content, metadata, media, HTTP, REST, scheduled work, caching, and privacy when they meet the need. | M | NOT VERIFIED |  |
| WP-09 | MUST state which environments you support. PHP 8.3 or newer is the recommended starting point for new plugins in this edition. Test newer supported PHP versions with your chosen WordPress versions. State the limits of any older version support. | A, R, M | NOT VERIFIED |  |
| WP-10 | MUST work with the active theme and other site features within your stated support limits. MUST NOT take over unrelated site behavior without notice. | R, M | NOT VERIFIED |  |

### Functionality and Usability (FU) (8 controls)

[Source](functionality.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| FU-01 | MUST define and implement what each feature does. State what goes in, what comes out, what success looks like, and what can go wrong. | M, R | NOT VERIFIED |  |
| FU-02 | MUST give users clear, accessible feedback when work starts, succeeds, fails, or returns nothing. Do not report success if the action failed. | R, M | NOT VERIFIED |  |
| FU-03 | MUST prevent accidental repeat actions and data loss during repeat submissions or important operations. Let users confirm, correct, or recover when needed. | A, R | NOT VERIFIED |  |
| FU-04 | MUST work as expected across supported desktop and mobile devices. Include keyboard and touch use. | R, M | NOT VERIFIED |  |
| FU-05 | SHOULD use familiar WordPress admin patterns and built-in browser controls when they meet the need. This helps users work with the platform. It does not set a visual style. | M, R | NOT VERIFIED |  |
| FU-06 | MUST provide safe defaults and explain what settings do when their effects are not clear. SHOULD limit settings to those that help users complete or manage the feature. | R, M | NOT VERIFIED |  |
| FU-07 | MUST make text that users see translatable through WordPress APIs. Use the correct text domain, including script translations when needed. Format dates and values for the user's language and region. Load translations at the right time and check right-to-left layouts where relevant. | A, R, M | NOT VERIFIED |  |
| FU-08 | MUST define and check allowed changes in state when their order affects data, access, or user results. For example, an unpaid order cannot be marked as paid without proof. | A, R | NOT VERIFIED |  |

### Accessibility (AX) (8 controls)

[Source](accessibility.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| AX-01 | MUST use HTML that describes its purpose. Give controls accessible names. Use clear headings, labels, and status messages that screen readers can announce. | A, R, M | NOT VERIFIED |  |
| AX-02 | MUST support keyboard use, visible focus, and a logical order when tabbing through controls. Manage focus and avoid trapping the keyboard. | R, M | NOT VERIFIED |  |
| AX-03 | MUST meet relevant WCAG rules for contrast, text resizing, reflow, and control size. Do not use color alone to convey meaning. | A, R, M | NOT VERIFIED |  |
| AX-04 | MUST provide useful text alternatives and support accessible media and sign-in features when they apply. | R, M | NOT VERIFIED |  |
| AX-05 | MUST give forms clear instructions and accessible error messages. Let users review or correct important submissions as required. | R, M | NOT VERIFIED |  |
| AX-06 | MUST check relevant WCAG rules with automated tools and manual tests. Test key tasks with a keyboard, screen reader, and different screen sizes. | A, R, M | NOT VERIFIED |  |
| AX-07 | SHOULD help people create accessible content when the plugin includes content editing tools. | R, M | NOT VERIFIED |  |
| AX-08 | MUST NOT claim full WCAG conformance based on an automated score alone. Record what was tested, the limits, and any open problems. | M | NOT VERIFIED |  |

### Performance (PF) (8 controls)

[Source](performance.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| PF-01 | MUST register and queue scripts and styles through WordPress APIs. Only load assets for a feature when the page needs them. | A, R | NOT VERIFIED |  |
| PF-02 | MUST avoid needless database queries, queries with no result limit, large options loaded on every request, and repeated costly work. Avoid loading options automatically when the site does not need them on most requests. Refresh rewrite rules only when needed. | A, R | NOT VERIFIED |  |
| PF-03 | MUST set limits on costly tasks, outside requests, imports, and background jobs. When needed, split large jobs into pages or batches, or run them in the background. | A, R, M | NOT VERIFIED |  |
| PF-04 | SHOULD cache data when tests show a benefit. When caching is used, MUST define when data expires or is cleared and keep each user's or site's private data separate. MUST NOT store or serve private results through a shared public cache. | A, R, M | NOT VERIFIED |  |
| PF-05 | MUST keep media responsive, layouts stable, and key content available. Set image dimensions and suitable load priorities. Do not delay loading important content without reason. | A, R | NOT VERIFIED |  |
| PF-06 | SHOULD keep libraries and assets small, avoid needless outside requests, and reuse assets WordPress provides when they fit. | A, M | NOT VERIFIED |  |
| PF-07 | MUST measure typical affected pages and tasks against a recorded starting point. Record changes in relevant measures, such as query count, PHP memory, server response time, and asset size. Investigate significant slowdowns against agreed limits and explain justified exceptions. | A, R, M | NOT VERIFIED |  |
| PF-08 | SHOULD target good Core Web Vitals for public pages: LCP of 2.5 seconds or less, INP of 200 milliseconds or less, and CLS of 0.1 or less. Use the 75th percentile of available real-user data for mobile and desktop. When field data is unavailable, SHOULD use lab tests and interaction checks for the release assessment. When field data is missing, MUST record that fact separately from lab results. | R, M | NOT VERIFIED |  |

### Security and Automated Abuse (SE) (13 controls)

[Source](security.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| SE-01 | MUST treat all outside input as untrusted. This includes requests, uploads, callbacks, webhooks, responses from other services, and AI output. Check types, ranges, formats, sizes, and allowed values. Clean accepted input as needed. | A, R, M | NOT VERIFIED |  |
| SE-02 | MUST escape output at the point it is displayed. Use the right method for HTML, attributes, URLs, JavaScript, or JSON sent to the browser. Only allow markup that is on an approved list. | A, R, M | NOT VERIFIED |  |
| SE-03 | MUST use WordPress sign-in and capability checks for protected actions. Check who owns the record, which site it belongs to, and whether the user may access that record when needed. Deny requests without permission. | A, R, M | NOT VERIFIED |  |
| SE-04 | MUST protect actions that change data from cross-site request forgery (CSRF) when they use login cookies. Use the right WordPress tools. A nonce helps check the request but does not prove identity, grant access, or stop replay. | A, R, M | NOT VERIFIED |  |
| SE-05 | MUST keep variable values separate from SQL statements through prepared queries or safe WordPress database helpers. Only allow approved table names, column names, and other variable SQL structure. | A, M, R | NOT VERIFIED |  |
| SE-06 | MUST set clear access rules for custom REST routes, AJAX handlers, and other exposed WordPress features. Review data exposed through core endpoints and abilities when used. Make public access deliberate. Check input and permissions and return only data each caller is allowed to receive. | A, R, M | NOT VERIFIED |  |
| SE-07 | MUST restrict uploads, file paths, sizes, file types, outside request destinations, redirects, and what code can run when these features apply. Use safe WordPress APIs and extra checks as needed. | A, R, M | NOT VERIFIED |  |
| SE-08 | MUST keep secrets out of repositories, public files, URLs, browser output (including interactive block state), and logs. MUST NOT run untrusted code or restore untrusted serialized objects in a way that can run code. | A, M, R | NOT VERIFIED |  |
| SE-09 | MUST guard costly or sensitive public actions, routes, and forms against abuse. Limit request size, tasks running at once, and work done. Avoid blocking real users or valid search crawlers without reason. | A, R, M | NOT VERIFIED |  |
| SE-10 | MUST verify the source and integrity of outside callbacks, including payment or service notices, using the provider's documented method. Check replay and freshness rules where supported. MUST NOT trust client claims alone. Use FU-03 for repeat-safe actions and TR-04 for financial effects. | A, R, M | NOT VERIFIED |  |
| SE-11 | MUST track and maintain the libraries needed to run the plugin. Review known flaws and fix serious ones that can be exploited before release. Lock dependency versions where a package manager is used. Check for bundled library conflicts in the shared WordPress runtime. Use suitable isolation or compatibility checks. | A, M, R | NOT VERIFIED |  |
| SE-12 | MUST keep sensitive data out of visible errors and logs. Give admins useful details for finding problems. Explain how people can report security issues. | M, R | NOT VERIFIED |  |
| SE-13 | MUST review AI-assisted changes using the same quality, security, license, and feature checks as other code. AI output or a scanner report alone is not proof that code works. | A, M, R | NOT VERIFIED |  |

### Data and Plugin Lifecycle (DL) (10 controls)

[Source](data-lifecycle.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| DL-01 | MUST state what data the plugin stores, who owns it, why it is needed, and how long it is kept. Use built-in storage APIs when they fit. Explain why custom tables are needed and how they will be used. | M | NOT VERIFIED |  |
| DL-02 | MUST keep data correct during actions and failures. When needed and supported, use unique data rules, controls for requests running at the same time, and database transactions. | A, R, M | NOT VERIFIED |  |
| DL-03 | MUST track versions of changes to database structure and saved content formats, including stored blocks where used. Preserve or migrate existing content. Make upgrades safe to retry, including supported unattended updates. Check each upgrade and explain how to recover if it fails. | A, R | NOT VERIFIED |  |
| DL-04 | MUST store points in time as true Unix timestamps or UTC dates and times. Use WordPress date tools to display them. Keep the right timezone and date-only values for calendar data when needed. Do not treat a timezone-adjusted current_time('timestamp') as a true Unix timestamp. | A, R | NOT VERIFIED |  |
| DL-05 | MUST keep activation predictable. Do not set up the same resources twice. Handle required plugins and libraries safely. | A, R | NOT VERIFIED |  |
| DL-06 | MUST stop or manage the plugin’s scheduled tasks when it is turned off. Do not silently delete business or user data. | A, R | NOT VERIFIED |  |
| DL-07 | MUST define data retention and uninstall behavior. Clear temporary data and safely remove unneeded plugin-only roles and permission grants. Preserve shared resources and honor allowed deletion and legal retention rules. Document cleanup that deletes data. | R, M | NOT VERIFIED |  |
| DL-08 | MUST use the right hook arguments and work limits for repeat tasks. Prevent duplicate runs and handle failures. Schedule events using true UTC timestamps. | A, R | NOT VERIFIED |  |
| DL-09 | MUST keep site data and access rights separate if you support Multisite. Handle network activation, new sites, updates, and removal within safe work limits. Restore the original site context after switching sites. If Multisite is not supported, state the limits. | A, R, M | NOT VERIFIED |  |
| DL-10 | MUST explain how to back up and restore plugin data, especially before changes that may delete it. | M, R | NOT VERIFIED |  |

### Privacy and Legal Duties (PR) (7 controls)

[Source](privacy.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| PR-01 | MUST list personal and sensitive data handled, its purpose, retention, recipients, and access roles. Collect only what is needed. Record the legal basis or consent where required. One data inventory may cover both this rule and DL-01. | M | NOT VERIFIED |  |
| PR-02 | MUST document data sent outside the site, analytics, tracking, or usage reports. Get permission or consent when policy, distribution rules, or law require it. | M, R | NOT VERIFIED |  |
| PR-03 | MUST support relevant privacy notices and requests to access, export, correct, or delete personal data. Use built-in WordPress privacy tools when appropriate. | R, M | NOT VERIFIED |  |
| PR-04 | MUST protect stored data and data in transit based on how sensitive it is. Avoid unnecessary personal details in backups. Use the logging safeguards in SE-12 for errors and logs. | A, R, M | NOT VERIFIED |  |
| PR-05 | MUST support accessible policy displays and proof of acceptance where the feature needs it. Site owners decide the policy text and which laws apply. | R, M | NOT VERIFIED |  |
| PR-06 | MUST support relevant contact preferences and opt-out tools when the plugin manages marketing messages. | R, M | NOT VERIFIED |  |
| PR-07 | MUST identify rules that apply to the plugin's intended use and target markets. Document duties and limits for site owners. Before production use, the site operator checks rules that apply to the actual location, industry, data, and features. Both parties remain responsible for their own legal duties. | M | NOT VERIFIED |  |

### Search and Discoverability (DS) (7 controls)

[Source](discoverability.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| DS-01 | MUST keep the right HTTP status codes, public links that search engines can follow, stable URLs, preferred page URLs (canonicals), and intended indexing rules. | A, R, M | NOT VERIFIED |  |
| DS-02 | MUST work with WordPress and existing SEO tools. MUST NOT create duplicate titles, canonical links, structured data, or competing sitemaps. | A, R, M | NOT VERIFIED |  |
| DS-03 | SHOULD help search engines understand relevant public pages with crawlable text, descriptive page titles, and a heading structure that reflects the content. Assess accessible HTML and media text under AX-01 and AX-04. | A, M | NOT VERIFIED |  |
| DS-04 | SHOULD support structured data when relevant. When structured data is provided, it MUST match real page content and MUST NOT invent ratings or business details. | A, R, M | NOT VERIFIED |  |
| DS-05 | MUST protect private information through access checks. The noindex rule and robots.txt file do not control access. | A, R, M | NOT VERIFIED |  |
| DS-06 | SHOULD help search engines find public pages through suitable sitemaps, feeds, and discovery details, including local business information when relevant. Assess canonical URLs under DS-01. | R, M | NOT VERIFIED |  |
| DS-07 | MUST test SEO behavior when the plugin adds or changes public content. Before release, test on a representative site, including staging if needed. Check live behavior under VR-10. MUST NOT claim that Lighthouse scores guarantee rankings or indexing. | A, R, M | NOT VERIFIED |  |

### Transaction Integrity (TR) (7 controls)

[Source](transactions.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| TR-01 | MUST calculate money using exact decimal values or whole numbers in the smallest currency unit, such as cents. State the currency and rounding rules. | A, R, M | NOT VERIFIED |  |
| TR-02 | MUST check prices, quantities, discounts, tax settings, and order state on the server. Reject changes without permission. | A, R | NOT VERIFIED |  |
| TR-03 | SHOULD use an established, validated payment service and limit direct contact with card data. When handling card verification codes for merchant payments, MUST NOT store them after payment authorization. | M, R | NOT VERIFIED |  |
| TR-04 | MUST match verified payment notices to the expected transaction reference, amount, currency, and status. Verify the notices under SE-10. Prevent double charges or repeated delivery of the same order, including during retries. | A, R | NOT VERIFIED |  |
| TR-05 | MUST keep traceable records of transactions, refunds, and changes. Support suitable exports and matching records with payment or accounting records. | A, R, M | NOT VERIFIED |  |
| TR-06 | MUST keep required financial records as stated by authorized retention policies and applicable rules. | M, R | NOT VERIFIED |  |
| TR-07 | MUST identify payment rules and merchant duties for the plugin's intended use and payment design before launch. Document the site operator's duties. The operator checks the actual payment setup and merchant obligations before accepting payments. A hosted checkout does not remove all PCI DSS responsibilities. | M | NOT VERIFIED |  |

### Testing and Release (VR) (10 controls)

[Source](verification.md)

| ID | Requirement | Method | Result | Evidence / notes |
|---|---|---|---|---|
| VR-01 | MUST test supported software versions, installation, activation, features, errors, and upgrades as relevant. | A, R | NOT VERIFIED |  |
| VR-02 | MUST check your own code against applicable WordPress Coding Standards (WPCS). Explain justified exclusions. Use PHPCompatibilityWP or similar checks and runtime tests when needed. | A, M | NOT VERIFIED |  |
| VR-03 | MUST test important actions that should succeed and those that should fail. Include requests without permission, bad input, repeated actions, and important failure cases when relevant. | A, R | NOT VERIFIED |  |
| VR-04 | MUST review the integration results for applicable AX, PF, and DS rules before release, using their existing evidence. Confirm key tasks work together on a representative site. This is a sign-off, not a second set of identical tests. | M, R | NOT VERIFIED |  |
| VR-05 | MUST check the plugin package. Include libraries and assets needed to run it. Leave out secrets and files used only during development. Review bundled licenses and the inventory from SE-11. | A, M, R | NOT VERIFIED |  |
| VR-06 | SHOULD use WordPress Plugin Check for relevant public and private plugins. When distributing on WordPress.org, MUST follow its applicable rules. Automated checks do not replace manual review. | A, M | NOT VERIFIED |  |
| VR-07 | MUST record the release version, changes, supported settings, test results, known problems, and how to upgrade or recover. Test the exact package you plan to publish. | M, R | NOT VERIFIED |  |
| VR-08 | MUST NOT release with open bugs that break core features, put data or access rights at risk, or block key supported tasks. This framework cannot waive applicable legal or contract duties. | M, R | NOT VERIFIED |  |
| VR-09 | SHOULD automate repeated code checks, library checks, tests, and package checks when useful. No specific CI tool or branch style is required. | A, M | NOT VERIFIED |  |
| VR-10 | Before release, MUST record a live verification plan and a way to issue fixes and security updates. Name who checks, when, and what to do if a check fails. After release or deployment, MUST check relevant features under that plan and record results. | M, R | Pre: NOT VERIFIED; Live: NOT VERIFIED |  |

## Pre-release decision

- [ ] All 88 IDs have been reviewed for scope.
- [ ] Each NOT APPLICABLE result has a reason.
- [ ] All applicable mandatory pre-release clauses pass.
- [ ] Differences from SHOULD or SHOULD NOT rules have a reason and effect.
- [ ] The exact release package was tested.
- [ ] Required legal, payment, and distribution duties within scope are addressed.
- [ ] VR-10 live verification plan passes.

| Item | Result or value |
|---|---|
| Applicable mandatory pre-release failures | |
| Applicable mandatory pre-release checks still NOT VERIFIED | |
| Recommended differences and their reasons | |
| Decision (READY / BLOCKED) | NOT VERIFIED |
| Reviewer and date | |

## VR-10 live verification record

This is the second part of VR-10, not an extra control. The plan is due before release; live evidence is due after release or deployment at the agreed time.

| Item | Plan / evidence |
|---|---|
| Responsible person or site owner | |
| Deployment date and due date or trigger | |
| Site or reference installation | |
| Key workflows and checks | |
| Search behavior checks (DS-07) if applicable | |
| Field performance data (PF-08) if available | |
| Missing field data and follow-up | |
| Action if a check fails | |
| Pre-release plan result | NOT VERIFIED |
| Live verification result | NOT VERIFIED |
| Reviewer and date | |

A future, not-yet-due live check is NOT VERIFIED, not PASS. It does not block the initial release after the pre-release plan passes. After the due date, missing or failed checks remain open and need action. When a plugin author cannot access customer sites, check the published package on a reference site and provide instructions for the operator to check the actual deployment.

A lab measurement does not count as field data. A tool score does not certify legal compliance, full website accessibility, or search rankings.

[Official references](references.md)

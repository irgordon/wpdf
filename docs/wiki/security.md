# Security and Automated Abuse (SE)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Public WordPress sites receive automated login attempts, probes, false form submissions, and other abuse. AI can make these attacks faster or easier to adapt. Basic safeguards still matter. Build them into normal development without adding a separate security system to every plugin.

| ID | Requirement |
|---|---|
| SE-01 | MUST treat all outside input as untrusted. This includes requests, uploads, callbacks, webhooks, responses from other services, and AI output. Check types, ranges, formats, sizes, and allowed values. Clean accepted input as needed. |
| SE-02 | MUST escape output at the point it is displayed. Use the right method for HTML, attributes, URLs, JavaScript, or JSON sent to the browser. Only allow markup that is on an approved list. |
| SE-03 | MUST use WordPress sign-in and capability checks for protected actions. Check who owns the record, which site it belongs to, and whether the user may access that record when needed. Deny requests without permission. |
| SE-04 | MUST protect actions that change data from cross-site request forgery (CSRF) when they use login cookies. Use the right WordPress tools. A nonce helps check the request but does not prove identity, grant access, or stop replay. |
| SE-05 | MUST keep variable values separate from SQL statements through prepared queries or safe WordPress database helpers. Only allow approved table names, column names, and other variable SQL structure. |
| SE-06 | MUST set clear access rules for custom REST routes, AJAX handlers, and other exposed WordPress features. Review data exposed through core endpoints and abilities when used. Make public access deliberate. Check input and permissions and return only data each caller is allowed to receive. |
| SE-07 | MUST restrict uploads, file paths, sizes, file types, outside request destinations, redirects, and what code can run when these features apply. Use safe WordPress APIs and extra checks as needed. |
| SE-08 | MUST keep secrets out of repositories, public files, URLs, browser output (including interactive block state), and logs. MUST NOT run untrusted code or restore untrusted serialized objects in a way that can run code. |
| SE-09 | MUST guard costly or sensitive public actions, routes, and forms against abuse. Limit request size, tasks running at once, and work done. Avoid blocking real users or valid search crawlers without reason. |
| SE-10 | MUST verify the source and integrity of outside callbacks, including payment or service notices, using the provider's documented method. Check replay and freshness rules where supported. MUST NOT trust client claims alone. Use FU-03 for repeat-safe actions and TR-04 for financial effects. |
| SE-11 | MUST track and maintain the libraries needed to run the plugin. Review known flaws and fix serious ones that can be exploited before release. Lock dependency versions where a package manager is used. Check for bundled library conflicts in the shared WordPress runtime. Use suitable isolation or compatibility checks. |
| SE-12 | MUST keep sensitive data out of visible errors and logs. Give admins useful details for finding problems. Explain how people can report security issues. |
| SE-13 | MUST review AI-assisted changes using the same quality, security, license, and feature checks as other code. AI output or a scanner report alone is not proof that code works. |

## Site owner responsibilities

The site owner should use HTTPS, supported software, backups, and regular security updates. Give users only the permissions they need. Protect admin accounts with strong sign-in security, including multifactor authentication (MFA) through a trusted tool.

Set reasonable limits on login and form requests at the hosting or network edge. Watch for unusual behavior. Restrict unused sign-in methods only after checking that the site's features still work. Any bot challenge should be accessible and fit the risk.

Hiding a login URL, blocking user-agent strings, or using robots.txt does not create an access barrier. A general plugin does not need to build its own web application firewall, login system, or traffic filter.

## AI features

If the plugin uses an AI service, check what data is sent, how output is checked, and what actions the service can affect. Never allow generated text to grant access, run arbitrary code, or bypass WordPress permission checks.

## Libraries and updates

Keep a record of bundled libraries, versions, sources, and licenses. Follow the WordPress.org distribution rules if publishing there. Check libraries from Composer, npm, or other sources for known flaws and conflicts. A software bill of materials (SBOM) is a list of software parts. A machine-readable SBOM can help when needed. A SECURITY.md file is one way to explain how to report security issues. Neither specific file is required for every plugin.

Use a provider's documented callback verification scheme. A signature, timestamp, or message ID may be part of the scheme. A source address alone does not prove a callback is genuine. A verified message can still arrive twice; the action itself needs repeat-safe behavior.

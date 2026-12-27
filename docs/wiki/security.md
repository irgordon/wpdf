# Security and automated abuse resilience (SE)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Assume public-facing WordPress installations will receive automated login attempts, enumeration, malicious submissions, vulnerability probes, and misuse of computing resources. AI can increase the scale and adaptability of such activity; the underlying trust boundaries remain the same. Security is integrated into normal engineering rather than implemented as a separate enterprise platform.

| ID | Requirement |
|---|---|
| SE-01 | MUST treat all external inputs as untrusted, including request data, uploads, callbacks, webhooks, third-party responses, and AI-generated content. Validate types, ranges, formats, sizes, and permitted values; sanitize accepted values as appropriate. |
| SE-02 | MUST escape outputs at the point of rendering according to context, including HTML, attributes, URLs, and JavaScript; permit markup only through an appropriate allowlist. |
| SE-03 | MUST use WordPress authentication and capability checks for privileged operations; verify record ownership, site scope, and object-level authorization where relevant. Deny unauthorized requests. |
| SE-04 | MUST protect cookie-authenticated state-changing requests from CSRF using applicable WordPress mechanisms. Nonces supplement authorization; they do not establish identity, grant permissions, or prevent replay. |
| SE-05 | MUST use parameterized database operations for variable SQL data, appropriate WordPress helpers, and allowlisted dynamic SQL structure. |
| SE-06 | MUST authorize REST routes and privileged AJAX handlers explicitly. Public routes must be intentionally public, validate requests, and disclose only intended data. Use authentication methods appropriate to the caller. |
| SE-07 | MUST restrict uploads, file paths, file sizes, types, outbound destinations, redirects, and execution boundaries as relevant; use platform-safe APIs and additional restrictions where needed. |
| SE-08 | MUST protect secrets from repositories, public files, URLs, browser output, and logs. Never execute untrusted code or deserialize untrusted objects into executable behavior. |
| SE-09 | MUST provide appropriate abuse safeguards for expensive or sensitive public endpoints, forms, and actions. Bound request size, concurrency, and work; avoid controls that unnecessarily block legitimate users or search crawlers. |
| SE-10 | MUST validate external callbacks and payment/service notifications according to the provider contract, prevent duplicate important processing, and treat client claims as untrusted. |
| SE-11 | MUST inventory and maintain runtime dependencies; review vulnerabilities and fix serious vulnerabilities that can be exploited before release. Use locked dependencies where dependency management applies. |
| SE-12 | MUST protect sensitive errors and logs, expose useful administrative diagnostics, and document how security issues can be reported. |
| SE-13 | MUST review AI-assisted code and changes using the same quality, security, license, and functional checks as other contributions. AI-generated code or scanner output does not constitute independent evidence of correctness. |

### Operator responsibilities

The deployed site should use HTTPS, supported software, appropriate accounts and least privilege, strongly protected administrator authentication (including MFA through a reputable integration), backups, sensible login/form rate limits at the hosting or edge layer, monitoring, and timely patching. Protect or restrict unused authentication surfaces only after verifying integration compatibility. Bot challenges must be appropriate and accessible. Do not treat hidden login URLs, indiscriminate user-agent blocking, or robots.txt as security boundaries. Application plugins need not implement their own WAF, authentication system, or global traffic filtering.

If the application incorporates AI services, separately assess its data disclosure, output validation, and permission boundaries. Never allow generated content to directly authorize privileged actions, execute arbitrary code, or bypass WordPress permission checks.

# Discovery and web interoperability (DS)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Applies to public content and public-facing interfaces. Private, administrative, restricted, or sensitive content must not be made discoverable by default.

| ID | Requirement |
|---|---|
| DS-01 | MUST preserve correct status codes, crawlable public links, stable URLs, canonical URLs, and intended indexing directives. |
| DS-02 | MUST integrate with WordPress and existing SEO tooling without creating duplicate titles, canonicals, structured data, or competing sitemap implementations. |
| DS-03 | SHOULD make relevant public content accessible in semantic HTML (markup that describes the content), with descriptive headings, page titles, and useful media alternatives. |
| DS-04 | SHOULD support accurate, relevant structured data when applicable; markup must correspond to actual content and must not invent ratings or business information. |
| DS-05 | MUST keep private information protected by access control; noindex and robots.txt are not access controls. |
| DS-06 | SHOULD support discovery through appropriate metadata, canonical URLs, sitemaps, and local-business metadata where relevant. |
| DS-07 | MUST test relevant SEO behavior on the deployed site when the plugin produces or changes public content. Avoid claiming that Lighthouse scores guarantee rankings or indexing. |

Business profiles, content quality, site-wide metadata, search-console registration, and search visibility are operational responsibilities unless expressly within plugin scope.

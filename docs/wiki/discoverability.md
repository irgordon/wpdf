# Search and Discoverability (DS)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Help search engines find and understand intended public pages. SEO means search engine optimization. Do not expose private, admin, restricted, or sensitive content by default.

| ID | Requirement |
|---|---|
| DS-01 | MUST keep the right HTTP status codes, public links that search engines can follow, stable URLs, preferred page URLs (canonicals), and intended indexing rules. |
| DS-02 | MUST work with WordPress and existing SEO tools. MUST NOT create duplicate titles, canonical links, structured data, or competing sitemaps. |
| DS-03 | SHOULD help search engines understand relevant public pages with crawlable text, descriptive page titles, and a heading structure that reflects the content. Assess accessible HTML and media text under AX-01 and AX-04. |
| DS-04 | SHOULD support structured data when relevant. When structured data is provided, it MUST match real page content and MUST NOT invent ratings or business details. |
| DS-05 | MUST protect private information through access checks. The noindex rule and robots.txt file do not control access. |
| DS-06 | SHOULD help search engines find public pages through suitable sitemaps, feeds, and discovery details, including local business information when relevant. Assess canonical URLs under DS-01. |
| DS-07 | MUST test SEO behavior when the plugin adds or changes public content. Before release, test on a representative site, including staging if needed. Check live behavior under VR-10. MUST NOT claim that Lighthouse scores guarantee rankings or indexing. |

Site owners manage business profiles, content quality, site-wide page details, search console setup, and search visibility unless these are part of the plugin’s stated purpose.

# Search and Discoverability (DS)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Help search engines find and understand intended public pages. SEO means search engine optimization. Do not expose private, admin, restricted, or sensitive content by default.

| ID | Requirement |
|---|---|
| DS-01 | MUST keep the right HTTP status codes, public links that search engines can follow, stable URLs, preferred page URLs (canonicals), and intended indexing rules. |
| DS-02 | MUST work with WordPress and existing SEO tools. Do not create duplicate titles, canonical links, structured data, or competing sitemaps. |
| DS-03 | SHOULD use meaningful HTML for relevant public content. Include clear headings, page titles, and useful text alternatives for media. |
| DS-04 | SHOULD support accurate structured data when relevant. It must match real page content. Do not invent ratings or business details. |
| DS-05 | MUST protect private information through access checks. The noindex rule and robots.txt file do not control access. |
| DS-06 | SHOULD help search engines find public pages through appropriate page details, canonical URLs, sitemaps, and local business details where relevant. |
| DS-07 | MUST test SEO behavior on the live site when the plugin adds or changes public content. Do not claim that Lighthouse scores guarantee rankings or indexing. |

Site owners manage business profiles, content quality, site-wide page details, search console setup, and search visibility unless these are part of the plugin’s stated purpose.

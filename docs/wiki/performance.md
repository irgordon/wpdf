# Performance (PF)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Speed matters to users. A plugin should do only the work it needs and avoid slowing down other parts of the site. Core Web Vitals measure load speed (LCP), response to user actions (INP), and visual stability (CLS).

| ID | Requirement |
|---|---|
| PF-01 | MUST register and queue scripts and styles through WordPress APIs. Only load assets for a feature when the page needs them. |
| PF-02 | MUST avoid needless database queries, queries with no result limit, large options loaded on every request, and repeated costly work. Avoid loading options automatically when the site does not need them on most requests. Refresh rewrite rules only when needed. |
| PF-03 | MUST set limits on costly tasks, outside requests, imports, and background jobs. When needed, split large jobs into pages or batches, or run them in the background. |
| PF-04 | SHOULD cache data when tests show a benefit. When caching is used, MUST define when data expires or is cleared and keep each user's or site's private data separate. MUST NOT store or serve private results through a shared public cache. |
| PF-05 | MUST keep media responsive, layouts stable, and key content available. Set image dimensions and suitable load priorities. Do not delay loading important content without reason. |
| PF-06 | SHOULD keep libraries and assets small, avoid needless outside requests, and reuse assets WordPress provides when they fit. |
| PF-07 | MUST measure typical affected pages and tasks against a recorded starting point. Record changes in relevant measures, such as query count, PHP memory, server response time, and asset size. Investigate significant slowdowns against agreed limits and explain justified exceptions. |
| PF-08 | SHOULD target good Core Web Vitals for public pages: LCP of 2.5 seconds or less, INP of 200 milliseconds or less, and CLS of 0.1 or less. Use the 75th percentile of available real-user data for mobile and desktop. When field data is unavailable, SHOULD use lab tests and interaction checks for the release assessment. When field data is missing, MUST record that fact separately from lab results. |

## How to measure performance

Aim for a Lighthouse performance score of 90 or higher as a starting test target on typical public pages. Test mobile and desktop under repeatable conditions. Record the results you observe.

Use the 75th percentile for each field metric when enough real-user data exists. For a new release or a low-traffic site, record field results as unavailable. Test real tasks under repeatable lab conditions. A standard Lighthouse page-load score does not measure field INP. Capture representative interactions and report lab results as lab results. After release, review field data when available under VR-10.

For PF-07, record the version, environment, page or task, before and after measurement, and relevant limits. Choose indicators that fit the feature, such as query count, peak PHP memory, response time, asset bytes, and user interaction time. For a new plugin, compare the affected site with and without the feature where possible.

Review the accessibility, SEO, and best-practices findings. Fix items that apply. High scores alone do not prove that a site meets a standard. Set limits on assets, server work, and queries based on the feature and measured results. Do not break a feature or make it harder to use for a higher score.

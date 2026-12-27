# Performance (PF)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Speed matters to users. A plugin should do only the work it needs and avoid slowing down other parts of the site. Core Web Vitals measure load speed (LCP), response to user actions (INP), and visual stability (CLS).

| ID | Requirement |
|---|---|
| PF-01 | MUST register and queue scripts and styles through WordPress APIs. Only load assets for a feature when the page needs them. |
| PF-02 | MUST avoid needless database queries, queries with no result limit, large settings loaded on every request, and repeated costly work. |
| PF-03 | MUST set limits on costly tasks, outside requests, imports, and background jobs. When needed, split large jobs into pages or batches, or run them in the background. |
| PF-04 | SHOULD cache data when tests show a benefit. Define when cached data expires or must be cleared. Keep each user’s or site’s data separate. Never share private results in a public cache. |
| PF-05 | MUST keep media responsive, layouts stable, and key content available. Set image dimensions and suitable load priorities. Do not delay loading important content without reason. |
| PF-06 | SHOULD keep libraries and assets small. Avoid needless requests to outside services. Reuse assets WordPress provides when they fit. |
| PF-07 | MUST measure typical affected pages and tasks against a recorded starting point. Look into major slowdowns. Document any justified exceptions. |
| PF-08 | SHOULD target good Core Web Vitals for public pages: LCP of 2.5 seconds or less, INP of 200 milliseconds or less, and CLS of 0.1 or less. Use the 75th percentile of available real-user data for mobile and desktop. |

## How to measure performance

Aim for a Lighthouse performance score of 90 or higher as a starting test target on typical public pages. Test mobile and desktop under repeatable conditions. Record the results you observe.

The Core Web Vitals target should reflect at least 75% of real visits when there is enough data. If a site has too little traffic for real-user data, say so. Use lab tests and check user actions as well.

Review the accessibility, SEO, and best-practices findings. Fix items that apply. High scores alone do not prove that a site meets a standard. Set limits on assets, server work, and queries based on the feature and measured results. Do not break a feature or make it harder to use for a higher score.

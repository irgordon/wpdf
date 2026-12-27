# Performance and resource efficiency (PF)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

The plugin must contribute functionality without imposing unnecessary costs on unrelated requests, the server, or the browser.

| ID | Requirement |
|---|---|
| PF-01 | MUST register and enqueue assets through appropriate WordPress mechanisms and load scripts and styles for each feature only when needed. |
| PF-02 | MUST avoid unnecessary database queries, unlimited result sets, large settings loaded on every request, and repeated expensive work. |
| PF-03 | MUST bound expensive operations, external requests, imports, and background work. Use pagination, batching, or asynchronous processing when justified. |
| PF-04 | SHOULD use caching where measurements justify it. Define invalidation, expiration, and correct user/site scoping; never share private results through public caches. |
| PF-05 | MUST preserve responsive media, layout stability, and essential content. Use appropriate loading priorities and image dimensions; do not indiscriminately lazy-load critical content. |
| PF-06 | SHOULD minimize dependency and asset overhead, avoid unnecessary third-party requests, and use WordPress-provided assets when suitable. |
| PF-07 | MUST measure representative affected pages and operations against a documented baseline; investigate material regressions and document justified exceptions. |
| PF-08 | SHOULD target good Core Web Vitals for public pages: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 at the 75th percentile of available mobile and desktop field data. |

### Performance validation

A Lighthouse performance score of 90+ is a recommended initial lab target for representative public pages. Use repeatable conditions, distinguish mobile and desktop, and report observed scores rather than claiming every installation passes. Accessibility, SEO, and best-practice audits should have actionable findings resolved, but a perfect score is not itself proof of conformance. Low-traffic sites may lack sufficient field data; report that as unavailable and use lab tests and appropriate interaction checks. Performance budgets for assets, server processing, and queries must reflect how complex the feature is and the measured baseline rather than arbitrary universal limits. Avoid sacrificing correctness or accessibility to increase a score.

# Functional correctness and usability (FU)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

| ID | Requirement |
|---|---|
| FU-01 | MUST implement defined operations, inputs, outputs, expected results, and relevant failure conditions. |
| FU-02 | MUST provide actionable, accessible success, error, loading, and empty states where relevant. Do not silently report success when an operation fails. |
| FU-03 | MUST prevent accidental duplication or destructive side effects in repeated submissions and critical operations. Use confirmation, correction, or recovery as appropriate. |
| FU-04 | MUST maintain predictable behavior across supported mobile, desktop, keyboard, and touch workflows. |
| FU-05 | SHOULD use familiar WordPress administration patterns and native browser controls where they meet requirements. This is interoperability guidance, not a prescribed aesthetic. |
| FU-06 | MUST expose only settings needed for the functionality; safe defaults and understandable configuration must be provided. |
| FU-07 | MUST make user-facing text translatable with appropriate WordPress APIs, use formatting that respects the language and region, and avoid prematurely loading translations. |
| FU-08 | MUST define and validate meaningful changes between valid states for operations whose ordering affects data, access, or user outcomes. |

# Functionality and Usability (FU)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Start with what the user needs to do. The plugin should complete the task, show clear feedback, and handle mistakes without losing data.

| ID | Requirement |
|---|---|
| FU-01 | MUST define and implement what each feature does. State what goes in, what comes out, what success looks like, and what can go wrong. |
| FU-02 | MUST give users clear, accessible feedback when work starts, succeeds, fails, or returns nothing. Do not report success if the action failed. |
| FU-03 | MUST prevent accidental repeat actions and data loss during repeat submissions or important operations. Let users confirm, correct, or recover when needed. |
| FU-04 | MUST work as expected across supported desktop and mobile devices. Include keyboard and touch use. |
| FU-05 | SHOULD use familiar WordPress admin patterns and built-in browser controls when they meet the need. This helps users work with the platform. It does not set a visual style. |
| FU-06 | MUST provide safe defaults and explain what settings do when their effects are not clear. SHOULD limit settings to those that help users complete or manage the feature. |
| FU-07 | MUST make text that users see translatable through WordPress APIs. Use the correct text domain, including script translations when needed. Format dates and values for the user's language and region. Load translations at the right time and check right-to-left layouts where relevant. |
| FU-08 | MUST define and check allowed changes in state when their order affects data, access, or user results. For example, an unpaid order cannot be marked as paid without proof. |

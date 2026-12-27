# Data and Plugin Lifecycle (DL)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Think about how data is stored, used, changed, and removed. A plugin should preserve data during failures and updates.

| ID | Requirement |
|---|---|
| DL-01 | MUST state what data the plugin stores, who owns it, why it is needed, and how long it is kept. Use built-in storage APIs when they fit. Explain why custom tables are needed and how they will be used. |
| DL-02 | MUST keep data correct during actions and failures. When needed and supported, use unique data rules, controls for requests running at the same time, and database transactions. |
| DL-03 | MUST track versions of database structure changes. Make upgrades safe to retry. Check that each upgrade worked and explain how to recover if it fails. |
| DL-04 | MUST store points in time as true Unix timestamps or UTC dates and times. Use WordPress date tools to display them. Keep the right timezone and date-only values for calendar data when needed. Do not treat a timezone-adjusted current_time('timestamp') as a true Unix timestamp. |
| DL-05 | MUST keep activation predictable. Do not set up the same resources twice. Handle required plugins and libraries safely. |
| DL-06 | MUST stop or manage the plugin’s scheduled tasks when it is turned off. Do not silently delete business or user data. |
| DL-07 | MUST define what happens to data when the plugin is removed and how long it is kept. Clear temporary data. Honor allowed deletion and legal retention rules. Document any cleanup that deletes data. |
| DL-08 | MUST use the right hook arguments and work limits for repeat tasks. Prevent duplicate runs and handle failures. Schedule events using true UTC timestamps. |
| DL-09 | MUST keep each site’s data and access rights separate if you support WordPress Multisite. If not, state the limits. |
| DL-10 | MUST explain how to back up and restore plugin data, especially before changes that may delete it. |

# Data, persistence and lifecycle (DL)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

| ID | Requirement |
|---|---|
| DL-01 | MUST define stored data, ownership, intended use, and required lifetime. Use native storage APIs where suitable; custom tables require justified access patterns. |
| DL-02 | MUST maintain data integrity across operations and failures. Use appropriate unique constraints, controls for simultaneous requests, and database transactions when necessary and supported. |
| DL-03 | MUST version persistent schema changes and make migrations safe to retry. Verify migration outcomes and provide recovery guidance for failures. |
| DL-04 | MUST use true Unix timestamps or UTC-based stored datetimes where representing instants; use WordPress localization APIs for display. Preserve timezone and date-only semantics for calendar-based values when necessary. Do not treat timezone-adjusted current_time('timestamp') as a Unix timestamp. |
| DL-05 | MUST keep activation predictable, avoid duplicating initialization, and handle dependencies safely. |
| DL-06 | MUST stop or appropriately manage plugin-owned scheduled tasks at deactivation. Deactivation must not silently delete business or user data. |
| DL-07 | MUST define uninstall and retention behavior. Remove temporary resources and honor authorized deletion and legally required retention; destructive cleanup must be documented. |
| DL-08 | MUST handle recurring tasks with correct hook arguments, bounded work, duplicate prevention, and failure handling. Use real UTC timestamps for scheduling. |
| DL-09 | MUST isolate multisite data and permissions when multisite is supported; explicitly declare limitations otherwise. |
| DL-10 | MUST document backup and restoration implications for stored data, especially before destructive changes. |

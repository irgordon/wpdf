# Transaction Integrity (TR)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Use this section only when the plugin handles money, orders, bookings that create financial commitments, or transaction records.

| ID | Requirement |
|---|---|
| TR-01 | MUST calculate money using exact decimal values or whole numbers in the smallest currency unit, such as cents. State the currency and rounding rules. |
| TR-02 | MUST check prices, quantities, discounts, tax settings, and order state on the server. Reject changes without permission. |
| TR-03 | SHOULD use an established, validated payment service and limit direct contact with card data. Never store card verification codes after payment authorization. |
| TR-04 | MUST verify payment notices and match the transaction reference, amount, and currency to the expected transaction. Prevent double charges or repeat delivery of the same order. |
| TR-05 | MUST keep traceable records of transactions, refunds, and changes. Support suitable exports and matching records with payment or accounting records. |
| TR-06 | MUST keep required financial records as stated by authorized retention policies and applicable rules. |
| TR-07 | MUST identify which payment rules and merchant duties apply before launching card payments. A hosted checkout does not remove all PCI DSS responsibilities. |

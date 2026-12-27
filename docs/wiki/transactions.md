# Transaction integrity (TR)

[Home](../../README.md) · [How to use WPDF](getting-started.md) · [References](references.md)

Applicable only to plugins that handle monetary values, orders, bookings with financial commitments, or transaction records.

| ID | Requirement |
|---|---|
| TR-01 | MUST represent monetary amounts using exact decimal arithmetic or integer minor units with explicit currency and rounding rules. |
| TR-02 | MUST validate prices, quantities, discounts, tax configuration, and transaction state on the server; reject unauthorized changes. |
| TR-03 | SHOULD use an established validated payment service and minimize direct exposure to payment card data. Never retain card verification codes after authorization. |
| TR-04 | MUST authenticate payment notifications, match transaction references, amounts and currency, and prevent duplicate charging or fulfillment. |
| TR-05 | MUST preserve traceable transaction, refund, and adjustment records and support appropriate export/reconciliation. |
| TR-06 | MUST preserve required financial records subject to authorized retention policies and applicable obligations. |
| TR-07 | MUST identify payment scope and merchant responsibilities before deploying card-payment functionality. A hosted checkout does not automatically eliminate PCI DSS obligations. |

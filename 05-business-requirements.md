# Business Requirements

## Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The solution shall assign a unique order number. | Must |
| FR-02 | Required customer, product, quantity and delivery fields shall be validated before submission. | Must |
| FR-03 | Authorized users shall view one current order status. | Must |
| FR-04 | Stock and credit checks shall be recorded against the order. | Must |
| FR-05 | Failed checks shall create a hold with reason, owner and date. | Must |
| FR-06 | Inventory shall be reserved before warehouse release. | Must |
| FR-07 | The warehouse shall receive a structured pick task with priority and required-ship date. | Must |
| FR-08 | Users shall confirm picked and packed quantities. | Must |
| FR-09 | Shipment confirmation shall update the order status. | Must |
| FR-10 | The solution shall retain status history, user and timestamp. | Must |
| FR-11 | Customers shall receive order-confirmation and shipment notifications. | Should |
| FR-12 | Managers shall filter dashboards by date, customer, priority, status and exception reason. | Should |

## Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Standard order pages should load within five seconds under normal demand. |
| NFR-02 | Access shall be restricted by business role. |
| NFR-03 | Order and status history shall be retained according to policy. |
| NFR-04 | The workflow shall be usable on standard corporate desktop browsers. |
| NFR-05 | Failed integrations or automated steps shall generate visible errors and support follow-up. |

## Business Rules

1. An order cannot progress without mandatory customer and line-item information.
2. A credit-blocked order cannot be released without Finance approval.
3. Inventory must be available and reserved before the order enters the pick queue.
4. Every hold requires a reason code and owner.
5. Priority is based on approved customer tier, required-ship date and exception status.
6. Shipped status requires a shipment reference and confirmation date.
7. Cancelled orders cannot return to fulfilment without authorized reopening.

## Reporting Requirements

- Order volume by status and period
- Average order-cycle time
- On-time shipment rate
- First-pass validation rate
- Orders on hold by reason and age
- Pick and pack turnaround time
- Backorder rate
- Customer update timeliness

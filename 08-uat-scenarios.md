# User Acceptance Testing Scenarios

## Order Intake and Validation

| ID | Scenario | Expected Result |
|---|---|---|
| UAT-01 | Submit an order with all mandatory fields. | Order receives a unique number and `Received` status. |
| UAT-02 | Submit an order without a delivery address. | Submission is blocked and the missing field is identified. |
| UAT-03 | Correct an order in `Validation Required`. | Order is saved and re-enters validation. |

## Stock and Credit Controls

| ID | Scenario | Expected Result |
|---|---|---|
| UAT-04 | Process an order with stock and approved credit. | Inventory is reserved and status becomes `Ready for Fulfilment`. |
| UAT-05 | Process an order with insufficient inventory. | Order is placed `On Hold` with a stock reason and owner. |
| UAT-06 | Process a credit-blocked order. | Warehouse release is prevented until Finance approval. |
| UAT-07 | Resolve an order hold. | Resolution is recorded and eligible order proceeds to reservation. |

## Warehouse Fulfilment

| ID | Scenario | Expected Result |
|---|---|---|
| UAT-08 | Release a valid order to the warehouse. | Pick task shows order, products, quantities, priority and required-ship date. |
| UAT-09 | Confirm correct picked quantities. | Status advances and picked values are retained. |
| UAT-10 | Record a picking variance. | Packing is paused and an Inventory exception is created. |
| UAT-11 | Confirm packing and shipment. | Shipment reference is mandatory and status changes to `Shipped`. |

## Notifications and Reporting

| ID | Scenario | Expected Result |
|---|---|---|
| UAT-12 | Confirm shipment. | Customer notification is generated using the correct order details. |
| UAT-13 | Filter dashboard by date and priority. | KPIs and visuals show only matching orders. |
| UAT-14 | Review a completed order's history. | User, timestamp, status and reason history are visible. |
| UAT-15 | Reconcile on-time shipment KPI. | Dashboard result matches the approved formula and source records. |

## Exit Criteria

- All Must-priority requirements are tested.
- No critical or high-severity defects remain open.
- Status, timestamp and KPI calculations are reconciled.
- Process owners approve UAT results.
- Training and support readiness are confirmed.

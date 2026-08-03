# Gap Analysis

| Area | Current State | Future State | Gap | Recommended Action |
|---|---|---|---|---|
| Order capture | Email and spreadsheets | Shared digital order record | No central record | Configure order-entry form and unique order ID |
| Data quality | Manual review | Required-field and format validation | Inconsistent validation | Define rules and prevent incomplete submission |
| Stock check | Email request | System availability check | No timely inventory view | Integrate inventory availability or synchronized data |
| Credit check | Sequential email | Parallel controlled check | Long waiting time | Create Finance task and approval status |
| Order status | Team-specific labels | Standard status model | No shared definitions | Approve status dictionary and ownership |
| Prioritization | Informal messages | Rule-based priority queue | Inconsistent decisions | Define priority criteria and required-ship date |
| Inventory reservation | Performed inconsistently | Reserve before release | Risk of overcommitment | Add reservation step and release rule |
| Warehouse hand-off | Spreadsheet attachment | Structured pick task | Missing or outdated details | Generate task from approved order record |
| Customer update | Manual email | Event-triggered notification | Delayed communication | Trigger notification at confirmation and shipment |
| Reporting | Manual consolidation | Shared KPI dashboard | No trusted dataset | Capture timestamps and implement KPI definitions |
| Audit trail | Distributed across inboxes | Central status history | Low traceability | Log user, timestamp, action and reason code |

## Priority Assessment

### Must Have

- Central order record
- Mandatory-field validation
- Standard statuses
- Stock and credit controls
- Inventory reservation
- Structured warehouse release
- Shipment confirmation

### Should Have

- Automated notifications
- Exception ageing report
- Priority queue
- KPI dashboard

### Could Have

- Carrier tracking integration
- Customer self-service status page
- Predictive exception alerts

# Future-State Process

## Proposed Workflow

```mermaid
flowchart TD
    A[Capture order in shared system] --> B{Required information complete?}
    B -- No --> C[Return for correction]
    C --> A
    B -- Yes --> D[Run stock and credit checks]
    D --> E{Both checks passed?}
    E -- No --> F[Create exception task]
    F --> G{Exception resolved?}
    G -- No --> H[Hold or cancel order]
    G -- Yes --> I[Reserve inventory]
    E -- Yes --> I
    I --> J[Release prioritized pick task]
    J --> K[Pick and confirm quantity]
    K --> L[Pack and create shipment]
    L --> M[Update order to Shipped]
    M --> N[Notify customer and refresh KPIs]
```

## Standard Status Model

| Status | Definition | Owner |
|---|---|---|
| Received | Order captured but not validated | Customer Service |
| Validation Required | Mandatory information is missing | Customer Service |
| On Hold | Stock, credit or another exception is unresolved | Exception owner |
| Ready for Fulfilment | Validation passed and stock is reserved | Operations |
| Picking | Warehouse is selecting products | Warehouse |
| Packed | Order is packed and awaiting shipment | Warehouse |
| Shipped | Shipment has been confirmed | Warehouse / Carrier |
| Cancelled | Order will not proceed | Customer Service |

## Process Controls

- Mandatory-field validation before order submission
- Unique order number
- Parallel stock and credit checks
- Reason code and owner for every hold
- Defined priority rules and visible required-ship date
- Inventory reservation before warehouse release
- Scan or confirmation at pick and pack steps
- Automated status change after shipment confirmation
- Customer notification triggered from the shared record

## Exception Paths

1. **Insufficient inventory:** Place on hold, record expected availability and notify Customer Service.
2. **Credit block:** Route to Finance with a defined response target.
3. **Quantity variance during picking:** Pause packing and request Inventory review.
4. **Shipment failure:** Retain packed status and create a carrier exception.

## Expected Outcome

The future state reduces manual hand-offs, validates information earlier, clarifies ownership and creates a consistent audit trail for operational reporting.

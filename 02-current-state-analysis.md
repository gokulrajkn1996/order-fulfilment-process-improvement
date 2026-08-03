# Current-State Analysis

## Current Workflow

```mermaid
flowchart TD
    A[Customer emails order] --> B[Customer Service reviews inbox]
    B --> C[Copy details into spreadsheet]
    C --> D[Email Inventory for stock check]
    D --> E[Inventory replies with availability]
    E --> F[Email Finance for credit check]
    F --> G[Send spreadsheet to Warehouse]
    G --> H[Warehouse picks and packs]
    H --> I[Shipment details emailed back]
    I --> J[Customer Service updates customer]
```

## Pain Points

| ID | Pain Point | Business Impact |
|---|---|---|
| PP-01 | Orders are copied between email and spreadsheets. | Duplicate entry and transcription errors |
| PP-02 | Required fields are checked manually. | Incomplete orders enter the process |
| PP-03 | Stock and credit checks are sequential emails. | Long waiting time and delayed release |
| PP-04 | Teams use inconsistent status labels. | Poor visibility and unreliable reporting |
| PP-05 | Priority orders are communicated informally. | Queue changes and missed commitments |
| PP-06 | Shipment updates depend on email. | Delayed customer notification |
| PP-07 | No agreed KPI definitions exist. | Performance cannot be compared consistently |

## Root Cause Analysis — Five Whys Summary

**Problem:** Customers frequently contact Customer Service for order updates.

1. Why? Status is not visible in one place.
2. Why? Each team tracks its step independently.
3. Why? The process grew around email and spreadsheets.
4. Why? No end-to-end workflow or ownership model was defined.
5. Why? Previous improvements focused on individual departments rather than the customer journey.

**Root cause:** Lack of an end-to-end process, shared status model and centralized order record.

## Current-State Risks

- Orders may be processed with missing or incorrect details.
- Priority decisions may not be consistently applied.
- Credit-blocked orders may reach fulfilment prematurely.
- Customers may receive late or conflicting updates.
- Reporting may be based on incomplete spreadsheet data.

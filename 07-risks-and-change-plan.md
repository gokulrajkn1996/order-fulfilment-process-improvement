# Risks and Change Plan

## Risk Register

| ID | Risk | Probability | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | Users continue using spreadsheets outside the new process. | Medium | High | Confirm policy, provide training and monitor adoption. |
| R-02 | Inventory data is not current enough for reservation. | Medium | High | Define synchronization frequency and reconciliation control. |
| R-03 | Priority rules create conflict between teams. | Medium | Medium | Obtain Operations approval and publish decision rules. |
| R-04 | Credit approvals remain slow. | Medium | High | Define owner, response target and escalation route. |
| R-05 | Status definitions are interpreted differently. | Medium | Medium | Use a shared status dictionary and scenario-based training. |
| R-06 | KPI results are not trusted. | Low | High | Document formulas and reconcile against source records. |
| R-07 | Automated notifications contain incorrect details. | Low | High | Test templates, data mappings and failure handling. |

## Change Impact Summary

| Group | Process Change | Support Needed |
|---|---|---|
| Customer Service | Capture order once and resolve validation errors | Job aid and guided practice |
| Inventory | Maintain availability and resolve stock exceptions | Data-quality checklist |
| Finance | Work assigned credit tasks with target times | Queue training and escalation guide |
| Warehouse | Use structured priority queue and confirmations | Role-based training and floor support |
| Managers | Monitor KPIs and exception ageing | Dashboard orientation |

## Communication Plan

| Audience | Message | Timing | Channel |
|---|---|---|---|
| Process owners | Confirm design decisions and ownership | Design phase | Workshop |
| End users | Explain what changes and why | Two weeks before launch | Team meeting |
| End users | Provide instructions and support contacts | Training week | Training and job aid |
| Leadership | Share readiness, risks and adoption results | Weekly through stabilization | Status update |

## Training Plan

- Customer Service: order creation, correction and customer updates
- Inventory: availability checks, reservation and exception resolution
- Finance: credit holds, approval and escalation
- Warehouse: queue, pick confirmation, pack confirmation and shipment
- Managers: dashboards, KPI definitions and exception monitoring

## Go-Live Readiness Checklist

- Process owners approve the future-state workflow.
- Must-have requirements pass UAT.
- Roles and access are validated.
- User training is completed.
- Support and escalation contacts are published.
- Open defects have agreed owners and workarounds.

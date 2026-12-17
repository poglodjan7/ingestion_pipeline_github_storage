---
type: Architecture
title: "Northbridge Bank Outgoing Cross-Border Payment Process Overview"
description: "Overview of Northbridge Bank's outgoing cross-border payment processing, exception repair, controlled documents, and effective amendments as of 2026-09-01."
resource: "D1.pdf#page=1"
tags: [overview, payment-process, NBX-pacs, Northbridge-Bank, operational-circular-2026-07]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p1, resource: "D1.pdf#page=1", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p2, resource: "D1.pdf#page=2", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p4, resource: "D1.pdf#page=4", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p1, resource: "D2.pdf#page=1", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p1, resource: "D3.pdf#page=1", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p1, resource: "D4.pdf#page=1", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p4, resource: "D4.pdf#page=4", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Architecture** · Northbridge Bank Outgoing Cross-Border Payment Process[^d1-p1]

# Purpose
- Governs how Northbridge Bank receives, validates, screens, repairs, executes, and reconciles outgoing cross-border payment instructions received from customers through its payment channels and executed on an external payment rail.[^d1-p1]
- Covers the full life cycle from receipt to reconciliation, return and recall handling, and inclusion in payment reporting (`Payment Activity Report`).[^d1-p1]
- Out of scope: incoming payments, domestic payments, and treasury transactions between the bank and its market counterparties.[^d1-p1]

# Controlled Document Set
| Document | Version | Effective Date | Scope |
| :--- | :--- | :--- | :--- |
| Payment Processing Manual (`D1.pdf`) | version 2.0 | 1 January 2026 | Narrative end-to-end process, roles, systems, RACI, swimlanes, and glossary[^d1-p1] |
| Error Code & Controls Reference (`D2.pdf`) | Version 1.3 | 2026-03-01 | Controls, parameter values, owners, and error code catalogue (`PX-101`–`PX-605`)[^d2-p1] |
| Payments Operations Runbook (`D3.pdf`) | Version 1.1 | 15 February 2026 | Operator checklists for repair, customer contact, retry, escalation, acknowledgement, and compliance[^d3-p1] |
| Operational Circular 2026-07 (`D4.pdf`) | amendments only | 1 July 2026 (unless later date shown) | Amends selected control parameters and takes precedence over D1, D2, and D3 from stated effective dates[^d4-p1] |

# Effective Amendments Status (as of 2026-09-01)
- **Standard cut-off (`Cut-off Time Check`)**: Amended from `16:00 CET` to `15:30 CET` effective `2026-07-01` — **IN FORCE**.[^d4-p2]
- **Urgent cut-off (`Cut-off Time Check`)**: `17:30 CET` is unchanged.[^d4-p3]
- **Repair completion time (`Repair Queue SLA`)**: Amended from `4 hours` to `3 hours` effective `2026-07-01` — **IN FORCE**.[^d4-p2]
- **AML review score (`AML Risk Score`)**: Amended from `70` to `65` (manual compliance review at or above) effective `2026-07-01` — **IN FORCE**.[^d4-p3][^d4-p4]
- **Customer recall acceptance window (`Recall Window`)**: Amended from `10 business days` to `15 business days` effective `2027-01-01` — **NOT YET IN FORCE** (remains `10 business days` until `2027-01-01`).[^d4-p2]

# Process Phases
- **Intake**: `Channel Receipt`, `Format Validation`, `Duplicate Check`, `Cut-off Assignment`.[^d1-p4]
- **Validation**: `IBAN and BIC Validation`, `Beneficiary Bank Reachability`, `Debtor Account Status Check`, `Balance, Limit and Four-Eyes Check`, `FX Determination`.[^d1-p4]
- **Compliance**: `Sanctions Screening` (concurrent with `AML Risk Scoring`), `AML Risk Scoring`, `PEP Check`, `Manual Compliance Review`, `Compliance Release Decision`.[^d1-p4]
- **Repair**: `Auto-Repair`, `Manual Repair Queue`, `Customer Contact`, `Retry Re-validation`, `Escalation and Cancellation`.[^d1-p4]
- **Execution**: `Routing Selection`, `Fee Calculation`, `Rail Submission`, `Acknowledgement Monitoring`.[^d1-p4]
- **Post-processing**: `Reconciliation`, `Return and Recall Handling`, `Payment Reporting`.[^d1-p4]

# Layout & Navigation
- End-to-end flow, concurrent gateways, loops, and swimlanes: [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md)[^d1-p4]
- Roles, internal systems, external rails, and RACI: [Roles, Systems, and RACI](/reference/roles_systems_raci.md)[^d1-p2]
- Control parameters and circular amendments: [Controls and Amendments](/reference/controls_and_amendments.md)[^d2-p1][^d4-p1]
- Error code catalogue (`PX-101`–`PX-605`): [Error Codes](/reference/error_codes.md)[^d2-p1]
- Unresolved cross-document discrepancies: [Conflicts and Discrepancies](/reference/conflicts_and_discrepancies.md)[^d1-p1][^d4-p1]

Related: [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md) · [Roles, Systems, and RACI](/reference/roles_systems_raci.md) · [Controls and Amendments](/reference/controls_and_amendments.md) · [Error Codes](/reference/error_codes.md) · [Conflicts and Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p1]: D1.pdf, p. 1
[^d1-p2]: D1.pdf, p. 2
[^d1-p4]: D1.pdf, p. 4
[^d2-p1]: D2.pdf, p. 1
[^d3-p1]: D3.pdf, p. 1
[^d4-p1]: D4.pdf, p. 1
[^d4-p2]: D4.pdf, p. 2
[^d4-p3]: D4.pdf, p. 3
[^d4-p4]: D4.pdf, p. 4

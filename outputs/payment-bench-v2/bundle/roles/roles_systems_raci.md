---
type: Reference
title: "Roles, Systems & RACI Responsibility Matrix"
description: "All payment processing roles (POA, POL, PSV, CO, RDS, CSR, RRA), 12 internal systems, 2 external rails, and step-by-step RACI ownership."
resource: "D1.pdf#page=2"
tags: [roles, systems, RACI, POA, POL, PSV, CO, RDS, CSR, RRA]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p2, resource: "D1.pdf#page=2", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p3, resource: "D1.pdf#page=3", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p4, resource: "D1.pdf#page=4", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Reference** · Roles, Systems & RACI Responsibility Matrix[^d1-p2][^d1-p3][^d1-p4]

# Roles
| Role | Abbreviation | Responsibility Summary |
| :--- | :--- | :--- |
| Payments Operations Analyst | `POA` | Monitors automated intake, validation and execution and works exceptions in those steps[^d1-p2] |
| Payments Operations Lead | `POL` | Owns the end-to-end payment process, receives escalations and decides on cancellation[^d1-p2] |
| Payments Supervisor | `PSV` | Gives four-eyes approvals, approves fees and supervises account and limit controls[^d1-p2] |
| Compliance Officer | `CO` | Specialist role that performs sanctions, AML and PEP reviews and decides on compliance release[^d1-p2] |
| Repair Desk Specialist | `RDS` | Repairs payments that failed validation or were negatively acknowledged by a rail[^d1-p2] |
| Client Service Representative | `CSR` | Contacts the customer for missing information, funding and notifications[^d1-p2] |
| Reconciliation & Reporting Analyst | `RRA` | Reconciles executed payments, handles returns and recalls, and produces reports[^d1-p2] |

# Systems and External Rails
| System / Rail | Type | Purpose & Steps Used In |
| :--- | :--- | :--- |
| `Harbourline Channel Gateway` | Internal system | Receives payment instructions from every channel and converts them to `NBX-pacs` messages; used in `Channel Receipt`[^d1-p2] |
| `Pellmora Validation Engine` | Internal system | Runs schema, duplicate, cut-off and IBAN/BIC validation; used in `Format Validation`, `Duplicate Check`, `Cut-off Assignment`, `IBAN and BIC Validation`, and `Retry Re-validation`[^d1-p2] |
| `Northbridge Reach Directory` | Internal system | Directory of beneficiary banks and the rails on which they are reachable; used in `Beneficiary Bank Reachability` and `Routing Selection`[^d1-p2] |
| `Kestrelholm Core Ledger` | Internal system | Core account ledger holding account status, balances, limits and postings; used in `Debtor Account Status Check`, `Balance, Limit and Four-Eyes Check`, `Reconciliation`, and `Return and Recall Handling`[^d1-p2] |
| `Quillon FX Quote Service` | Internal system | Provides executable FX quotes and reference rates; used in `FX Determination`[^d1-p2] |
| `Halvorn Screening Console` | Internal system | Sanctions and PEP screening and the compliance review workspace; used in `Sanctions Screening`, `PEP Check`, and the compliance review and release steps[^d1-p2] |
| `Quorvane Risk Scoring` | Internal system | Computes the AML risk score and applies the Corridor Risk List; used in `AML Risk Scoring`[^d1-p3] |
| `Mendwell Auto-Repair Engine` | Internal system | Proposes and applies automatic repairs together with a confidence score; used in `Auto-Repair`[^d1-p3] |
| `Casework Board` | Internal system | Queue and case management for repair, review, customer contact and escalation; used in the compliance review and release steps, `Manual Repair Queue`, `Customer Contact`, `Retry Re-validation`, `Escalation and Cancellation`, and `Return and Recall Handling`[^d1-p3] |
| `Railway Router` | Internal system | Selects the rail, calculates fees, submits payments and tracks acknowledgements; used in `Routing Selection`, `Fee Calculation`, `Rail Submission`, and `Acknowledgement Monitoring`[^d1-p3] |
| `Ledgerlight Reconciliation` | Internal system | Matches executed payments against rail settlement reports; used in `Reconciliation` and in `Return and Recall Handling`[^d1-p3] |
| `Northbridge Reporting Hub` | Internal system | Produces operational and management payment reports; used in `Payment Reporting`[^d1-p3] |
| `Orvanta Express Rail` | External rail | Real-time rail for urgent and high-value cross-border payments; used in `Rail Submission`[^d1-p3] |
| `Brindlemoor Batch Network` | External rail | Batch rail for standard cross-border payments; used in `Rail Submission`[^d1-p3] |

# Responsibility Table (RACI)
Consulted and Informed roles are not shown in the manual.[^d1-p3]

| Phase | Step | Responsible (R) | Accountable (A) |
| :--- | :--- | :--- | :--- |
| Intake | Channel Receipt | `POA` | Payments Operations Lead[^d1-p3] |
| Intake | Format Validation | `POA` | Payments Operations Lead[^d1-p3] |
| Intake | Duplicate Check | `POA` | Payments Operations Lead[^d1-p3] |
| Intake | Cut-off Assignment | `POA` | Payments Operations Lead[^d1-p3] |
| Validation | IBAN and BIC Validation | `POA` | Payments Operations Lead[^d1-p3] |
| Validation | Beneficiary Bank Reachability | `POA` | Payments Operations Lead[^d1-p3] |
| Validation | Debtor Account Status Check | `POA` | Payments Operations Lead[^d1-p3] |
| Validation | Balance, Limit and Four-Eyes Check | `POA` | Payments Supervisor[^d1-p3] |
| Validation | FX Determination | `POA` | Payments Operations Lead[^d1-p3] |
| Compliance | Sanctions Screening | `CO` | Compliance Officer[^d1-p3] |
| Compliance | AML Risk Scoring | `CO` | Compliance Officer[^d1-p3] |
| Compliance | PEP Check | `CO` | Compliance Officer[^d1-p3] |
| Compliance | Manual Compliance Review | `CO` | Compliance Officer[^d1-p3] |
| Compliance | Compliance Release Decision | `CO` | Compliance Officer[^d1-p3] |
| Repair | Auto-Repair | `RDS` | Payments Operations Lead[^d1-p4] |
| Repair | Manual Repair Queue | `RDS` | Payments Operations Lead[^d1-p4] |
| Repair | Customer Contact | `CSR` | Payments Operations Lead[^d1-p4] |
| Repair | Retry Re-validation | `RDS` | Payments Operations Lead[^d1-p4] |
| Repair | Escalation and Cancellation | `POL` | Payments Operations Lead[^d1-p4] |
| Execution | Routing Selection | `POA` | Payments Operations Lead[^d1-p4] |
| Execution | Fee Calculation | `POA` | Payments Supervisor[^d1-p4] |
| Execution | Rail Submission | `POA` | Payments Operations Lead[^d1-p4] |
| Execution | Acknowledgement Monitoring | `POA` | Payments Operations Lead[^d1-p4] |
| Post-processing | Reconciliation | `RRA` | Payments Supervisor[^d1-p4] |
| Post-processing | Return and Recall Handling | `RRA` | Payments Operations Lead[^d1-p4] |
| Post-processing | Payment Reporting | `RRA` | Payments Operations Lead[^d1-p4] |

# Conflicts

### Compliance Release Decision Accountability
- `D1.pdf#page=3`: The Responsibility table assigns Accountable (A) for `Compliance Release Decision` to `Compliance Officer`.[^d1-p3]
- `D3.pdf#page=8`: Section 6.1 states: "The Payments Operations Lead is accountable for the Compliance Release Decision" (unresolved).[^d3-p8]

Related: [Overview](/overview/payment_processing_overview.md), [End-to-End Process Flow](/architecture/payment_process_flow.md), [Compliance](/phases/compliance.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p2]: D1.pdf, p. 2
[^d1-p3]: D1.pdf, p. 3
[^d1-p4]: D1.pdf, p. 4
[^d3-p8]: D3.pdf, p. 8

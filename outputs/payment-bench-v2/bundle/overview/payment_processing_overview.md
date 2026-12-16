---
type: Architecture
title: "Overview: Northbridge Bank Outgoing Cross-Border Payment Processing"
description: "End-to-end overview of Northbridge Bank outgoing cross-border payment processing, controlled documents, phases, loops, and amendments as of 2026-09-01."
resource: "D1.pdf#page=1"
tags: [overview, payment-processing, NBX-pacs, Northbridge-Bank, Circular-2026-07]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p1, resource: "D1.pdf#page=1", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p2, resource: "D1.pdf#page=2", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p4, resource: "D1.pdf#page=4", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p1, resource: "D2.pdf#page=1", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p1, resource: "D3.pdf#page=1", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p1, resource: "D4.pdf#page=1", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p4, resource: "D4.pdf#page=4", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Architecture** · Northbridge Bank — Outgoing Cross-Border Payment Processing & Exception Repair (as of `2026-09-01`)[^d1-p1][^d4-p1]

# Purpose & Scope
- Covers how Northbridge Bank receives, validates, screens, repairs, executes, and reconciles outgoing cross-border payment instructions received from customers through its payment channels and executed on an external payment rail.[^d1-p1][^d1-p2]
- Covers the full life cycle from receipt to reconciliation, return and recall handling, and inclusion in payment reporting.[^d1-p1]
- Out of scope: incoming payments, domestic payments, and treasury transactions between the bank and its market counterparties.[^d1-p1]

# Controlled Documents (as of 2026-09-01)
| Document | Version | Effective Date | Status as of 2026-09-01 | Source |
| :--- | :--- | :--- | :--- | :--- |
| Payment Processing Manual | version 2.0 | 1 January 2026 | In force (amended by Operational Circular 2026-07)[^d1-p1][^d4-p1] | `D1.pdf` |
| Error Code & Controls Reference | version 1.3 | 2026-03-01 | In force (amended by Operational Circular 2026-07)[^d2-p1][^d4-p1] | `D2.pdf` |
| Payments Operations Runbook | version 1.1 | 15 February 2026 | In force (amended by Operational Circular 2026-07)[^d3-p1][^d4-p1] | `D3.pdf` |
| Operational Circular 2026-07 | amendments only | 1 July 2026 (unless later date shown) | In force; prevails over conflicting statements from each change's effective date[^d4-p1] | `D4.pdf` |

# Process Phases & Loops
- The process is organised into six phases: **Intake**, **Validation**, **Compliance**, **Repair**, **Execution**, and **Post-processing**.[^d1-p4]
- A payment passes through **Intake**, **Validation**, and **Compliance** before execution; **Repair** is entered only by payments needing correction or escalation, and **Post-processing** closes the life cycle of every executed payment.[^d1-p4]
- **Concurrent processing:** **Sanctions screening in parallel with AML scoring** runs `Sanctions Screening` and `AML Risk Scoring` concurrently without waiting for the other.[^d1-p4]
- **Process loops:** `Repair re-validation loop` (re-enters `IBAN and BIC Validation` from `Retry Re-validation`), `Customer information loop` (connects `Manual Repair Queue` with `Customer Contact`), and `Acknowledgement retransmission loop` (retransmits to the same rail on missing acknowledgement).[^d1-p4]

# Amendments Status as of 2026-09-01
- **Standard cut-off (`Cut-off Time Check`):** Amended to `15:30 CET` effective `2026-07-01` (supersedes `16:00 CET`); in force as of `2026-09-01`.[^d4-p2] Urgent cut-off (`17:30 CET`) is unchanged.[^d4-p3]
- **Repair completion time (`Repair Queue SLA`):** Amended to `3 hours` effective `2026-07-01` (supersedes `4 hours`); in force as of `2026-09-01`.[^d4-p2]
- **AML review score (`AML Risk Score`):** Amended to `65` effective `2026-07-01` (supersedes `70`); in force as of `2026-09-01`.[^d4-p3][^d4-p4]
- **Customer recall acceptance window (`Recall Window`):** Amended to `15 business days` effective `2027-01-01`; **not yet in force** as of `2026-09-01`, so `10 business days` continues to apply until `2027-01-01`.[^d4-p2]

# How to Navigate This Bundle
- [End-to-End Process Flow](/architecture/payment_process_flow.md): swimlane Mermaid flowcharts, concurrent processing, and loops.[^d1-p4]
- [Roles, Systems & RACI](/roles/roles_systems_raci.md): role abbreviations, internal systems, external rails, and step ownership.[^d1-p2]
- [Controls & Amendments](/reference/controls_and_amendments.md): all phase control parameters, table footnotes, and Circular 2026-07 changes.[^d2-p1][^d4-p1]
- [Error Codes Reference](/reference/error_codes.md): error codes `PX-101`–`PX-605` with meanings, severities, handlings, and SLAs.[^d2-p1]
- [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md): unresolved cross-document and diagram-vs-text contradictions.[^d1-p2][^d2-p1]

Related: [End-to-End Process Flow](/architecture/payment_process_flow.md), [Roles, Systems & RACI](/roles/roles_systems_raci.md), [Controls & Amendments](/reference/controls_and_amendments.md), [Error Codes Reference](/reference/error_codes.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p1]: D1.pdf, p. 1
[^d1-p2]: D1.pdf, p. 2
[^d1-p4]: D1.pdf, p. 4
[^d2-p1]: D2.pdf, p. 1
[^d3-p1]: D3.pdf, p. 1
[^d4-p1]: D4.pdf, p. 1
[^d4-p2]: D4.pdf, p. 2
[^d4-p3]: D4.pdf, p. 3
[^d4-p4]: D4.pdf, p. 4

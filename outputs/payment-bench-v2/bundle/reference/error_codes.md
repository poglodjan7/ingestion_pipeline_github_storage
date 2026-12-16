---
type: Reference
title: "Reference: Error Codes Catalogue (PX-101 to PX-605)"
description: "Complete error codes catalogue across all six payment processing phases with verbatim meaning, severity, handling, and SLA."
resource: "D2.pdf#page=4"
tags: [reference, error-codes, PX-101, PX-201, PX-301, PX-401, PX-501, PX-601]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p4, resource: "D2.pdf#page=4", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p6, resource: "D2.pdf#page=6", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p7, resource: "D2.pdf#page=7", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p8, resource: "D2.pdf#page=8", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Reference** · Error Codes Catalogue (`PX-101`–`PX-605`, `D2.pdf` v1.3)[^d2-p4]

# 3.1 Intake Phase Error Codes
| Code | Meaning | Severity | Handling | SLA |
| :--- | :--- | :--- | :--- | :--- |
| `PX-101` | Message fails NBX-pacs schema validation | high | Reject (end: Payment rejected) | `15 minutes`[^d2-p4] |
| `PX-102` | Duplicate payment instruction within the duplicate window | medium | Hold for operator decision | `120 minutes`[^d2-p4] |
| `PX-103` | Mandatory field missing | high | Reject (end: Payment rejected) | `15 minutes`[^d2-p4] |
| `PX-104` | Unsupported NBX-pacs message version | high | Reject (end: Payment rejected) | `15 minutes`[^d2-p4] |
| `PX-105` | Characters outside the NBX-pacs character set were transliterated | low | Warn and continue | `—`[^d2-p4] |
| `PX-106` | Requested execution date is in the past | low | Warn and continue (next step: IBAN and BIC Validation) | `—`[^d2-p4] |
| `PX-110` | Instruction received after the applicable cut-off | low | Warn and continue (next step: IBAN and BIC Validation) | `—`[^d2-p4] |

# 3.2 Validation Phase Error Codes
| Code | Meaning | Severity | Handling | SLA |
| :--- | :--- | :--- | :--- | :--- |
| `PX-201` | Invalid IBAN checksum | high | Route to repair (next step: Auto-Repair) | `—`[^d2-p5] |
| `PX-202` | BIC not found in the Northbridge Reach Directory | high | Route to repair (next step: Auto-Repair) | `—`[^d2-p5] |
| `PX-203` | IBAN country does not match BIC country | medium | Route to repair (next step: Auto-Repair) | `—`[^d2-p5] |
| `PX-204` | Beneficiary bank not reachable on any rail | high | Route to repair (next step: Auto-Repair) | `—`[^d2-p5] |
| `PX-205` | Beneficiary bank temporarily suspended | medium | Route to repair (next step: Auto-Repair) | `—`[^d2-p5] |
| `PX-206` | Debtor account blocked | critical | Reject (end: Payment rejected) | `60 minutes`[^d2-p5] |
| `PX-207` | Beneficiary account closed | high | Route to repair (next step: Auto-Repair) | `—`[^d2-p5] |
| `PX-208` | Debtor account closed | critical | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |
| `PX-209` | Insufficient available balance | high | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |
| `PX-210` | Daily customer limit exceeded | high | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |
| `PX-211` | Four-eyes approval declined | high | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |
| `PX-212` | FX quote outside tolerance of the reference rate | medium | Request a new FX quote | `10 minutes`[^d2-p5] |
| `PX-213` | FX quote expired | low | Request a new FX quote | `10 minutes`[^d2-p5] |
| `PX-214` | Payment currency not supported | high | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |
| `PX-215` | Debtor and beneficiary accounts are identical | medium | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |

# 3.3 Compliance Phase Error Codes
| Code | Meaning | Severity | Handling | SLA |
| :--- | :--- | :--- | :--- | :--- |
| `PX-301` | Potential sanctions hit | critical | Route to manual review (next step: Manual Compliance Review) | `—`[^d2-p5] |
| `PX-302` | Confirmed sanctions hit | critical | Freeze funds (end: Funds frozen (confirmed sanctions hit)) | `1,440 minutes`[^d2-p5] |
| `PX-303` | Sanctions screening service unavailable | high | Hold for operator decision | `30 minutes`[^d2-p5] |
| `PX-304` | AML risk score at or above the review score | high | Route to manual review (next step: Manual Compliance Review) | `—`[^d2-p5] |
| `PX-305` | Destination on the Corridor Risk List (high-risk corridor) | high | Reject automatically | `—`[^d2-p5] |
| `PX-306` | PEP match | high | Route to manual review (next step: Manual Compliance Review) | `—`[^d2-p5] |
| `PX-307` | PEP enhanced documentation missing | medium | Route to manual review (next step: Manual Compliance Review) | `—`[^d2-p5] |
| `PX-308` | Manual compliance review not completed within the time limit | high | Escalate | `120 minutes`[^d2-p5] |
| `PX-309` | Payment rejected by compliance | high | Reject (end: Payment rejected) | `1 hour`[^d2-p5] |
| `PX-310` | AML scoring service unavailable | high | Hold for operator decision | `30 minutes`[^d2-p6] |

# 3.4 Repair Phase Error Codes
| Code | Meaning | Severity | Handling | SLA |
| :--- | :--- | :--- | :--- | :--- |
| `PX-401` | Auto-repair confidence below the minimum | low | Route to repair (next step: Manual Repair Queue) | `—`[^d2-p6] |
| `PX-402` | Repair queue SLA breached | high | Escalate | `1 hour`[^d2-p6] |
| `PX-403` | No customer response within the response window | medium | Escalate (next step: Escalation and Cancellation) | `1 business day`[^d2-p6] |
| `PX-404` | Retry limit reached | high | Escalate (next step: Escalation and Cancellation) | `1 business day`[^d2-p6] |
| `PX-405` | Payment cancelled after escalation | high | Cancel and notify the customer (end: Payment cancelled after escalation) | `1 business day`[^d2-p6] |
| `PX-406` | Repair would change a protected field | critical | Escalate (next step: Escalation and Cancellation) | `1 hour`[^d2-p6] |

# 3.5 Execution Phase Error Codes
| Code | Meaning | Severity | Handling | SLA |
| :--- | :--- | :--- | :--- | :--- |
| `PX-501` | No eligible rail for the corridor | high | Escalate (next step: Escalation and Cancellation) | `1 hour`[^d2-p7] |
| `PX-502` | Calculated fee exceeds the fee cap | medium | Warn and continue | `—`[^d2-p7] |
| `PX-503` | Negative acknowledgement from the rail | high | Route to repair (next step: Auto-Repair) | `—`[^d2-p7] |
| `PX-504` | No acknowledgement within the acknowledgement timeout | medium | Retransmit to the same rail (next step: Rail Submission) | `10 minutes`[^d2-p7] |
| `PX-505` | Maximum retransmissions reached without acknowledgement | critical | Escalate (next step: Escalation and Cancellation) | `30 minutes`[^d2-p7] |
| `PX-506` | Rail submission window closed | medium | Hold for operator decision | `—`[^d2-p7] |

# 3.6 Post-processing Phase Error Codes
| Code | Meaning | Severity | Handling | SLA |
| :--- | :--- | :--- | :--- | :--- |
| `PX-601` | Item unmatched for longer than the ageing limit | medium | Open an investigation case | `3 business days`[^d2-p8] |
| `PX-602` | Amount mismatch between ledger and settlement report | high | Open an investigation case | `1 business day`[^d2-p8] |
| `PX-603` | Return received from the beneficiary bank | medium | Credit the returned funds | `1 business day`[^d2-p8] |
| `PX-604` | Recall request outside the recall window | low | Reject the recall request | `1 business day`[^d2-p8] |
| `PX-605` | Daily report not published by the reporting deadline | medium | Escalate | `2 hours`[^d2-p8] |

# Conflicts

### PX-207 Error Code Meaning
- `D2.pdf#page=5`: Section 3.2 defines `PX-207` as `Beneficiary account closed`.[^d2-p5]
- `D3.pdf#page=3`: Section 2.2 refers to `PX-207 (Duplicate payment)` (unresolved).[^d3-p3]

### PX-305 Handling (Destination on the Corridor Risk List)
- `D2.pdf#page=5`: Section 3.3 lists `PX-305` handling as `Reject automatically`.[^d2-p5]
- `D1.pdf#page=10`: Section 6.2 states: `Handling of this code: Route to manual review (next step: Manual Compliance Review)` (unresolved).[^d1-p10]

Related: [Controls & Amendments](/reference/controls_and_amendments.md), [Intake & Validation](/phases/intake_and_validation.md), [Compliance](/phases/compliance.md), [Repair & Escalation](/phases/repair_and_escalation.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p10]: D1.pdf, p. 10
[^d2-p4]: D2.pdf, p. 4
[^d2-p5]: D2.pdf, p. 5
[^d2-p6]: D2.pdf, p. 6
[^d2-p7]: D2.pdf, p. 7
[^d2-p8]: D2.pdf, p. 8
[^d3-p3]: D3.pdf, p. 3

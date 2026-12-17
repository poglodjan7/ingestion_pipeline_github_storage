---
type: Reference
title: "Reference: Payment Processing Glossary"
description: "Verbatim glossary of defined terms from Payment Processing Manual Annex A (D1.pdf) and Payments Operations Runbook Annex A (D3.pdf)."
resource: "D1.pdf#page=14"
tags: [reference, glossary, definitions, NBX-pacs, retry_count, PEP, Corridor-Risk-List]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p14, resource: "D1.pdf#page=14", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p15, resource: "D1.pdf#page=15", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Reference** · Payment Processing Glossary (`D1.pdf` Annex A & `D3.pdf` Annex A)[^d1-p14][^d3-p8]

# Defined Terms
| Term | Definition | Source |
| :--- | :--- | :--- |
| **Business day** | Monday to Friday in the CET time zone, excluding days on the Northbridge holiday calendar. | `D1.pdf#page=14`[^d1-p14] |
| **Cut-off** | The latest receipt time at which an instruction still gets the current business day as value date. | `D1.pdf#page=14`[^d1-p14] |
| **Value date** | The business day on which the debtor account is debited and the payment is submitted to a rail. | `D1.pdf#page=14`[^d1-p14] |
| **Four-eyes approval** | Approval of a payment by a second person, a Payments Supervisor, who did not create or modify it. | `D1.pdf#page=14`[^d1-p14] |
| **Potential sanctions hit** | A screening match whose match score is at or above the potential-hit score and that has not yet been reviewed. | `D1.pdf#page=14`[^d1-p14] |
| **Confirmed sanctions hit** | A potential sanctions hit that a Compliance Officer has confirmed as a true match. | `D1.pdf#page=14`[^d1-p14] |
| **AML risk score** | A score from 0 to 100 computed by Quorvane Risk Scoring that expresses the money-laundering risk of a payment. | `D1.pdf#page=14`[^d1-p14] |
| **PEP** | Politically exposed person: an individual with a prominent public function, or a close associate of such a person. | `D1.pdf#page=14`[^d1-p14] |
| **Corridor Risk List** | The Northbridge list of destination countries whose payments always require manual compliance review. | `D1.pdf#page=14`[^d1-p14] |
| **Repair** | Correction of payment data so that the payment can pass validation, without changing a protected field. | `D1.pdf#page=14`, `D3.pdf#page=8`[^d1-p14][^d3-p8] |
| **`retry_count`** | The number of times a payment has already been resubmitted to validation from Retry Re-validation. | `D1.pdf#page=14`, `D3.pdf#page=8`[^d1-p14][^d3-p8] |
| **Acknowledgement** | A message from a rail confirming acceptance (positive acknowledgement) or refusal (negative acknowledgement) of a submitted payment. | `D1.pdf#page=14`[^d1-p14] |
| **Return** | Funds sent back by the beneficiary bank after the payment has been executed. | `D1.pdf#page=14`[^d1-p14] |
| **Recall** | A request by the customer to cancel a payment that has already been executed. | `D1.pdf#page=14`[^d1-p14] |
| **Unmatched item** | An executed payment that has no matching entry in the rail settlement report, or the reverse. | `D1.pdf#page=14`[^d1-p14] |
| **NBX-pacs** | The Northbridge internal XML message format for payment instructions. | `D1.pdf#page=14`[^d1-p14] |
| **Urgent priority** | A customer-selected priority that requests same-day execution on Orvanta Express Rail. | `D1.pdf#page=15`[^d1-p15] |
| **Charge option** | Who bears the fees: SENDER (debtor pays all fees), SHARED (each party pays its own bank) or RECEIVER (beneficiary pays all fees). | `D1.pdf#page=15`[^d1-p15] |
| **Northbridge Restricted Party Register** | The bank's consolidated list of persons and entities with whom payments are prohibited. | `D1.pdf#page=15`[^d1-p15] |

Related: [Overview](/overview/payment_processing_overview.md), [Roles, Systems & RACI](/roles/roles_systems_raci.md), [Controls & Amendments](/reference/controls_and_amendments.md), [Error Codes Reference](/reference/error_codes.md)

[^d1-p14]: D1.pdf, p. 14
[^d1-p15]: D1.pdf, p. 15
[^d3-p8]: D3.pdf, p. 8

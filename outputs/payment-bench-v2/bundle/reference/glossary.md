---
type: Reference
title: "Payment Processing Glossary"
description: "Verbatim definitions of all domain terms from the Payment Processing Manual and Payments Operations Runbook."
resource: "D1.pdf#page=14"
tags: [glossary, terminology, definitions, NBX-pacs, retry_count]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p14, resource: "D1.pdf#page=14", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p15, resource: "D1.pdf#page=15", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Reference** · Payment Processing Glossary[^d1-p14]

# Glossary
| Term | Definition |
| :--- | :--- |
| **Business day** | Monday to Friday in the CET time zone, excluding days on the Northbridge holiday calendar.[^d1-p14] |
| **Cut-off** | The latest receipt time at which an instruction still gets the current business day as value date.[^d1-p14] |
| **Value date** | The business day on which the debtor account is debited and the payment is submitted to a rail.[^d1-p14] |
| **Four-eyes approval** | Approval of a payment by a second person, a Payments Supervisor, who did not create or modify it.[^d1-p14] |
| **Potential sanctions hit** | A screening match whose match score is at or above the potential-hit score and that has not yet been reviewed.[^d1-p14] |
| **Confirmed sanctions hit** | A potential sanctions hit that a Compliance Officer has confirmed as a true match.[^d1-p14] |
| **AML risk score** | A score from 0 to 100 computed by Quorvane Risk Scoring that expresses the money-laundering risk of a payment.[^d1-p14] |
| **PEP** | Politically exposed person: an individual with a prominent public function, or a close associate of such a person.[^d1-p14] |
| **Corridor Risk List** | The Northbridge list of destination countries whose payments always require manual compliance review.[^d1-p14] |
| **Repair** | Correction of payment data so that the payment can pass validation, without changing a protected field.[^d1-p14][^d3-p8] |
| **`retry_count`** | The number of times a payment has already been resubmitted to validation from Retry Re-validation.[^d1-p14][^d3-p8] |
| **Acknowledgement** | A message from a rail confirming acceptance (positive acknowledgement) or refusal (negative acknowledgement) of a submitted payment.[^d1-p14] |
| **Return** | Funds sent back by the beneficiary bank after the payment has been executed.[^d1-p14] |
| **Recall** | A request by the customer to cancel a payment that has already been executed.[^d1-p14] |
| **Unmatched item** | An executed payment that has no matching entry in the rail settlement report, or the reverse.[^d1-p14] |
| **`NBX-pacs`** | The Northbridge internal XML message format for payment instructions.[^d1-p14] |
| **Urgent priority** | A customer-selected priority that requests same-day execution on Orvanta Express Rail.[^d1-p15] |
| **Charge option** | Who bears the fees: SENDER (debtor pays all fees), SHARED (each party pays its own bank) or RECEIVER (beneficiary pays all fees).[^d1-p15] |
| **Northbridge Restricted Party Register** | The bank's consolidated list of persons and entities with whom payments are prohibited.[^d1-p15] |

Related: [Northbridge Bank Outgoing Cross-Border Payment Process Overview](/overview/payment_process_overview.md) · [Roles, Systems, and RACI](/reference/roles_systems_raci.md) · [Controls and Amendments](/reference/controls_and_amendments.md)

[^d1-p14]: D1.pdf, p. 14
[^d1-p15]: D1.pdf, p. 15
[^d3-p8]: D3.pdf, p. 8

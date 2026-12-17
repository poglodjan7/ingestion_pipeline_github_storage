---
type: Reference
title: "Control Parameters and Operational Circular 2026-07 Amendments"
description: "Canonical control parameters across all six payment phases, verbatim table footnotes, and Operational Circular 2026-07 amendments as of 2026-09-01."
resource: "D2.pdf#page=2"
tags: [reference, controls, thresholds, SLAs, amendments, operational-circular-2026-07]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p1, resource: "D4.pdf#page=1", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p4, resource: "D4.pdf#page=4", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Reference** · Control Parameters & Operational Circular 2026-07 Amendments[^d2-p2][^d4-p1]

# Operational Circular 2026-07 Amendments (As of 2026-09-01)
Operational Circular 2026-07 (`D4.pdf`) amends selected control parameters and prevails over the Payment Processing Manual (version 2.0), the Error Code & Controls Reference (version 1.3), and the Payments Operations Runbook (version 1.1) from the stated effective date of each change.[^d4-p1]

| Control | Parameter | Old / Previous | New | Effective | Status as of 2026-09-01 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Cut-off Time Check` | Standard cut-off | `16:00 CET` | `15:30 CET` | `2026-07-01` | **IN FORCE** (`15:30 CET`)[^d4-p2] |
| `Cut-off Time Check` | Urgent cut-off | `17:30 CET` | `17:30 CET` (unchanged) | — | **Unchanged** (`17:30 CET`)[^d4-p3] |
| `Repair Queue SLA` | Repair completion time | `4 hours` | `3 hours` | `2026-07-01` | **IN FORCE** (`3 hours`)[^d4-p2] |
| `Recall Window` | Customer recall acceptance window | `10 business days` | `15 business days` | `2027-01-01` | **NOT YET IN FORCE** (`10 business days` remains in force until `2027-01-01`)[^d4-p2] |
| `AML Risk Score` (Annex A, scanned) | AML review score `[ILLEGIBLE]` manual compliance review at or above | `70` | `65` | `2026-07-01` | **IN FORCE** (`65`)[^d4-p3][^d4-p4] |

# Intake Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `NBX-pacs Schema Validation` | Supported schema version | `NBX-pacs 3.2` | `POL`[^d2-p2] |
| `Duplicate Detection` | Duplicate window | `72 hours` | `POL`[^d2-p2] |
| `Duplicate Detection` | `[5]` Channel scope | See note | `POL`[^d2-p2] |
| `Cut-off Time Check` | Standard cut-off | `15:30 CET` (supersedes `4:00 pm CET` / `16:00 CET` effective `2026-07-01`) | `POL`[^d2-p2][^d4-p2] |
| `Cut-off Time Check` | Urgent cut-off | `17:30 CET` | `POL`[^d2-p2][^d4-p3] |

- `[5]` Duplicate Detection is applied to the Northbridge Online channel only.[^d2-p2]

# Validation Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `IBAN and BIC Validation` | — | — | `POL`[^d2-p2] |
| `Beneficiary Bank Reachability` | Maximum directory snapshot age | `24 hours` | `POL`[^d2-p2] |
| `Debtor Account Status` | — | — | `POL`[^d2-p2] |
| `Balance and Daily Limit` | Daily limit (maximum) | `EUR 250k` | `PSV`[^d2-p2] |
| `Balance and Daily Limit` | `[1]` Four-Eyes Approval: Approval required above | `25,000 EUR` | `PSV`[^d2-p2] |
| `Balance and Daily Limit` | Approver | `PSV` | `PSV`[^d2-p2] |
| `Balance and Daily Limit` | `[2]` FX Rate Tolerance: Rate tolerance (maximum) | `1.5%` | `POL`[^d2-p2] |

- `[1]` The four-eyes threshold applies to all outgoing cross-border payments.[^d2-p2]
- `[2]` An FX quote is valid for 15 minutes.[^d2-p2]

# Compliance Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Sanctions Screening Match` | Potential-hit match score (at or above) | `85` | `CO`[^d2-p3] |
| `Sanctions Screening Match` | Release of potential hits | Potential sanctions hits are released only after manual review | `CO`[^d2-p3] |
| `AML Risk Score` | Manual review score (at or above) | `65` (supersedes `70` effective `2026-07-01`) | `CO`[^d2-p3][^d4-p3][^d4-p4] |
| `PEP Enhanced Documentation` | Enhanced documentation threshold (at or above) | `USD 25,000` | `CO`[^d2-p3] |
| `Manual Review Time Limit` | Review time limit | `48 hours` | `CO`[^d2-p3] |

# Repair Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Auto-Repair Confidence` | Minimum confidence | `90 percent` | `POL`[^d2-p3] |
| `Repair Queue SLA` | Repair completion time | `3 hours` (supersedes `4 hours` effective `2026-07-01`) | `POL`[^d4-p2] |
| `Repair Queue SLA` | `[3]` Protected fields | See note | `POL`[^d2-p3] |
| `Customer Response Window` | — | — | `POL`[^d2-p3] |
| `Retry Limit` | Maximum retries`[4]` | `3` | `POL`[^d2-p3] |

- `[3]` Repairs must not change the following fields: amount, currency, debtor account.[^d2-p3]
- `[4]` A payment may be re-validated at most 5 times.[^d2-p3]

# Execution Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Rail Routing Threshold` | High-value threshold (at or above) | `EUR 150k` | `POL`[^d2-p3] |
| `Fee Cap` | Fee cap per payment | `EUR 75` | `PSV`[^d2-p3] |
| `Acknowledgement Timeout` | Acknowledgement timeout | `30 minutes` | `POL`[^d2-p3] |
| `Acknowledgement Timeout` | Maximum retransmissions | `2` | `POL`[^d2-p3] |
| `Rail Submission Window` | Brindlemoor Batch Network window close | `16:30 CET` | `POL`[^d2-p3] |
| `Rail Submission Window` | Orvanta Express Rail window close | `18:00 CET` | `POL`[^d2-p3] |

# Post-Processing Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Unmatched Item Ageing` | Ageing limit (unmatched for more than) | `1 business day` | `RRA`[^d2-p3] |
| `Recall Window` | Recall window | `10 business days` (amendment to `15 business days` effective `2027-01-01`, not yet in force as of `2026-09-01`) | `RRA`[^d2-p3][^d4-p2] |
| `Daily Reporting Deadline` | Reporting deadline | `9:00 am CET` | `RRA`[^d2-p3] |

Related: [Northbridge Bank Outgoing Cross-Border Payment Process Overview](/overview/payment_process_overview.md) · [Error Codes](/reference/error_codes.md) · [Conflicts and Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d2-p2]: D2.pdf, p. 2
[^d2-p3]: D2.pdf, p. 3
[^d4-p1]: D4.pdf, p. 1
[^d4-p2]: D4.pdf, p. 2
[^d4-p3]: D4.pdf, p. 3
[^d4-p4]: D4.pdf, p. 4

---
type: Reference
title: "Reference: Controls Catalogue & Operational Circular 2026-07 Amendments"
description: "Complete phase control tables with footnotes [1]-[5] from D2.pdf and Operational Circular 2026-07 amendments as of 2026-09-01."
resource: "D2.pdf#page=2"
tags: [reference, controls, parameters, amendments, Circular-2026-07, footnotes]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d2-p1, resource: "D2.pdf#page=1", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p1, resource: "D4.pdf#page=1", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p4, resource: "D4.pdf#page=4", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Reference** · Controls Catalogue (`D2.pdf` v1.3) & Operational Circular 2026-07 Amendments (`D4.pdf`, as of `2026-09-01`)[^d2-p1][^d4-p1]

# Operational Circular 2026-07 Amendments (As of 2026-09-01)
Operational Circular 2026-07 is effective from `1 July 2026` (`2026-07-01`), unless a later effective date is shown against an individual change, and prevails over conflicting statements in `D1.pdf` v2.0, `D2.pdf` v1.3, and `D3.pdf` v1.1 from the effective date of the relevant change.[^d4-p1]

| Control | Parameter | Previous (Old) | New | Effective | Status as of 2026-09-01 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Cut-off Time Check` | `Standard cut-off` | `16:00 CET` | `15:30 CET` | `2026-07-01` | **In force** (`15:30 CET`); `Urgent cut-off` (`17:30 CET`) unchanged[^d4-p2][^d4-p3] |
| `Repair Queue SLA` | `Repair completion time` | `4 hours` | `3 hours` | `2026-07-01` | **In force** (`3 hours`)[^d4-p2] |
| `Recall Window` | `Customer recall acceptance window` | `10 business days` | `15 business days` | `2027-01-01` | **Not yet in force** (`10 business days` remains in force until `2027-01-01`; must not be applied early)[^d4-p2] |
| `AML Risk Score` (Annex A) | `AML review score ☒ manual compliance review at or above` | `70` | `65` | `2026-07-01` | **In force** (`65`)[^d4-p3][^d4-p4] |

- Implementation rules: Operational units must update local desk instructions, queue configurations and monitoring views from the effective date of each row; system parameter changes are deployed by owning system teams under standard change management; staff observing inconsistent behaviour after the effective date should raise an incident through usual operational channels; superseded values must not be used in new desk instructions, training material or customer communication after the change takes effect.[^d4-p2][^d4-p3]

# Controls by Process Phase (`D2.pdf` v1.3, with Active Amendments Noted)

## 2.1 Intake Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `NBX-pacs Schema Validation` | `Supported schema version` | `NBX-pacs 3.2` | `POL`[^d2-p2] |
| `Duplicate Detection` | `Duplicate window` | `72 hours` | `POL`[^d2-p2] |
| `Duplicate Detection` | `[5] Channel scope` | `See note` | `POL`[^d2-p2] |
| `Cut-off Time Check` | `Standard cut-off` | `4:00 pm CET` (superseded by `15:30 CET` effective `2026-07-01`) | `POL`[^d2-p2][^d4-p2] |
| `Cut-off Time Check` | `Urgent cut-off` | `17:30 CET` | `POL`[^d2-p2] |

- `[5]`: `Duplicate Detection is applied to the Northbridge Online channel only.` (Conflicts with `D1.pdf#page=7`; see `# Conflicts`).[^d2-p2]

## 2.2 Validation Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `IBAN and BIC Validation` | `—` | `—` | `POL`[^d2-p2] |
| `Beneficiary Bank Reachability` | `Maximum directory snapshot age` | `24 hours` | `POL`[^d2-p2] |
| `Debtor Account Status` | `—` | `—` | `POL`[^d2-p2] |
| `Balance and Daily Limit` | `Daily limit (maximum)` | `EUR 250k` | `PSV`[^d2-p2] |
| `[1] Four-Eyes Approval` | `Approval required above` | `25,000 EUR` | `PSV`[^d2-p2] |
| `[1] Four-Eyes Approval` | `Approver` | `PSV` | `PSV`[^d2-p2] |
| `[2] FX Rate Tolerance` | `Rate tolerance (maximum)` | `1.5%` | `POL`[^d2-p2] |

- `[1]`: `The four-eyes threshold applies to all outgoing cross-border payments.` (Conflicts with `D3.pdf#page=3` `EUR 20,000`; see `# Conflicts`).[^d2-p2]
- `[2]`: `An FX quote is valid for 15 minutes.`[^d2-p2]

## 2.3 Compliance Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Sanctions Screening Match` | `Potential-hit match score (at or above)` | `85` | `CO`[^d2-p3] |
| `Sanctions Screening Match` | `Release of potential hits` | `Potential sanctions hits are released only after manual review` (conflicts with `D3.pdf#page=8`) | `CO`[^d2-p3] |
| `AML Risk Score` | `Manual review score (at or above)` | `70` (superseded by `65` effective `2026-07-01`) | `CO`[^d2-p3][^d4-p4] |
| `PEP Enhanced Documentation` | `Enhanced documentation threshold (at or above)` | `USD 25,000` | `CO`[^d2-p3] |
| `Manual Review Time Limit` | `Review time limit` | `48 hours` | `CO`[^d2-p3] |

## 2.4 Repair Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Auto-Repair Confidence` | `Minimum confidence` | `90 percent` | `POL`[^d2-p3] |
| `[3] Repair Queue SLA` | `Protected fields` | `See note` (Repair completion time amended to `3 hours` effective `2026-07-01`) | `POL`[^d2-p3][^d4-p2] |
| `Customer Response Window` | `—` | `—` (`2 business days` in `D1.pdf#page=11` and `D3.pdf#page=4`) | `POL`[^d2-p3] |
| `Retry Limit` | `Maximum retries[4]` | `3` | `POL`[^d2-p3] |

- `[3]`: `Repairs must not change the following fields: amount, currency, debtor account.`[^d2-p3]
- `[4]`: `A payment may be re-validated at most 5 times.` (Conflicts with table value `3`; see `# Conflicts`).[^d2-p3]

## 2.5 Execution Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Rail Routing Threshold` | `High-value threshold (at or above)` | `EUR 150k` (conflicts with `D1.pdf#page=12` `EUR 100,000`) | `POL`[^d2-p3] |
| `Fee Cap` | `Fee cap per payment` | `EUR 75` | `PSV`[^d2-p3] |
| `Acknowledgement Timeout` | `Acknowledgement timeout` | `30 minutes` (conflicts with `D3.pdf#page=6` `45 minutes`) | `POL`[^d2-p3] |
| `Acknowledgement Timeout` | `Maximum retransmissions` | `2` | `POL`[^d2-p3] |
| `Rail Submission Window` | `Brindlemoor Batch Network window close` | `16:30 CET` | `POL`[^d2-p3] |
| `Rail Submission Window` | `Orvanta Express Rail window close` | `18:00 CET` | `POL`[^d2-p3] |

## 2.6 Post-processing Phase Controls
| Control | Parameter | Value | Owner |
| :--- | :--- | :--- | :--- |
| `Unmatched Item Ageing` | `Ageing limit (unmatched for more than)` | `1 business day` | `RRA`[^d2-p3] |
| `Recall Window` | `Recall window` | `10 business days` (`15 business days` effective `2027-01-01`, not yet in force) | `RRA`[^d2-p3][^d4-p2] |
| `Daily Reporting Deadline` | `Reporting deadline` | `9:00 am CET` | `RRA`[^d2-p3] |

# Conflicts

### Retry Limit (Table Value vs. Footnote [4])
- `D2.pdf#page=3`: Section 2.4 table row states `Retry Limit` -> `Maximum retries[4]` = `3`.[^d2-p3]
- `D2.pdf#page=3`: Section 2.4 footnote `[4]` states: "[4] A payment may be re-validated at most 5 times" (unresolved).[^d2-p3]

Related: [Overview](/overview/payment_processing_overview.md), [Intake & Validation](/phases/intake_and_validation.md), [Compliance](/phases/compliance.md), [Repair & Escalation](/phases/repair_and_escalation.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d2-p1]: D2.pdf, p. 1
[^d2-p2]: D2.pdf, p. 2
[^d2-p3]: D2.pdf, p. 3
[^d4-p1]: D4.pdf, p. 1
[^d4-p2]: D4.pdf, p. 2
[^d4-p3]: D4.pdf, p. 3
[^d4-p4]: D4.pdf, p. 4

---
type: Playbook
title: "Execution and Post-Processing Procedures"
description: "Procedures, fee schedule, rail windows, acknowledgement handling, reconciliation, returns/recalls, and reporting for Execution and Post-processing."
resource: "D1.pdf#page=12"
tags: [playbook, execution, post-processing, routing, fees, Orvanta, Brindlemoor, reconciliation, recall]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p12, resource: "D1.pdf#page=12", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p13, resource: "D1.pdf#page=13", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p14, resource: "D1.pdf#page=14", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p6, resource: "D3.pdf#page=6", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p7, resource: "D3.pdf#page=7", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Playbook** · Phases 5 & 6: Execution & Post-Processing[^d1-p12][^d1-p13]

# Phase 5: Execution
The Execution phase selects the rail, calculates the fees, submits the payment and monitors the acknowledgement from the rail.[^d1-p12]

## 5.1 Routing Selection
1. Determine the priority and the amount of the payment.[^d1-p12]
2. Look up the rails on which the beneficiary bank is reachable (`Northbridge Reach Directory` / `Railway Router`).[^d1-p12]
3. Select the rail according to the routing rule.[^d1-p12]
- **Control**: High-value threshold is `EUR 100,000` in Manual vs. `EUR 150k` in Reference (see Conflicts below).[^d1-p12][^d2-p3]
- **Outcomes**:
  - Condition: amount at or above the high-value threshold, or urgent priority -> Result: `Orvanta Express Rail` is selected and the payment continues with `Fee Calculation`.[^d1-p12]
  - Condition: amount below the high-value threshold and standard priority -> Result: `Brindlemoor Batch Network` is selected and the payment continues with `Fee Calculation`.[^d1-p12]
  - Condition: no eligible rail for the corridor -> Result: the payment is passed to `Escalation and Cancellation`.[^d1-p12]

## 5.2 Fee Calculation
1. Determine the rail fee for the selected rail.[^d1-p12]
2. Add the FX handling fee and the sender-pays surcharge where they apply.[^d1-p12]
3. Apply the fee cap and record the final fee on the payment.[^d1-p12]
- **Fee Schedule**:
  - `Brindlemoor Batch Network` rail fee: `EUR 12` when the payment is sent on that rail.[^d1-p12]
  - `Orvanta Express Rail` rail fee: `45 EUR` when the payment is sent on that rail.[^d1-p12]
  - FX handling fee: `EUR 10` for a payment that requires a currency conversion.[^d1-p12]
  - Sender-pays surcharge: `25 EUR` when the charge option is `SENDER`.[^d1-p12]
- **Control**: The total fee charged for a payment must not exceed `75 EUR` (`EUR 75`); higher calculated fees are reduced to the cap. The `Fee Cap` control is owned by the Payments Supervisor (`PSV`).[^d1-p12][^d2-p3]
- **Sequence**: `Fee Calculation` -> `Rail Submission`.[^d1-p12]

## 5.3 Rail Submission
1. Check that the submission window of the selected rail is still open.[^d1-p12]
2. Submit the payment to the rail.[^d1-p12]
3. Record the submission time on the payment.[^d1-p13]
- **Controls**: Submissions are accepted only until the daily submission window of the rail closes: `Brindlemoor Batch Network` closes at `16:30 CET`; `Orvanta Express Rail` closes at `18:00 CET` (`6:00 pm CET`).[^d1-p13][^d2-p3]
- **Sequence**: `Rail Submission` -> `Acknowledgement Monitoring`.[^d1-p13]

## 5.4 Acknowledgement Monitoring
1. Monitor the payment for an acknowledgement from the rail.[^d1-p13]
2. Record the acknowledgement on the payment when it arrives.[^d1-p13]
3. Where no acknowledgement arrives within the timeout, trigger a retransmission or an escalation.[^d1-p13]
- **Controls**: A rail acknowledgement must arrive within `30 minutes` (see Conflicts below for `45 minutes` in Runbook flowchart). A payment is retransmitted at most `2` times (`two times`).[^d1-p13][^d2-p3]
- **Outcomes**:
  - Condition: negative acknowledgement received (`PX-503`) -> Result: passed to `Auto-Repair`.[^d1-p13][^d3-p7]
  - Condition: no acknowledgement within the timeout and fewer than the maximum retransmissions made (`PX-504`) -> Result: retransmitted to the same rail through `Rail Submission`.[^d1-p13][^d3-p7]
  - Condition: no acknowledgement within the timeout and the maximum retransmissions made (`PX-505`) -> Result: passed to `Escalation and Cancellation`.[^d1-p13][^d3-p7]
- **Runbook Exception Checklist**: Read the acknowledgement outcome and error code; for a negative acknowledgement, copy the rail's reason into the case notes; check whether the payment has already been sent again and record each new submission; do not create a new payment for the same instruction while the original payment is still being monitored; raise questions about a specific acknowledgement through your line manager with the case reference and rail message attached.[^d3-p7]

# Phase 6: Post-Processing
The Post-processing phase confirms that every executed payment has settled as expected, handles returns and recalls, and reports on the activity of the business day.[^d1-p13]

## 6.1 Reconciliation
1. Load the settlement reports of both rails (`Ledgerlight Reconciliation`).[^d1-p13]
2. Match every executed payment against the settlement reports.[^d1-p13]
3. Compare the ledger amount with the settlement amount for every matched item.[^d1-p13]
4. Raise an investigation where required.[^d1-p13]
- **Control**: An item that remains unmatched for longer than `1 business day`, or a matched item whose ledger and settlement amounts differ, is opened as an investigation case. The `Unmatched Item Ageing` control is owned by the Reconciliation & Reporting Analyst (`RRA`).[^d1-p13]

## 6.2 Return and Recall Handling
1. Register the return or recall request on a case.[^d1-p13]
2. For a recall, check that the request is within the recall window.[^d1-p13]
3. Process the return or recall and update the ledger.[^d1-p13]
- **Control**: As of `2026-09-01`, a customer recall request is accepted only within `10 business days`, counted from the execution date. (Operational Circular 2026-07 amends `Recall Window` to `15 business days` effective `2027-01-01` — **NOT YET IN FORCE** as of `2026-09-01`; changes with a future effective date must not be applied early.)[^d1-p14][^d4-p2]
- **Sequence**: `Return and Recall Handling` -> `Payment Reporting`.[^d1-p14]

## 6.3 Payment Reporting
1. Collect the processing results of the business day (`Northbridge Reporting Hub`).[^d1-p14]
2. Produce the `Payment Activity Report`.[^d1-p14]
3. Publish the report to its recipients.[^d1-p14]
- **Control**: The `Payment Activity Report` for a business day must be published by `09:00 CET` (`9:00 am CET`) on the next business day.[^d1-p14][^d2-p3]

# Conflicts
### High-Value Threshold for Rail Routing
- `D1.pdf#page=12` (Section 8.1 Routing Selection): "Control: the high-value threshold for routing is EUR 100,000."[^d1-p12]
- `D2.pdf#page=3` (Section 2.5 Execution phase controls): `Rail Routing Threshold` — `High-value threshold (at or above)` = `EUR 150k`.[^d2-p3]
- This contradiction is unresolved; both values are reported without declaring a winner.[^d1-p12][^d2-p3]

### Acknowledgement Timeout
- `D1.pdf#page=13` (Section 8.4) and `D2.pdf#page=3` (Section 2.5): Rail acknowledgement timeout is `30 minutes`.[^d1-p13][^d2-p3]
- `D3.pdf#page=6` (Escalation flowchart): `Acknowledgement Monitoring [45 minutes]`.[^d3-p6]
- This contradiction is unresolved; both timeouts are reported without declaring a winner.[^d1-p13][^d2-p3][^d3-p6]

Related: [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md) · [Controls and Amendments](/reference/controls_and_amendments.md) · [Error Codes](/reference/error_codes.md) · [Conflicts and Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p12]: D1.pdf, p. 12
[^d1-p13]: D1.pdf, p. 13
[^d1-p14]: D1.pdf, p. 14
[^d2-p3]: D2.pdf, p. 3
[^d3-p6]: D3.pdf, p. 6
[^d3-p7]: D3.pdf, p. 7
[^d4-p2]: D4.pdf, p. 2

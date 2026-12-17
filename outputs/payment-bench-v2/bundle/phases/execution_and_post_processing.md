---
type: Playbook
title: "Phase 5 & 6 Playbook: Execution and Post-Processing"
description: "Procedures, fee schedule, rail windows, acknowledgement handling, reconciliation, recall window (10 business days in force), and daily reporting."
resource: "D1.pdf#page=12"
tags: [playbook, execution, post-processing, Orvanta, Brindlemoor, fees, reconciliation, recall]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p12, resource: "D1.pdf#page=12", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p13, resource: "D1.pdf#page=13", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p14, resource: "D1.pdf#page=14", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p6, resource: "D3.pdf#page=6", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p7, resource: "D3.pdf#page=7", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Playbook** · Phase 5 (Execution) & Phase 6 (Post-processing)[^d1-p12][^d1-p13]

# Phase 5: Execution Phase
Selects the rail, calculates the fees, submits the payment and monitors the acknowledgement from the rail.[^d1-p12]

## 8.1 Routing Selection
Purpose of Routing Selection: the rail on which the payment will be submitted is selected.[^d1-p12]
1. Determine the priority and the amount of the payment.[^d1-p12]
2. Look up the rails on which the beneficiary bank is reachable.[^d1-p12]
3. Select the rail according to the routing rule.[^d1-p12]
- Control: the high-value threshold for routing is `EUR 100,000` in `D1.pdf` (`EUR 150k` in `D2.pdf`; see `# Conflicts` below).[^d1-p12]
- Outcomes governed by this manual:
  - Condition: amount at or above the high-value threshold, or urgent priority. Result: `Orvanta Express Rail` is selected and the payment continues with `Fee Calculation`.[^d1-p12]
  - Condition: amount below the high-value threshold and standard priority. Result: `Brindlemoor Batch Network` is selected and the payment continues with `Fee Calculation`.[^d1-p12]
  - Condition: no eligible rail for the corridor. Result: the payment is passed to `Escalation and Cancellation`.[^d1-p12]

## 8.2 Fee Calculation
Purpose of Fee Calculation: the payment fee is calculated from the fee schedule and the fee cap is applied.[^d1-p12]
1. Determine the rail fee for the selected rail.[^d1-p12]
2. Add the FX handling fee and the sender-pays surcharge where they apply.[^d1-p12]
3. Apply the fee cap and record the final fee on the payment.[^d1-p12]
- **Fee schedule:**
  - `Brindlemoor Batch Network` rail fee: `EUR 12` when the payment is sent on that rail.[^d1-p12]
  - `Orvanta Express Rail` rail fee: `45 EUR` when the payment is sent on that rail.[^d1-p12]
  - FX handling fee: `EUR 10` for a payment that requires a currency conversion.[^d1-p12]
  - Sender-pays surcharge: `25 EUR` when the charge option is `SENDER`.[^d1-p12]
- Control: the total fee charged for a payment must not exceed `75 EUR`; higher calculated fees are reduced to the cap. The Fee Cap control is owned by the `Payments Supervisor`.[^d1-p12]
- Sequence: `Fee Calculation` -> `Rail Submission`.[^d1-p12]

## 8.3 Rail Submission
Purpose of Rail Submission: the payment is submitted to the selected rail within its submission window.[^d1-p12]
1. Check that the submission window of the selected rail is still open.[^d1-p12]
2. Submit the payment to the rail.[^d1-p12]
3. Record the submission time on the payment.[^d1-p13]
- Controls: submissions are accepted only until the daily submission window of the rail closes. `Brindlemoor Batch Network` window closes at `16:30 CET`. `Orvanta Express Rail` window closes at `6:00 pm CET` (`18:00 CET`).[^d1-p13][^d2-p3]
- Sequence: after `Rail Submission` comes `Acknowledgement Monitoring`.[^d1-p13]

## 8.4 Acknowledgement Monitoring & Runbook Exceptions
Purpose of Acknowledgement Monitoring: waits for the rail acknowledgement and reacts to negative or missing acknowledgements.[^d1-p13]
1. Monitor the payment for an acknowledgement from the rail.[^d1-p13]
2. Record the acknowledgement on the payment when it arrives.[^d1-p13]
3. Where no acknowledgement arrives within the timeout, trigger a retransmission or an escalation.[^d1-p13]
- Controls: a rail acknowledgement must arrive within `30 minutes` (see `# Conflicts` below for `45 minutes` in `D3.pdf#page=6`). A payment is retransmitted at most `two times` (`2`).[^d1-p13][^d2-p3]
- Outcomes governed by this manual:
  - Condition: negative acknowledgement received. Result: the payment is passed to `Auto-Repair`.[^d1-p13]
  - Condition: no acknowledgement within the timeout and fewer than the maximum retransmissions made. Result: the payment is retransmitted to the rail through `Rail Submission`.[^d1-p13]
  - Condition: no acknowledgement within the timeout and the maximum retransmissions made. Result: the payment is passed to `Escalation and Cancellation`.[^d1-p13]
- **Runbook Section 5 (Acknowledgement outcomes, checklist & communication):**
  - `Outcome negative acknowledgement received`: the payment is routed to `Auto-Repair`.[^d3-p7]
  - `Outcome no acknowledgement within the timeout and fewer than the maximum retransmissions made`: the payment is sent again in the `Rail Submission` step.[^d3-p7]
  - `Outcome no acknowledgement within the timeout and the maximum retransmissions made`: the payment is passed to `Escalation and Cancellation`.[^d3-p7]
  - Read the acknowledgement outcome and the error code on the case.[^d3-p7]
  - For a negative acknowledgement, read the reason given by the rail and copy it into the case notes, so that the repair operator can see it.[^d3-p7]
  - Check whether the payment has already been sent again, and record each new submission in the case notes.[^d3-p7]
  - Do not create a new payment for the same instruction while the original payment is still being monitored.[^d3-p7]
  - Questions about a specific acknowledgement are raised through your line manager, with the case reference and the rail message attached to the case.[^d3-p7]
  - Error codes: `PX-503` (`Negative acknowledgement from the rail`), `PX-504` (`No acknowledgement within the acknowledgement timeout`), `PX-505` (`Maximum retransmissions reached without acknowledgement`).[^d3-p7]

# Phase 6: Post-processing Phase
Confirms that every executed payment has settled as expected, handles returns and recalls, and reports on the activity of the business day.[^d1-p13]

## 9.1 Reconciliation
Purpose of Reconciliation: executed payments are matched against the rail settlement reports, and unmatched items are investigated.[^d1-p13]
1. Load the settlement reports of both rails.[^d1-p13]
2. Match every executed payment against the settlement reports.[^d1-p13]
3. Compare the ledger amount with the settlement amount for every matched item.[^d1-p13]
4. Raise an investigation where required.[^d1-p13]
- Control: an item that remains unmatched for longer than `1 business day`, or a matched item whose ledger and settlement amounts differ, is opened as an investigation case. The Unmatched Item Ageing control is owned by the `Reconciliation & Reporting Analyst`.[^d1-p13]

## 9.2 Return and Recall Handling
Purpose of Return and Recall Handling: returns from beneficiary banks and customer recall requests are processed.[^d1-p13]
1. Register the return or recall request on a case.[^d1-p13]
2. For a recall, check that the request is within the recall window.[^d1-p13]
3. Process the return or recall and update the ledger.[^d1-p13]
- Control (as of `2026-09-01`): a customer recall request is accepted only within `10 business days`, counted from the execution date. Operational Circular 2026-07 amends `Recall Window` to `15 business days` effective `2027-01-01`; because that effective date is in the future as of `2026-09-01`, `10 business days` remains in force and the new value must not be applied early.[^d1-p14][^d4-p2]
- Sequence: `Return and Recall Handling` -> `Payment Reporting`.[^d1-p14]

## 9.3 Payment Reporting
Purpose of Payment Reporting: the daily `Payment Activity Report` is produced.[^d1-p14]
1. Collect the processing results of the business day.[^d1-p14]
2. Produce the `Payment Activity Report`.[^d1-p14]
3. Publish the report to its recipients.[^d1-p14]
- Control: the `Payment Activity Report` for a business day must be published by `09:00 CET` (`9:00 am CET`) on the next business day.[^d1-p14][^d2-p3]

# Conflicts

### Rail Routing High-Value Threshold
- `D1.pdf#page=12`: Section 8.1 states: "the high-value threshold for routing is EUR 100,000."[^d1-p12]
- `D2.pdf#page=3`: Section 2.5 lists `Rail Routing Threshold` -> `High-value threshold (at or above)` = `EUR 150k` (unresolved).[^d2-p3]

### Acknowledgement Timeout
- `D1.pdf#page=13`: Section 8.4 states: "a rail acknowledgement must arrive within 30 minutes."[^d1-p13]
- `D2.pdf#page=3`: Section 2.5 lists `Acknowledgement Timeout` = `30 minutes`.[^d2-p3]
- `D3.pdf#page=6`: The escalation flowchart shows `Acknowledgement Monitoring [45 minutes]` (unresolved).[^d3-p6]

Related: [End-to-End Process Flow](/architecture/payment_process_flow.md), [Repair & Escalation](/phases/repair_and_escalation.md), [Controls & Amendments](/reference/controls_and_amendments.md), [Error Codes Reference](/reference/error_codes.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p12]: D1.pdf, p. 12
[^d1-p13]: D1.pdf, p. 13
[^d1-p14]: D1.pdf, p. 14
[^d2-p3]: D2.pdf, p. 3
[^d3-p6]: D3.pdf, p. 6
[^d3-p7]: D3.pdf, p. 7
[^d4-p2]: D4.pdf, p. 2

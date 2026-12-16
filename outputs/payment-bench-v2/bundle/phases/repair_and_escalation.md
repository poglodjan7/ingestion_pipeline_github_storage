---
type: Playbook
title: "Phase 4 Playbook: Repair, Customer Contact, Retry & Escalation"
description: "Procedures, SLAs (amended 3 hours Repair Queue SLA), runbook checklists, shift handover, and escalation flowchart for Repair phase."
resource: "D1.pdf#page=11"
tags: [playbook, repair, auto-repair, manual-repair, customer-contact, retry, escalation, PX-401, PX-406]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p11, resource: "D1.pdf#page=11", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p12, resource: "D1.pdf#page=12", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p13, resource: "D1.pdf#page=13", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p1, resource: "D3.pdf#page=1", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p2, resource: "D3.pdf#page=2", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p4, resource: "D3.pdf#page=4", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p5, resource: "D3.pdf#page=5", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p6, resource: "D3.pdf#page=6", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Playbook** · Phase 4: Repair Phase & Payments Operations Runbook[^d1-p11][^d3-p1]

# Phase 4: Repair Phase Procedures
Corrects payments that could not pass validation or that were refused by a rail, and ends unresolved payments in a controlled way.[^d1-p11]

## 7.1 Auto-Repair
Purpose of Auto-Repair: the auto-repair engine proposes a correction and applies it if its confidence is high enough.[^d1-p11]
1. Generate a repair proposal for the failed payment.[^d1-p11]
2. Compare the confidence of the proposal with the minimum confidence.[^d1-p11]
3. Apply the proposal and record it on the payment where the confidence is sufficient.[^d1-p11]
- Control: an automatic repair is applied only if its confidence is at or above `90%` (`90 percent`).[^d1-p11][^d3-p3]

## 7.2 Manual Repair Queue
Purpose of Manual Repair Queue: a `Repair Desk Specialist` corrects the payment data from the repair queue.[^d1-p11]
1. Take the next open payment from the repair queue.[^d1-p11]
2. Analyse the cause of the failure using the error code recorded on the payment.[^d1-p11]
3. Correct the payment data, leaving the protected fields untouched.[^d1-p11]
4. Document the correction on the case.[^d1-p11]
- Controls (as of `2026-09-01`):
  - **Repair Queue SLA:** A payment in the manual repair queue must be repaired within `3 hours` (amended effective `2026-07-01` by Operational Circular 2026-07, superseding `4 hours` in `D1.pdf` and `240 minutes` in `D3.pdf`).[^d4-p2][^d1-p11][^d3-p3]
  - **Protected fields:** Repairs must not change the protected fields, which are: `amount`, `currency`, `debtor account`.[^d1-p11]

## 7.3 Customer Contact
Purpose of Customer Contact: the customer is contacted for missing information or funding.[^d1-p11]
1. Contact the customer through the agreed contact channel and explain what is needed.[^d1-p11]
2. Record the time of first contact on the case.[^d1-p11]
3. Record the customer's answer on the case when it is received.[^d1-p11]
- Control: the customer must respond within `2 business days` after first contact.[^d1-p11]

## 7.4 Retry Re-validation
Purpose of Retry Re-validation: the repaired payment is resubmitted to validation if the retry limit has not been reached.[^d1-p11]
1. Check the retry count of the payment against the retry limit.[^d1-p11]
2. Resubmit the payment to validation and increase the retry count.[^d1-p11]
- The retry limit is maintained in the Error Code & Controls Reference (see `# Conflicts` below: `3` vs `5`).[^d1-p11][^d2-p3]

## 7.5 Escalation and Cancellation
Purpose of Escalation and Cancellation: the `Payments Operations Lead` reviews the unresolved payment, cancels it and has the customer notified.[^d1-p11]
1. Review the case history and confirm that the payment cannot be completed.[^d1-p12]
2. Cancel the payment.[^d1-p12]
3. Arrange for the customer to be notified of the cancellation and its reason.[^d1-p12]

# Operator Rules, Shift Handover & Checklists (Runbook)

## General Rules & Audit Trail
- Work only on cases that are assigned to you, and keep the case status current at all times.[^d3-p1]
- Record every action, decision and customer interaction in the case notes, in plain and factual language, so that a colleague can take over the case without asking you.[^d3-p1]
- Never change payment data outside the case management tools, and never ask a colleague to make a change on your behalf without recording it.[^d3-p1]
- If a situation is not covered by this runbook, stop and raise it with your line manager before you act.[^d3-p1]
- Case notes are read by colleagues, line managers, internal audit, and customer complaints teams; write them complete, accurate, free of opinion and free of abbreviations that a reader outside the team would not understand.[^d3-p2]

## Shift Handover
- Bring the case notes up to date before you hand over, including the last action taken and the next action expected.[^d3-p2]
- List open cases whose limits are close to being reached, so that the next operator can work them first.[^d3-p2]
- Mention any case where you are waiting for an answer from the customer, from a colleague or from another team.[^d3-p2]
- Do not hand over a case in the middle of a correction: either complete the correction and record it, or leave the payment data unchanged and describe what you intended to do.[^d3-p2]

## Manual Repair Checklist & Quality of Repairs
- Open the case and identify the error code and its meaning, for example `PX-207` (note conflict in `# Conflicts` below).[^d3-p3]
- Read the case notes and the history of earlier repairs, so that you do not repeat a correction that has already been tried.[^d3-p3]
- Check whether the payment requires four-eyes approval (`EUR 20,000` in Runbook vs `EUR 25,000` in Manual/Reference; see `# Conflicts` below); confirm that the approval is in place where it applies.[^d3-p3]
- Confirm that the correction you intend to make is a repair as defined in Annex A, and that it does not touch a protected field.[^d3-p3]
- Make the correction in the case management tool, and record the old and new values in the case notes.[^d3-p3]
- Save the case and check that its status reflects the action you have taken.[^d3-p3]
- **Quality of repairs:** A good repair is minimal, documented and reversible. Correct only the data that caused the failure, use the information that is already on the case or that has been confirmed by the customer, and write down why the correction is right. If you are not sure that a correction is a repair rather than a change to the payment instruction, do not make it; ask your line manager.[^d3-p3]
- **Repair error codes:** `PX-401` (`Auto-repair confidence below the minimum`), `PX-402` (`Repair queue SLA breached`, handling SLA `60 minutes`), `PX-406` (`Repair would change a protected field`).[^d3-p3]

## Customer Contact Checklist & Communication Standards
- Check that the case notes state precisely which information or funding is needed, and why.[^d3-p4]
- Contact the customer through the channel recorded on the customer profile, and record the date and time of the contact in the case.[^d3-p4]
- Explain to the customer what is needed and by when. The customer must respond within `2 business days`.[^d3-p4]
- Record the customer's answer, or the absence of an answer, in the case notes.[^d3-p4]
- Do not give the customer any assurance about the execution date of the payment.[^d3-p4]
- Write to customers in plain language and avoid internal terms such as step names or error codes. Do not disclose why a payment was stopped beyond what is needed to obtain the missing information. Where the customer disputes the request, record the dispute in the case notes and inform your line manager.[^d3-p4]
- **Customer contact error code:** `PX-403` (`No customer response within the response window`, handling SLA `1 business day`).[^d3-p4]

## Retry & Escalation Checklists
- **Retry decision:** Condition `retry_count` below the retry limit -> resubmitted to `IBAN and BIC Validation`; condition `retry_count` has reached the retry limit -> passed to `Escalation and Cancellation`. Do not try to work around the retry limit, for example by closing the case and opening a new one for the same payment.[^d3-p5]
- **Escalation checklist:** Make sure that the case notes summarise the problem, every repair attempt and every customer contact; attach any customer correspondence to the case; set the case status to escalated and do not make further changes to the payment.[^d3-p5]
- **Error codes for retry and escalation:** `PX-404` (`Retry limit reached`), `PX-405` (`Payment cancelled after escalation`), `PX-501` (`No eligible rail for the corridor`).[^d3-p5]

# Repair and Escalation Flowchart

```mermaid
flowchart TD
    subgraph Payments_Operations_Analyst["Payments Operations Analyst"]
        GW_Ack{"Acknowledgement status?"}
        ToReconciliation["to Reconciliation"]
        RailSubmission["Rail Submission"]
        AckMonitoring["Acknowledgement Monitoring [45 minutes]"]
    end

    subgraph Repair_Desk_Specialist["Repair Desk Specialist"]
        FromReachability["from decision after Beneficiary Bank Reachability"]
        FromIBAN["from decision after IBAN and BIC Validation"]
        AutoRepair["Auto-Repair"]
        GW_AutoRepair{"Auto-repair confidence?"}
        ManualRepairQueue["Manual Repair Queue"]
        GW_ManualRepair{"Manual repair outcome?"}
        RetryRevalidation["Retry Re-validation"]
        GW_Retry{"Retry count?"}
        ToIBAN["to IBAN and BIC Validation"]
    end

    subgraph Client_Service_Representative["Client Service Representative"]
        GW_CustomerResponse{"Customer response received?"}
        CustomerContact["Customer Contact"]
    end

    subgraph Payments_Operations_Lead["Payments Operations Lead"]
        FromRouting["from decision after Routing Selection"]
        EscalationCancellation["Escalation and Cancellation"]
        End_Cancelled(("Payment escalated and cancelled"))
    end

    AckMonitoring --> GW_Ack
    GW_Ack --> ToReconciliation
    GW_Ack -.->|"no acknowledgement within the timeout and fewer than the maximum retransmissions made [Acknowledgement retransmission loop]"| RailSubmission
    RailSubmission --> AckMonitoring
    GW_Ack -->|"no acknowledgement within the timeout and the maximum retransmissions made"| EscalationCancellation
    GW_Ack -->|"negative acknowledgement received"| AutoRepair

    FromReachability --> AutoRepair
    FromIBAN --> AutoRepair
    AutoRepair --> GW_AutoRepair
    GW_AutoRepair -->|"auto-repair confidence below the minimum"| ManualRepairQueue
    GW_AutoRepair -->|"auto-repair confidence at or above the minimum"| RetryRevalidation

    ManualRepairQueue --> GW_ManualRepair
    GW_ManualRepair -->|"information from the customer is required"| CustomerContact
    GW_ManualRepair -->|"repair would change a protected field"| EscalationCancellation
    GW_ManualRepair -->|"payment repaired by the Repair Desk Specialist"| RetryRevalidation

    CustomerContact --> GW_CustomerResponse
    GW_CustomerResponse -.->|"customer responded within the response window"| ManualRepairQueue
    GW_CustomerResponse -->|"no customer response within the response window"| EscalationCancellation

    RetryRevalidation --> GW_Retry
    GW_Retry -->|"retry_count has reached the retry limit"| EscalationCancellation
    GW_Retry -.->|"retry_count below the retry limit"| ToIBAN

    FromRouting --> EscalationCancellation
    EscalationCancellation --> End_Cancelled
```

<!-- okf:mermaid-transitions:start -->
- Acknowledgement Monitoring [45 minutes -> no acknowledgement within the timeout and fewer than the maximum retransmissions made -> Rail Submission[^d1-p9]
- Rail Submission -> Acknowledgement Monitoring [45 minutes[^d1-p9]
- Acknowledgement Monitoring [45 minutes -> no acknowledgement within the timeout and the maximum retransmissions made -> Escalation and Cancellation[^d1-p9]
- Acknowledgement Monitoring [45 minutes -> negative acknowledgement received -> Auto-Repair[^d1-p9]
- Auto-Repair -> auto-repair confidence at or above the minimum -> Retry Re-validation[^d1-p9]
- Manual Repair Queue -> information from the customer is required -> Customer Contact[^d1-p9]
- Manual Repair Queue -> payment repaired by the Repair Desk Specialist -> Retry Re-validation[^d1-p9]
- Customer Contact -> customer responded within the response window -> Manual Repair Queue[^d1-p9]
- Retry Re-validation -> retry_count has reached the retry limit -> Escalation and Cancellation[^d1-p9]
- Retry Re-validation -> retry_count below the retry limit -> to IBAN and BIC Validation[^d1-p9]
<!-- okf:mermaid-transitions:end -->


Caption: Figure: Escalation flowchart for repair and acknowledgement exceptions.[^d3-p6]

# Conflicts

### Four-Eyes Approval Threshold
- `D3.pdf#page=3`: Section 2.2 states: "four-eyes approval is required when the amount exceeds EUR 20,000."[^d3-p3]
- `D1.pdf#page=9`: Section 5.4 states: "Four-eyes approval is required for payments above EUR 25,000" (and `D2.pdf#page=2` states `25,000 EUR`) (unresolved).[^d1-p9]

### Retry Limit (Maximum Retries vs. Maximum Re-validations)
- `D2.pdf#page=3`: Section 2.4 table row states `Retry Limit` -> `Maximum retries[4]` = `3`.[^d2-p3]
- `D2.pdf#page=3`: Section 2.4 footnote `[4]` states: "[4] A payment may be re-validated at most 5 times" (unresolved).[^d2-p3]

### PX-207 Error Code Meaning
- `D2.pdf#page=5`: Section 3.2 defines `PX-207` as `Beneficiary account closed`.[^d2-p5]
- `D3.pdf#page=3`: Section 2.2 refers to `PX-207 (Duplicate payment)` (unresolved).[^d3-p3]

### Acknowledgement Timeout
- `D1.pdf#page=13`: Section 8.4 states: "a rail acknowledgement must arrive within 30 minutes" (and `D2.pdf#page=3` states `30 minutes`).[^d1-p13]
- `D3.pdf#page=6`: The escalation flowchart shows `Acknowledgement Monitoring [45 minutes]` (unresolved).[^d3-p6]

Related: [End-to-End Process Flow](/architecture/payment_process_flow.md), [Execution & Post-Processing](/phases/execution_and_post_processing.md), [Controls & Amendments](/reference/controls_and_amendments.md), [Error Codes Reference](/reference/error_codes.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p9]: D1.pdf, p. 9
[^d1-p11]: D1.pdf, p. 11
[^d1-p12]: D1.pdf, p. 12
[^d1-p13]: D1.pdf, p. 13
[^d2-p3]: D2.pdf, p. 3
[^d2-p5]: D2.pdf, p. 5
[^d3-p1]: D3.pdf, p. 1
[^d3-p2]: D3.pdf, p. 2
[^d3-p3]: D3.pdf, p. 3
[^d3-p4]: D3.pdf, p. 4
[^d3-p5]: D3.pdf, p. 5
[^d3-p6]: D3.pdf, p. 6
[^d4-p2]: D4.pdf, p. 2

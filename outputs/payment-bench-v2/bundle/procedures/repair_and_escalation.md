---
type: Playbook
title: "Repair, Customer Contact, Retry, and Escalation Procedures"
description: "Procedures, operator checklists, shift handover rules, escalation flowchart, and controls for the Repair phase."
resource: "D1.pdf#page=11"
tags: [playbook, repair, auto-repair, manual-repair, customer-contact, retry, escalation, protected-fields]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p11, resource: "D1.pdf#page=11", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p12, resource: "D1.pdf#page=12", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p13, resource: "D1.pdf#page=13", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p1, resource: "D3.pdf#page=1", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p2, resource: "D3.pdf#page=2", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p4, resource: "D3.pdf#page=4", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p5, resource: "D3.pdf#page=5", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p6, resource: "D3.pdf#page=6", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Playbook** · Phase 4: Repair, Customer Contact, Retry & Escalation[^d1-p11][^d3-p1]

The Repair phase corrects payments that could not pass validation or that were refused by a rail, and it ends unresolved payments in a controlled way.[^d1-p11]

# 1. General Case Work, Handover, and Audit Trail (Runbook)
- **General rules**: Work only on cases assigned to you; keep case status current at all times; record every action, decision and customer interaction in the case notes in plain and factual language; never change payment data outside the case management tools; if a situation is not covered by the runbook, stop and raise it with your line manager before acting.[^d3-p1]
- **Shift handover**: Bring case notes up to date before handover (last action taken and next action expected); list open cases whose limits are close to being reached; mention any case waiting for an answer from the customer, a colleague, or another team; do not hand over a case in the middle of a correction.[^d3-p2]
- **Records and audit trail**: Case notes are read by colleagues, line managers, internal audit, and customer complaint teams; write them complete, accurate, free of opinion, and free of abbreviations that an external reader would not understand.[^d3-p2]

# 2. Auto-Repair
1. Generate a repair proposal for the failed payment (`Mendwell Auto-Repair Engine`).[^d1-p11]
2. Compare the confidence of the proposal with the minimum confidence.[^d1-p11]
3. Apply the proposal and record it on the payment where the confidence is sufficient.[^d1-p11]
- **Control**: An automatic repair is applied only if its confidence is at or above `90%` (`90 percent`).[^d1-p11][^d3-p3] When a case reaches the operator, read the confidence score shown as part of the case history.[^d3-p3]

# 3. Manual Repair Queue
1. Take the next open payment from the repair queue (`Casework Board`).[^d1-p11]
2. Analyse the cause of the failure using the error code recorded on the payment.[^d1-p11]
3. Correct the payment data, leaving the protected fields untouched.[^d1-p11]
4. Document the correction on the case.[^d1-p11]
- **Controls**:
  - As of `2026-09-01`, a payment in the `Manual Repair Queue` must be repaired within `3 hours` (amended from `4 hours` / `240 minutes` effective `2026-07-01` by Operational Circular 2026-07).[^d1-p11][^d3-p3][^d4-p2]
  - Repairs must not change the protected fields: `amount`, `currency`, `debtor account`.[^d1-p11][^d2-p3]
- **Runbook Checklist & Quality**:
  - Open the case and identify the error code and its meaning (see Conflicts below for `PX-207`).[^d3-p3]
  - Read the case notes and the history of earlier repairs so you do not repeat a correction that has already been tried.[^d3-p3]
  - Check whether the payment requires four-eyes approval (see Conflicts below for `EUR 25,000` vs `EUR 20,000`) and confirm approval is in place where it applies.[^d3-p3]
  - Confirm the correction is a repair as defined in Annex A and does not touch a protected field.[^d3-p3]
  - Make the correction in the case management tool, record old and new values in the case notes, save, and check status.[^d3-p3]
  - A good repair is minimal, documented, and reversible; if unsure whether a correction is a repair rather than a change to the payment instruction, ask your line manager.[^d3-p3]
- **Repair Error Codes**: `PX-401` (Route to repair -> `Manual Repair Queue`), `PX-402` (Escalate; SLA `1 hour` / `60 minutes`), `PX-406` (Escalate -> `Escalation and Cancellation`).[^d3-p3]

# 4. Customer Contact
1. Contact the customer (`Client Service Representative`) through the agreed contact channel recorded on the customer profile and explain what is needed.[^d1-p11][^d3-p4]
2. Record the time of first contact on the case.[^d1-p11][^d3-p4]
3. Record the customer's answer (or absence of an answer) on the case when received.[^d1-p11][^d3-p4]
- **Control**: The customer must respond within `2 business days` after first contact.[^d1-p11][^d3-p4]
- **Communication Standards**: Do not give the customer any assurance about the execution date of the payment; write in plain language avoiding internal terms such as step names or error codes; do not disclose why a payment was stopped beyond what is needed to obtain the missing information; record any customer dispute in the case notes and inform your line manager.[^d3-p4]
- **Error code**: `PX-403` — No customer response within the response window. Handling: `Escalate (next step: Escalation and Cancellation)`. Handling SLA: `1 business day`.[^d3-p4]

# 5. Retry Re-validation
1. Check the `retry_count` of the payment against the retry limit.[^d1-p11][^d3-p5]
2. If `retry_count` is below the retry limit, resubmit the payment to `IBAN and BIC Validation` and increase `retry_count`.[^d1-p11][^d3-p5]
3. If `retry_count` has reached the retry limit, pass the payment to `Escalation and Cancellation`.[^d3-p5]
- Do not try to work around the retry limit, for example by closing the case and opening a new one for the same payment.[^d3-p5]
- See Conflicts below for the retry limit (`3` vs `5`).[^d2-p3]

# 6. Escalation and Cancellation
The Payments Operations Lead (`POL`) is accountable for `Escalation and Cancellation`.[^d3-p5]
1. Review the case history and confirm that the payment cannot be completed.[^d1-p12]
2. Ensure case notes summarise the problem, every repair attempt, and every customer contact; attach any customer correspondence; set case status to escalated and do not make further changes to the payment.[^d3-p5]
3. Cancel the payment and arrange for the customer to be notified of the cancellation and its reason.[^d1-p12]
- **Error codes**: `PX-404` (Retry limit reached -> Escalate), `PX-405` (Payment cancelled after escalation -> Cancel and notify the customer), `PX-501` (No eligible rail for the corridor -> Escalate).[^d3-p5]

# 7. Escalation Flowchart (Runbook)
```mermaid
flowchart TD
    subgraph Payments_Operations_Analyst["Payments Operations Analyst"]
        GW_Ack{"Acknowledgement outcome?"}
        To_Reconciliation["to Reconciliation"]
        Rail_Submission["Rail Submission"]
        Ack_Monitoring["Acknowledgement Monitoring [45 minutes]"]
    end

    subgraph Repair_Desk_Specialist["Repair Desk Specialist"]
        From_BBR["from decision after Beneficiary Bank Reachability"]
        From_IBAN_BIC["from decision after IBAN and BIC Validation"]
        Auto_Repair["Auto-Repair"]
        GW_AutoRepair{"Auto-repair confidence?"}
        Manual_Repair_Queue["Manual Repair Queue"]
        GW_ManualRepair{"Manual repair outcome?"}
        Retry_Revalidation["Retry Re-validation"]
        GW_Retry{"Retry limit reached?"}
        To_IBAN_BIC["to IBAN and BIC Validation"]
    end

    subgraph Client_Service_Representative["Client Service Representative"]
        GW_Customer{"Customer responded?"}
        Customer_Contact["Customer Contact"]
    end

    subgraph Payments_Operations_Lead["Payments Operations Lead"]
        From_Routing["from decision after Routing Selection"]
        Escalation_Cancellation["Escalation and Cancellation"]
        End_Cancelled(("Payment cancelled"))
    end

    Rail_Submission --> Ack_Monitoring
    Ack_Monitoring --> GW_Ack
    GW_Ack --> To_Reconciliation
    GW_Ack -.->|"no acknowledgement within the timeout and fewer than the maximum retransmissions made [Acknowledgement retransmission loop]"| Rail_Submission
    GW_Ack -->|"no acknowledgement within the timeout and the maximum retransmissions made"| Escalation_Cancellation
    GW_Ack -->|"negative acknowledgement received"| Auto_Repair

    From_BBR --> Auto_Repair
    From_IBAN_BIC --> Auto_Repair
    Auto_Repair --> GW_AutoRepair
    GW_AutoRepair -->|"auto-repair confidence below the minimum"| Manual_Repair_Queue
    GW_AutoRepair -->|"auto-repair confidence at or above the minimum"| Retry_Revalidation

    Manual_Repair_Queue --> GW_ManualRepair
    GW_ManualRepair -->|"information from the customer is required"| Customer_Contact
    GW_ManualRepair -->|"repair would change a protected field"| Escalation_Cancellation
    GW_ManualRepair -->|"payment repaired by the Repair Desk Specialist"| Retry_Revalidation

    Customer_Contact --> GW_Customer
    GW_Customer -.->|"customer responded within the response window"| Manual_Repair_Queue
    GW_Customer -->|"no customer response within the response window"| Escalation_Cancellation

    Retry_Revalidation --> GW_Retry
    GW_Retry -->|"retry_count has reached the retry limit"| Escalation_Cancellation
    GW_Retry -.->|"retry_count below the retry limit"| To_IBAN_BIC

    From_Routing --> Escalation_Cancellation
    Escalation_Cancellation --> End_Cancelled
```

<!-- okf:mermaid-transitions:start -->
- Rail Submission -> Acknowledgement Monitoring [45 minutes[^d3-p6]
- Acknowledgement Monitoring [45 minutes -> no acknowledgement within the timeout and fewer than the maximum retransmissions made -> Rail Submission[^d3-p6]
- Acknowledgement Monitoring [45 minutes -> no acknowledgement within the timeout and the maximum retransmissions made -> Escalation and Cancellation[^d3-p6]
- Acknowledgement Monitoring [45 minutes -> negative acknowledgement received -> Auto-Repair[^d3-p6]
- Auto-Repair -> auto-repair confidence below the minimum -> Manual Repair Queue[^d3-p6]
- Auto-Repair -> auto-repair confidence at or above the minimum -> Retry Re-validation[^d3-p6]
- Manual Repair Queue -> information from the customer is required -> Customer Contact[^d3-p6]
- Manual Repair Queue -> repair would change a protected field -> Escalation and Cancellation[^d3-p6]
- Manual Repair Queue -> payment repaired by the Repair Desk Specialist -> Retry Re-validation[^d3-p6]
- Customer Contact -> customer responded within the response window -> Manual Repair Queue[^d3-p6]
- Retry Re-validation -> retry_count has reached the retry limit -> Escalation and Cancellation[^d3-p6]
- Retry Re-validation -> retry_count below the retry limit -> to IBAN and BIC Validation[^d3-p6]
<!-- okf:mermaid-transitions:end -->


[^d3-p6]

# Conflicts
### Retry Limit (Maximum Retries vs. Maximum Re-validations)
- `D2.pdf#page=3` (Section 2.4 Repair phase controls, table row): `Retry Limit` — `Maximum retries[4]` = `3`.[^d2-p3]
- `D2.pdf#page=3` (Section 2.4, footnote `[4]`): "`[4]` A payment may be re-validated at most 5 times."[^d2-p3]
- This discrepancy is unresolved; both values are reported without declaring a winner.[^d2-p3]

### Four-Eyes Approval Threshold
- `D1.pdf#page=9` and `D2.pdf#page=2`: Four-eyes approval is required above `EUR 25,000` (`25,000 EUR`).[^d1-p9][^d2-p2]
- `D3.pdf#page=3` (Section 2.2 Manual repair): Four-eyes approval is required when the amount exceeds `EUR 20,000`.[^d3-p3]
- This contradiction is unresolved; both thresholds are reported without declaring a winner.[^d1-p9][^d2-p2][^d3-p3]

### Error Code PX-207 Meaning
- `D2.pdf#page=5` (Section 3.2): `PX-207` means `Beneficiary account closed`.[^d2-p5]
- `D3.pdf#page=3` (Section 2.2): States `PX-207 (Duplicate payment)`.[^d3-p3]
- This contradiction is unresolved; both meanings are reported without declaring a winner.[^d2-p5][^d3-p3]

### Acknowledgement Timeout
- `D1.pdf#page=13` and `D2.pdf#page=3`: Rail acknowledgement timeout is `30 minutes`.[^d1-p13][^d2-p3]
- `D3.pdf#page=6` (Escalation flowchart): `Acknowledgement Monitoring [45 minutes]`.[^d3-p6]
- This contradiction is unresolved; both timeouts are reported without declaring a winner.[^d1-p13][^d2-p3][^d3-p6]

Related: [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md) · [Controls and Amendments](/reference/controls_and_amendments.md) · [Error Codes](/reference/error_codes.md) · [Conflicts and Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p9]: D1.pdf, p. 9
[^d1-p11]: D1.pdf, p. 11
[^d1-p12]: D1.pdf, p. 12
[^d1-p13]: D1.pdf, p. 13
[^d2-p2]: D2.pdf, p. 2
[^d2-p3]: D2.pdf, p. 3
[^d2-p5]: D2.pdf, p. 5
[^d3-p1]: D3.pdf, p. 1
[^d3-p2]: D3.pdf, p. 2
[^d3-p3]: D3.pdf, p. 3
[^d3-p4]: D3.pdf, p. 4
[^d3-p5]: D3.pdf, p. 5
[^d3-p6]: D3.pdf, p. 6
[^d4-p2]: D4.pdf, p. 2

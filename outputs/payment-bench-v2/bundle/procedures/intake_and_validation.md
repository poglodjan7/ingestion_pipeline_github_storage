---
type: Playbook
title: "Intake and Validation Procedures"
description: "Step-by-step procedures, controls, and outcomes for the Intake and Validation phases of outgoing cross-border payments."
resource: "D1.pdf#page=7"
tags: [playbook, intake, validation, NBX-pacs, cut-off, IBAN, BIC, four-eyes, FX]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p7, resource: "D1.pdf#page=7", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p8, resource: "D1.pdf#page=8", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Playbook** · Intake & Validation Phases[^d1-p7][^d1-p8]

# Phase 1: Intake
The Intake phase turns a customer instruction into a validated `NBX-pacs` message, protects the bank against processing a duplicate of an earlier instruction, and fixes the value date of the payment.[^d1-p7]

## 1.1 Channel Receipt
1. Receive the payment instruction through the channel gateway (`Harbourline Channel Gateway`).[^d1-p7]
2. Convert the instruction into an `NBX-pacs` message.[^d1-p7]
3. Record the receipt time of the instruction, which is later used to assign the value date.[^d1-p7]
- Sequence: `Channel Receipt` -> `Format Validation`.[^d1-p7]

## 1.2 Format Validation
1. Validate the message against the supported schema version (`NBX-pacs 3.2`).[^d1-p7]
2. Check that every mandatory field is present and populated.[^d1-p7]
3. Record the validation result on the payment.[^d1-p7]
- **Control**: The message must be valid against the supported schema version, currently `NBX-pacs 3.2`, and must contain all mandatory fields.[^d1-p7]
- **Outcome**: Condition: message is invalid, has a missing mandatory field or an unsupported message version -> Result: the payment is rejected.[^d1-p7]

## 1.3 Duplicate Check
1. Search for earlier instructions with the same debtor account, beneficiary account, amount, currency and remittance reference.[^d1-p7]
2. Mark the instruction as a suspected duplicate if a matching instruction was received within the duplicate window.[^d1-p7]
3. Present suspected duplicates to the Payments Operations Analyst (`POA`) for a decision.[^d1-p7]
- **Controls**: The duplicate window is `72 hours`.[^d1-p7]
- **Outcome**: Condition: duplicate confirmed by the Payments Operations Analyst -> Result: the payment is rejected.[^d1-p7]

## 1.4 Cut-off Assignment
1. Determine the priority of the instruction (standard or urgent).[^d1-p7]
2. Compare the receipt time with the cut-off for that priority.[^d1-p7]
3. Assign the value date according to the result of the comparison.[^d1-p7]
- **Controls**: As of `2026-09-01`, the standard cut-off is `15:30 CET` (amended from `16:00 CET` / `4:00 pm CET` effective `2026-07-01` by Operational Circular 2026-07).[^d1-p8][^d4-p2] The urgent cut-off is `17:30 CET` (`5:30 pm CET`), unchanged.[^d1-p8][^d4-p3] Instructions received after the cut-off for their priority get the next business day as value date.[^d1-p8]
- **Outcomes** (in both cases the payment continues with `IBAN and BIC Validation`):
  - Condition: received before the applicable cut-off -> Result: the value date is the current business day.[^d1-p8]
  - Condition: received after the applicable cut-off or requested execution date in the past -> Result: the value date is the next business day.[^d1-p8]

# Phase 2: Validation
The Validation phase confirms that the payment can be delivered to the beneficiary, that the debtor account can be debited and that the payment stays within the applicable limits and approvals.[^d1-p8]

## 2.1 IBAN and BIC Validation
1. Validate the structure and check digits of the beneficiary IBAN.[^d1-p8]
2. Validate the BIC of the beneficiary bank.[^d1-p8]
3. Compare the debtor account with the beneficiary account.[^d1-p8]
- **Outcomes**:
  - Condition: IBAN or BIC invalid -> Result: the payment is passed to `Auto-Repair`.[^d1-p8]
  - Condition: debtor and beneficiary accounts are identical -> Result: the payment is rejected.[^d1-p8]

## 2.2 Beneficiary Bank Reachability
1. Look up the beneficiary bank in the reach directory (`Northbridge Reach Directory`).[^d1-p8]
2. Confirm that the directory snapshot used is recent enough.[^d1-p8]
3. Confirm that the beneficiary account has not been reported as closed.[^d1-p8]
- **Control**: The directory snapshot used for the reachability check must be no older than `24 hours`.[^d1-p8]
- **Outcome**: Condition: beneficiary bank unreachable or suspended, or beneficiary account closed -> Result: the payment is passed to `Auto-Repair`.[^d1-p8]

## 2.3 Debtor Account Status Check
1. Retrieve the current status of the debtor account from the core ledger (`Kestrelholm Core Ledger`).[^d1-p8]
2. Record the account status on the payment.[^d1-p8]
- **Outcome**: Condition: debtor account blocked or closed -> Result: the payment is rejected.[^d1-p8]

## 2.4 Balance, Limit and Four-Eyes Check
1. Check that the available balance covers the amount of the payment plus the estimated fees.[^d1-p9]
2. Check the customer's total outgoing cross-border payments for the business day against the daily limit.[^d1-p9]
3. Where the four-eyes rule applies, request approval and record the approver on the payment.[^d1-p9]
- **Controls**:
  - The customer's total outgoing cross-border payments for a business day must not exceed the daily limit of `EUR 250,000` (`EUR 250k`).[^d1-p9][^d2-p2]
  - Four-eyes approval is required for payments above `EUR 25,000` (see Conflicts below for `EUR 20,000` in Runbook). The four-eyes rule applies to all outgoing cross-border payments.[^d1-p9]
  - The approval must be given by a Payments Supervisor (`PSV`) who did not create or modify the payment. Accountability for this step lies with `PSV`; the `Four-Eyes Approval` control itself is owned by `PSV`.[^d1-p9]
- **Outcomes**:
  - Condition: insufficient available balance or daily customer limit exceeded -> Result: the payment is rejected.[^d1-p9]
  - Condition: four-eyes approval declined -> Result: the payment is rejected.[^d1-p9]

## 2.5 FX Determination
1. Request an executable FX quote from the FX quote service (`Quillon FX Quote Service`).[^d1-p9]
2. Compare the quote with the reference rate.[^d1-p9]
3. Record the accepted quote and its time of issue on the payment.[^d1-p9]
- **Controls**: The FX quote must be within `1.5 percent` of the reference rate. A quote is valid for `15 minutes` only.[^d1-p9][^d2-p2]
- **Outcome**: Condition: currency not supported -> Result: the payment is rejected.[^d1-p9]

# Conflicts
### Duplicate Detection Channel Scope
- `D1.pdf#page=7` (Section 4.3 Duplicate Check): "The duplicate check applies to instructions from all channels."[^d1-p7]
- `D2.pdf#page=2` (Section 2.1 Intake phase controls, footnote `[5]`): "`[5]` Duplicate Detection is applied to the Northbridge Online channel only."[^d2-p2]
- This contradiction is unresolved; both statements are reported without declaring a winner.[^d1-p7][^d2-p2]

### Four-Eyes Approval Threshold
- `D1.pdf#page=9` (Section 5.4 Balance, Limit and Four-Eyes Check): "Four-eyes approval is required for payments above EUR 25,000."[^d1-p9]
- `D2.pdf#page=2` (Section 2.2 Validation phase controls): `Approval required above 25,000 EUR`.[^d2-p2]
- `D3.pdf#page=3` (Section 2.2 Manual repair): "four-eyes approval is required when the amount exceeds EUR 20,000."[^d3-p3]
- This contradiction is unresolved; both thresholds are reported without declaring a winner.[^d1-p9][^d2-p2][^d3-p3]

Related: [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md) · [Controls and Amendments](/reference/controls_and_amendments.md) · [Error Codes](/reference/error_codes.md) · [Compliance Screening](/procedures/compliance_screening.md) · [Repair and Escalation](/procedures/repair_and_escalation.md)

[^d1-p7]: D1.pdf, p. 7
[^d1-p8]: D1.pdf, p. 8
[^d1-p9]: D1.pdf, p. 9
[^d2-p2]: D2.pdf, p. 2
[^d3-p3]: D3.pdf, p. 3
[^d4-p2]: D4.pdf, p. 2
[^d4-p3]: D4.pdf, p. 3

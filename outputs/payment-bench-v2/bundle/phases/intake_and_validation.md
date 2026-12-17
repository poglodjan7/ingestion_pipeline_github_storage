---
type: Playbook
title: "Phase 1 & 2 Playbook: Intake and Validation"
description: "Step-by-step procedures, controls, and outcomes for Intake (Channel Receipt, Format Validation, Duplicate Check, Cut-off Assignment) and Validation phases."
resource: "D1.pdf#page=7"
tags: [playbook, intake, validation, NBX-pacs, cut-off, IBAN, BIC, four-eyes, FX]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p7, resource: "D1.pdf#page=7", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p8, resource: "D1.pdf#page=8", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p2, resource: "D4.pdf#page=2", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Playbook** · Phase 1 (Intake) & Phase 2 (Validation)[^d1-p7][^d1-p8]

# Phase 1: Intake Phase
Turns a customer instruction into a validated `NBX-pacs` message, protects the bank against processing a duplicate of an earlier instruction, and fixes the value date of the payment.[^d1-p7]

## 4.1 Channel Receipt
Purpose of Channel Receipt: the payment instruction is received from a channel and converted into an `NBX-pacs` message.[^d1-p7]
1. Receive the payment instruction through the channel gateway.[^d1-p7]
2. Convert the instruction into an `NBX-pacs` message.[^d1-p7]
3. Record the receipt time of the instruction, which is later used to assign the value date.[^d1-p7]
- Sequence: after `Channel Receipt` comes `Format Validation`.[^d1-p7]

## 4.2 Format Validation
Purpose of Format Validation: the message is validated against the `NBX-pacs` schema and the mandatory-field rules.[^d1-p7]
1. Validate the message against the supported schema version.[^d1-p7]
2. Check that every mandatory field is present and populated.[^d1-p7]
3. Record the validation result on the payment.[^d1-p7]
- Control: the message must be valid against the supported schema version, currently `NBX-pacs 3.2`, and must contain all mandatory fields.[^d1-p7]
- Outcome governed by this manual: Condition: message is invalid, has a missing mandatory field or an unsupported message version. Result: the payment is rejected.[^d1-p7]

## 4.3 Duplicate Check
Purpose of Duplicate Check: the instruction is compared with recent instructions to detect duplicates.[^d1-p7]
1. Search for earlier instructions with the same debtor account, beneficiary account, amount, currency and remittance reference.[^d1-p7]
2. Mark the instruction as a suspected duplicate if a matching instruction was received within the duplicate window.[^d1-p7]
3. Present suspected duplicates to the `Payments Operations Analyst` for a decision.[^d1-p7]
- Controls: the duplicate window is `72 hours`. The duplicate check applies to instructions from all channels (see `# Conflicts` below).[^d1-p7]
- Outcome governed by this manual: Condition: duplicate confirmed by the `Payments Operations Analyst`. Result: the payment is rejected.[^d1-p7]

## 4.4 Cut-off Assignment
Purpose of Cut-off Assignment: the receipt time of the instruction is compared with the applicable cut-off, and the value date is assigned.[^d1-p7]
1. Determine the priority of the instruction (standard or urgent).[^d1-p7]
2. Compare the receipt time with the cut-off for that priority.[^d1-p7]
3. Assign the value date according to the result of the comparison.[^d1-p7]
- Controls (as of `2026-09-01`):
  - **Standard cut-off:** `15:30 CET` (amended effective `2026-07-01` by Operational Circular 2026-07, superseding `16:00 CET` / `4:00 pm CET`).[^d4-p2][^d1-p8][^d2-p2]
  - **Urgent cut-off:** `17:30 CET` / `5:30 pm CET` (unchanged by Operational Circular 2026-07).[^d1-p8][^d2-p2][^d4-p3]
  - Instructions received after the cut-off for their priority get the next business day as value date.[^d1-p8]
- Outcomes governed by this manual (in both cases the payment continues with `IBAN and BIC Validation`):
  - Condition: received before the applicable cut-off. Result: the value date is the current business day.[^d1-p8]
  - Condition: received after the applicable cut-off or requested execution date in the past. Result: the value date is the next business day.[^d1-p8]

# Phase 2: Validation Phase
Confirms that the payment can be delivered to the beneficiary, that the debtor account can be debited and that the payment stays within the applicable limits and approvals.[^d1-p8]

## 5.1 IBAN and BIC Validation
Purpose of IBAN and BIC Validation: the beneficiary IBAN and the BIC of the beneficiary bank are validated.[^d1-p8]
1. Validate the structure and check digits of the beneficiary IBAN.[^d1-p8]
2. Validate the BIC of the beneficiary bank.[^d1-p8]
3. Compare the debtor account with the beneficiary account.[^d1-p8]
- Outcomes governed by this manual:
  - Condition: IBAN or BIC invalid. Result: the payment is passed to `Auto-Repair`.[^d1-p8]
  - Condition: debtor and beneficiary accounts are identical. Result: the payment is rejected.[^d1-p8]

## 5.2 Beneficiary Bank Reachability
Purpose of Beneficiary Bank Reachability: the step confirms that the beneficiary bank is reachable on at least one rail and that the beneficiary account is open.[^d1-p8]
1. Look up the beneficiary bank in the reach directory.[^d1-p8]
2. Confirm that the directory snapshot used is recent enough.[^d1-p8]
3. Confirm that the beneficiary account has not been reported as closed.[^d1-p8]
- Control: the directory snapshot used for the reachability check must be no older than `24 hours`.[^d1-p8]
- Outcome governed by this manual: Condition: beneficiary bank unreachable or suspended, or beneficiary account closed. Result: the payment is passed to `Auto-Repair`.[^d1-p8]

## 5.3 Debtor Account Status Check
Purpose of Debtor Account Status Check: the step confirms that the debtor account is active and that it is neither blocked nor closed.[^d1-p8]
1. Retrieve the current status of the debtor account from the core ledger.[^d1-p8]
2. Record the account status on the payment.[^d1-p8]
- Outcome governed by this manual: Condition: debtor account blocked or closed. Result: the payment is rejected.[^d1-p8]

## 5.4 Balance, Limit and Four-Eyes Check
Purpose of Balance, Limit and Four-Eyes Check: the available balance and the daily customer limit are checked, and four-eyes approval is obtained where required.[^d1-p9]
1. Check that the available balance covers the amount of the payment plus the estimated fees.[^d1-p9]
2. Check the customer's total outgoing cross-border payments for the business day against the daily limit.[^d1-p9]
3. Where the four-eyes rule applies, request approval and record the approver on the payment.[^d1-p9]
- Controls:
  - The customer's total outgoing cross-border payments for a business day must not exceed the daily limit of `EUR 250,000`.[^d1-p9]
  - Four-eyes approval is required for payments above `EUR 25,000`. The four-eyes rule applies to all outgoing cross-border payments (see `# Conflicts` below).[^d1-p9]
  - The approval must be given by a `Payments Supervisor` who did not create or modify the payment. Accountability for this step lies with the `Payments Supervisor`. The Four-Eyes Approval control itself is owned by the `Payments Supervisor`.[^d1-p9]
- Outcomes governed by this manual:
  - Condition: insufficient available balance or daily customer limit exceeded. Result: the payment is rejected.[^d1-p9]
  - Condition: four-eyes approval declined. Result: the payment is rejected.[^d1-p9]

## 5.5 FX Determination
Purpose of FX Determination: an FX quote is obtained for the payment and checked against the reference rate.[^d1-p9]
1. Request an executable FX quote from the FX quote service.[^d1-p9]
2. Compare the quote with the reference rate.[^d1-p9]
3. Record the accepted quote and its time of issue on the payment.[^d1-p9]
- Controls: the FX quote must be within `1.5 percent` of the reference rate. A quote is valid for `15 minutes` only.[^d1-p9]
- Outcome governed by this manual: Condition: currency not supported. Result: the payment is rejected.[^d1-p9]

# Conflicts

### Duplicate Detection Channel Scope
- `D1.pdf#page=7`: Section 4.3 states: "The duplicate check applies to instructions from all channels."[^d1-p7]
- `D2.pdf#page=2`: Section 2.1 footnote `[5]` states: "[5] Duplicate Detection is applied to the Northbridge Online channel only" (unresolved).[^d2-p2]

### Four-Eyes Approval Threshold
- `D1.pdf#page=9`: Section 5.4 states: "Four-eyes approval is required for payments above EUR 25,000. The four-eyes rule applies to all outgoing cross-border payments."[^d1-p9]
- `D2.pdf#page=2`: Section 2.2 states: `Approval required above 25,000 EUR` and footnote `[1]`: "[1] The four-eyes threshold applies to all outgoing cross-border payments."[^d2-p2]
- `D3.pdf#page=3`: Section 2.2 (Manual repair checklist) states: "four-eyes approval is required when the amount exceeds EUR 20,000" (unresolved).[^d3-p3]

Related: [Overview](/overview/payment_processing_overview.md), [End-to-End Process Flow](/architecture/payment_process_flow.md), [Compliance](/phases/compliance.md), [Controls & Amendments](/reference/controls_and_amendments.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p7]: D1.pdf, p. 7
[^d1-p8]: D1.pdf, p. 8
[^d1-p9]: D1.pdf, p. 9
[^d2-p2]: D2.pdf, p. 2
[^d3-p3]: D3.pdf, p. 3
[^d4-p2]: D4.pdf, p. 2
[^d4-p3]: D4.pdf, p. 3

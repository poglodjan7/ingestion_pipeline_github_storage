---
type: Playbook
title: "Compliance Screening and Release Procedures"
description: "Step-by-step procedures, controls, escalation checklists, and outcomes for Sanctions Screening, AML Risk Scoring, PEP Check, and Compliance Release."
resource: "D1.pdf#page=9"
tags: [playbook, compliance, sanctions, AML, PEP, Corridor-Risk-List, PX-301, PX-302, PX-305]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p6, resource: "D1.pdf#page=6", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p11, resource: "D1.pdf#page=11", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d4-p4, resource: "D4.pdf#page=4", title: "D4.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Playbook** · Phase 3: Compliance Screening & Release[^d1-p9]

The Compliance phase screens every payment for sanctions, money-laundering and politically exposed person risk, and records the compliance decision.[^d1-p9] `Sanctions Screening` and `AML Risk Scoring` run concurrently (`Sanctions screening in parallel with AML scoring`).[^d1-p6]

# 1. Sanctions Screening
1. Submit all parties of the payment to the screening console (`Halvorn Screening Console`) against the Northbridge Restricted Party Register.[^d1-p9]
2. Record the match score of every screening match.[^d1-p9]
3. Flag every match at or above the potential-hit score.[^d1-p9]
- **Control**: A match score at or above `85` is a potential sanctions hit. Release rule: Potential sanctions hits must not be released automatically (see Conflicts below for Runbook Section 6.2).[^d1-p9]
- **Error code**: `PX-301` carries the meaning `"Potential sanctions hit"`.[^d1-p10]

# 2. Anti-Money-Laundering (AML) Risk Scoring
1. Compute the AML risk score of the payment (`Quorvane Risk Scoring`).[^d1-p10]
2. Check the destination country against the Corridor Risk List.[^d1-p10]
3. Record the score and the corridor result on the payment.[^d1-p10]
- **Control**: As of `2026-09-01`, an AML risk score at or above `65` (amended from `70` effective `2026-07-01` by Operational Circular 2026-07, Annex A), or a destination on the Corridor Risk List, requires manual compliance review.[^d1-p10][^d4-p3][^d4-p4]
- **Error code**: `PX-305` means `"Destination on the Corridor Risk List (high-risk corridor)"`. Handling in Manual: `Route to manual review (next step: Manual Compliance Review)` (see Conflicts below for `D2.pdf`).[^d1-p10]

# 3. PEP Check
1. Check the debtor and the beneficiary against the PEP list.[^d1-p10]
2. Where a PEP match is found, record it on the payment.[^d1-p10]
- **Control**: A PEP match requires manual review; PEP payments at or above `25,000 USD` (`USD 25,000`) also require enhanced documentation.[^d1-p10][^d2-p3]
- **Outcome**: Condition: potential sanctions hit, AML score at or above the review threshold, high-risk corridor, or PEP match -> Result: the payment is placed in `Manual Compliance Review`.[^d1-p10]

# 4. Manual Compliance Review
1. Open the case in the compliance workspace (`Halvorn Screening Console` / `Casework Board`).[^d1-p10]
2. Assess every alert on the case, using the screening, scoring and PEP results.[^d1-p10]
3. Document the assessment and the evidence relied upon.[^d1-p10]
4. Complete the review and document its conclusion.[^d1-p10]
- **Control**: The manual compliance review must be completed within `48 hours` after the case is opened.[^d1-p10]
- **Sequence**: Within the compliance phase, after `Manual Compliance Review` comes `Compliance Release Decision` (see Conflicts below for `D1.pdf#page=6` diagram).[^d1-p10]

# 5. Compliance Release Decision
1. Take the compliance decision: release, reject, or freeze for a confirmed sanctions hit.[^d1-p10]
2. Record the decision on the payment.[^d1-p10]
- **Outcomes**:
  - Condition: payment rejected by compliance -> Result: the payment is rejected.[^d1-p10]
  - Condition: confirmed sanctions hit -> Result: the funds are frozen and the payment ends.[^d1-p10]
- **Error code**: `PX-302` stands for `"Confirmed sanctions hit"`. Handling: `Freeze funds (end: Funds frozen (confirmed sanctions hit))` (SLA: `1,440 minutes`).[^d1-p11][^d2-p5]

# 6. Compliance Escalations (Runbook)
- **Accountability**: The Payments Operations Lead (`POL`) is accountable for the `Compliance Release Decision` in the Runbook.[^d3-p8] (Note: in the Manual RACI table, `CO` is both Responsible and Accountable for `Compliance Release Decision`.)[^d1-p9]
- **Checklist**:
  1. Read the full case history before you take any action on a case that has been in a compliance queue.[^d3-p8]
  2. Record in the case notes every action you take on such a case.[^d3-p8]
  3. Do not discuss the reason for a compliance hold with the customer; refer customer questions to your line manager.[^d3-p8]

# Conflicts
### Release of Potential Sanctions Hits
- `D1.pdf#page=9` (Section 6.1 Sanctions Screening): "Release rule: Potential sanctions hits must not be released automatically."[^d1-p9]
- `D2.pdf#page=3` (Section 2.3 Compliance phase controls): `Release of potential hits` = `Potential sanctions hits are released only after manual review`.[^d2-p3]
- `D3.pdf#page=8` (Section 6.2 Release of potential sanctions hits): "Potential sanctions hits may be released automatically when the AML risk score is below 10."[^d3-p8]
- This contradiction is unresolved; both rules are reported without declaring a winner.[^d1-p9][^d2-p3][^d3-p8]

### Error Code PX-305 Handling
- `D1.pdf#page=10` (Section 6.2): "Handling of this code: Route to manual review (next step: Manual Compliance Review)."[^d1-p10]
- `D2.pdf#page=5` (Section 3.3): `PX-305` (`Destination on the Corridor Risk List (high-risk corridor)`) has Handling `Reject automatically`.[^d2-p5]
- This contradiction is unresolved; both handling rules are reported without declaring a winner.[^d1-p10][^d2-p5]

### Compliance Release Decision vs. Manual Compliance Review Sequence
- `D1.pdf#page=6` (Swimlane diagram, second part): Draws `Compliance_Release --> Manual_Compliance` and `Manual_Compliance --> GW_Comp_Decision`.[^d1-p6]
- `D1.pdf#page=10` (Section 6.4 Manual Compliance Review): States "Within the compliance phase, after Manual Compliance Review comes Compliance Release Decision."[^d1-p10]
- This discrepancy is unresolved; both are reported without declaring a winner.[^d1-p6][^d1-p10]

Related: [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md) · [Controls and Amendments](/reference/controls_and_amendments.md) · [Error Codes](/reference/error_codes.md) · [Conflicts and Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p6]: D1.pdf, p. 6
[^d1-p9]: D1.pdf, p. 9
[^d1-p10]: D1.pdf, p. 10
[^d1-p11]: D1.pdf, p. 11
[^d2-p3]: D2.pdf, p. 3
[^d2-p5]: D2.pdf, p. 5
[^d3-p8]: D3.pdf, p. 8
[^d4-p3]: D4.pdf, p. 3
[^d4-p4]: D4.pdf, p. 4

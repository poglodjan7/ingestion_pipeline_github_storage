---
type: Playbook
title: "Phase 3 Playbook: Compliance Screening, Review & Release"
description: "Procedures, controls, and escalations for Sanctions Screening, AML Risk Scoring (amended to 65), PEP Check, Manual Compliance Review, and Compliance Release Decision."
resource: "D1.pdf#page=9"
tags: [playbook, compliance, sanctions, AML, PEP, PX-301, PX-302, PX-305]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p3, resource: "D1.pdf#page=3", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p6, resource: "D1.pdf#page=6", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p11, resource: "D1.pdf#page=11", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p3, resource: "D4.pdf#page=3", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d4-p4, resource: "D4.pdf#page=4", title: "D4.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Playbook** · Phase 3: Compliance Phase & Compliance Escalations[^d1-p9][^d3-p8]

# Phase 3: Compliance Phase
Screens every payment for sanctions, money-laundering and politically exposed person risk, and records the compliance decision.[^d1-p9]

## 6.1 Sanctions Screening
Purpose of Sanctions Screening: all parties of the payment are screened against the `Northbridge Restricted Party Register`.[^d1-p9]
1. Submit all parties of the payment to the screening console.[^d1-p9]
2. Record the match score of every screening match.[^d1-p9]
3. Flag every match at or above the potential-hit score.[^d1-p9]
- Control: a match score at or above `85` is a potential sanctions hit. Release rule: Potential sanctions hits must not be released automatically (see `# Conflicts` below).[^d1-p9]
- Error code: `PX-301` carries the meaning `"Potential sanctions hit"`.[^d1-p10]

## 6.2 Anti-Money-Laundering (AML) Risk Scoring
Purpose of AML Risk Scoring: the AML risk score is computed and the `Corridor Risk List` is applied.[^d1-p10]
1. Compute the AML risk score of the payment.[^d1-p10]
2. Check the destination country against the `Corridor Risk List`.[^d1-p10]
3. Record the score and the corridor result on the payment.[^d1-p10]
- Control (as of `2026-09-01`): an AML risk score at or above `65` (amended effective `2026-07-01` by Operational Circular 2026-07 Annex A, superseding `70`), or a destination on the `Corridor Risk List`, requires manual compliance review.[^d4-p3][^d4-p4][^d1-p10]
- Error code `PX-305` means `"Destination on the Corridor Risk List (high-risk corridor)"`. Handling in `D1.pdf`: `Route to manual review (next step: Manual Compliance Review)` (see `# Conflicts` below).[^d1-p10]

## 6.3 PEP Check
Purpose of PEP Check: the debtor and the beneficiary are checked against the list of politically exposed persons.[^d1-p10]
1. Check the debtor and the beneficiary against the PEP list.[^d1-p10]
2. Where a PEP match is found, record it on the payment.[^d1-p10]
- Control: a PEP match requires manual review; PEP payments at or above `25,000 USD` also require enhanced documentation.[^d1-p10]
- Outcome governed by this manual: Condition: potential sanctions hit, AML score at or above the review threshold, high-risk corridor, or PEP match. Result: the payment is placed in `Manual Compliance Review`.[^d1-p10]

## 6.4 Manual Compliance Review
Purpose of Manual Compliance Review: potential sanctions hits, high AML scores, high-risk corridors and PEP matches are examined by a `Compliance Officer`.[^d1-p10]
1. Open the case in the compliance workspace.[^d1-p10]
2. Assess every alert on the case, using the screening, scoring and PEP results.[^d1-p10]
3. Document the assessment and the evidence relied upon.[^d1-p10]
4. Complete the review and document its conclusion.[^d1-p10]
- Control: the manual compliance review must be completed within `48 hours` after the case is opened.[^d1-p10]
- Sequence: Within the compliance phase, after `Manual Compliance Review` comes `Compliance Release Decision` (see `# Conflicts` below).[^d1-p10]

## 6.5 Compliance Release Decision
Purpose of Compliance Release Decision: the compliance decision is recorded: release, reject, or freeze for a confirmed sanctions hit.[^d1-p10]
1. Take the compliance decision.[^d1-p10]
2. Record the decision on the payment.[^d1-p10]
- Outcomes governed by this manual:
  - Condition: payment rejected by compliance. Result: the payment is rejected.[^d1-p10]
  - Condition: confirmed sanctions hit. Result: the funds are frozen and the payment ends.[^d1-p10]
- Error code `PX-302` stands for `"Confirmed sanctions hit"`. Prescribed handling: `Freeze funds (end: Funds frozen (confirmed sanctions hit))`.[^d1-p11]

# Runbook Section 6: Compliance Escalations
- **Accountability:** The `Payments Operations Lead` is accountable for the `Compliance Release Decision` (see `# Conflicts` below).[^d3-p8]
- **Release of potential sanctions hits:** Potential sanctions hits may be released automatically when the AML risk score is below `10` (see `# Conflicts` below).[^d3-p8]
- **Compliance escalation checklist:**
  - Read the full case history before you take any action on a case that has been in a compliance queue.[^d3-p8]
  - Record in the case notes every action you take on such a case.[^d3-p8]
  - Do not discuss the reason for a compliance hold with the customer; refer customer questions to your line manager.[^d3-p8]

# Conflicts

### Release of Potential Sanctions Hits
- `D1.pdf#page=9`: Section 6.1 states: "Potential sanctions hits must not be released automatically."[^d1-p9]
- `D2.pdf#page=3`: Section 2.3 states: "Potential sanctions hits are released only after manual review."[^d2-p3]
- `D3.pdf#page=8`: Section 6.2 states: "Potential sanctions hits may be released automatically when the AML risk score is below 10" (unresolved).[^d3-p8]

### PX-305 Handling (Destination on the Corridor Risk List)
- `D1.pdf#page=10`: Section 6.2 states: `Handling of this code: Route to manual review (next step: Manual Compliance Review)`.[^d1-p10]
- `D2.pdf#page=5`: Section 3.3 lists `PX-305` handling as `Reject automatically` (unresolved).[^d2-p5]

### Compliance Release Decision Accountability
- `D1.pdf#page=3`: Responsibility table assigns Accountable (A) for `Compliance Release Decision` to `Compliance Officer`.[^d1-p3]
- `D3.pdf#page=8`: Section 6.1 states: "The Payments Operations Lead is accountable for the Compliance Release Decision" (unresolved).[^d3-p8]

### Compliance Release Decision vs. Manual Compliance Review Sequence
- `D1.pdf#page=10`: Narrative text in Section 6.4 states: "Within the compliance phase, after Manual Compliance Review comes Compliance Release Decision."[^d1-p10]
- `D1.pdf#page=6`: The swimlane diagram routes `"no compliance result requires manual review"` to `ComplianceReleaseDecision`, with an arrow `ComplianceReleaseDecision --> ManualComplianceReview` before `GW_CO_Release` (unresolved).[^d1-p6]

Related: [End-to-End Process Flow](/architecture/payment_process_flow.md), [Roles, Systems & RACI](/roles/roles_systems_raci.md), [Controls & Amendments](/reference/controls_and_amendments.md), [Error Codes Reference](/reference/error_codes.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p3]: D1.pdf, p. 3
[^d1-p6]: D1.pdf, p. 6
[^d1-p9]: D1.pdf, p. 9
[^d1-p10]: D1.pdf, p. 10
[^d1-p11]: D1.pdf, p. 11
[^d2-p3]: D2.pdf, p. 3
[^d2-p5]: D2.pdf, p. 5
[^d3-p8]: D3.pdf, p. 8
[^d4-p3]: D4.pdf, p. 3
[^d4-p4]: D4.pdf, p. 4

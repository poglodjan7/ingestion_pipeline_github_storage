---
type: Reference
title: "Reference: Cross-Document & Visual-vs-Narrative Conflicts"
description: "Central catalogue of unresolved contradictions across D1.pdf, D2.pdf, D3.pdf, and swimlane/escalation diagrams."
resource: "D1.pdf#page=6"
tags: [reference, conflicts, discrepancies, unresolved]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p3, resource: "D1.pdf#page=3", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p6, resource: "D1.pdf#page=6", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p7, resource: "D1.pdf#page=7", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p12, resource: "D1.pdf#page=12", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p13, resource: "D1.pdf#page=13", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p6, resource: "D3.pdf#page=6", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Reference** · Unresolved Cross-Document & Visual-vs-Narrative Conflicts[^d1-p6][^d2-p2][^d3-p3]

# Conflicts

### Duplicate Detection Channel Scope
- `D1.pdf#page=7`: Section 4.3 states: "The duplicate check applies to instructions from all channels."[^d1-p7]
- `D2.pdf#page=2`: Section 2.1 footnote `[5]` states: "[5] Duplicate Detection is applied to the Northbridge Online channel only" (unresolved contradiction).[^d2-p2]

### Four-Eyes Approval Threshold
- `D1.pdf#page=9`: Section 5.4 states: "Four-eyes approval is required for payments above EUR 25,000. The four-eyes rule applies to all outgoing cross-border payments."[^d1-p9]
- `D2.pdf#page=2`: Section 2.2 lists `Approval required above 25,000 EUR` and footnote `[1]`: "[1] The four-eyes threshold applies to all outgoing cross-border payments."[^d2-p2]
- `D3.pdf#page=3`: Section 2.2 (Manual repair checklist) states: "four-eyes approval is required when the amount exceeds EUR 20,000" (unresolved contradiction).[^d3-p3]

### Retry Limit (Maximum Retries vs. Maximum Re-validations)
- `D2.pdf#page=3`: Section 2.4 table row states `Retry Limit` -> `Maximum retries[4]` = `3`.[^d2-p3]
- `D2.pdf#page=3`: Section 2.4 footnote `[4]` states: "[4] A payment may be re-validated at most 5 times" (unresolved table-vs-footnote contradiction).[^d2-p3]

### Rail Routing High-Value Threshold
- `D1.pdf#page=12`: Section 8.1 states: "the high-value threshold for routing is EUR 100,000."[^d1-p12]
- `D2.pdf#page=3`: Section 2.5 lists `Rail Routing Threshold` -> `High-value threshold (at or above)` = `EUR 150k` (unresolved contradiction).[^d2-p3]

### Acknowledgement Timeout
- `D1.pdf#page=13`: Section 8.4 states: "a rail acknowledgement must arrive within 30 minutes."[^d1-p13]
- `D2.pdf#page=3`: Section 2.5 lists `Acknowledgement Timeout` -> `Acknowledgement timeout` = `30 minutes`.[^d2-p3]
- `D3.pdf#page=6`: The escalation flowchart shows `Acknowledgement Monitoring [45 minutes]` (unresolved text-vs-diagram contradiction).[^d3-p6]

### Release of Potential Sanctions Hits
- `D1.pdf#page=9`: Section 6.1 states: "Potential sanctions hits must not be released automatically."[^d1-p9]
- `D2.pdf#page=3`: Section 2.3 states: "Potential sanctions hits are released only after manual review."[^d2-p3]
- `D3.pdf#page=8`: Section 6.2 states: "Potential sanctions hits may be released automatically when the AML risk score is below 10" (unresolved contradiction).[^d3-p8]

### Accountability for Compliance Release Decision
- `D1.pdf#page=3`: Responsibility table assigns Accountable (A) for `Compliance Release Decision` to `Compliance Officer`.[^d1-p3]
- `D3.pdf#page=8`: Section 6.1 states: "The Payments Operations Lead is accountable for the Compliance Release Decision" (unresolved contradiction).[^d3-p8]

### PX-207 Error Code Meaning
- `D2.pdf#page=5`: Section 3.2 defines `PX-207` as `Beneficiary account closed` (Severity: `high`, Handling: `Route to repair (next step: Auto-Repair)`).[^d2-p5]
- `D3.pdf#page=3`: Section 2.2 refers to `PX-207 (Duplicate payment)` (unresolved contradiction).[^d3-p3]

### PX-305 Handling (Destination on the Corridor Risk List)
- `D1.pdf#page=10`: Section 6.2 states: `Error code PX-305 means "Destination on the Corridor Risk List (high-risk corridor)". Handling of this code: Route to manual review (next step: Manual Compliance Review).`[^d1-p10]
- `D2.pdf#page=5`: Section 3.3 lists `PX-305` (`Destination on the Corridor Risk List (high-risk corridor)`) handling as `Reject automatically` (unresolved contradiction).[^d2-p5]

### Compliance Release Decision vs. Manual Compliance Review Sequence (Diagram vs. Narrative)
- `D1.pdf#page=10`: Section 6.4 states: "Within the compliance phase, after Manual Compliance Review comes Compliance Release Decision."[^d1-p10]
- `D1.pdf#page=6`: The swimlane diagram routes `"no compliance result requires manual review"` to `ComplianceReleaseDecision` and draws `ComplianceReleaseDecision --> ManualComplianceReview` before `GW_CO_Release`, contradicting the narrative sequence (unresolved discrepancy).[^d1-p6]

Related: [End-to-End Process Flow](/architecture/payment_process_flow.md), [Intake & Validation](/phases/intake_and_validation.md), [Compliance](/phases/compliance.md), [Repair & Escalation](/phases/repair_and_escalation.md), [Execution & Post-Processing](/phases/execution_and_post_processing.md)

[^d1-p3]: D1.pdf, p. 3
[^d1-p6]: D1.pdf, p. 6
[^d1-p7]: D1.pdf, p. 7
[^d1-p9]: D1.pdf, p. 9
[^d1-p10]: D1.pdf, p. 10
[^d1-p12]: D1.pdf, p. 12
[^d1-p13]: D1.pdf, p. 13
[^d2-p2]: D2.pdf, p. 2
[^d2-p3]: D2.pdf, p. 3
[^d2-p5]: D2.pdf, p. 5
[^d3-p3]: D3.pdf, p. 3
[^d3-p6]: D3.pdf, p. 6
[^d3-p8]: D3.pdf, p. 8

---
type: Reference
title: "Cross-Document Conflicts and Discrepancies Register"
description: "Central register of all unresolved cross-document and text-vs-diagram contradictions across D1, D2, and D3 without declaring a winner."
resource: "D1.pdf#page=1"
tags: [conflicts, discrepancies, audit, PX-207, PX-305, four-eyes, retry-limit]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p6, resource: "D1.pdf#page=6", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p7, resource: "D1.pdf#page=7", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p9, resource: "D1.pdf#page=9", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p12, resource: "D1.pdf#page=12", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p13, resource: "D1.pdf#page=13", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p2, resource: "D2.pdf#page=2", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p3, resource: "D2.pdf#page=3", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d2-p5, resource: "D2.pdf#page=5", title: "D2.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p3, resource: "D3.pdf#page=3", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p6, resource: "D3.pdf#page=6", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d3-p8, resource: "D3.pdf#page=8", title: "D3.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Reference** · Cross-Document Conflicts & Discrepancies[^d1-p7][^d2-p2]

# Conflicts
### Duplicate Detection Channel Scope
- `D1.pdf#page=7` (Section 4.3 Duplicate Check): "The duplicate check applies to instructions from all channels."[^d1-p7]
- `D2.pdf#page=2` (Section 2.1 Intake phase controls, footnote `[5]`): "`[5]` Duplicate Detection is applied to the Northbridge Online channel only."[^d2-p2]
- This contradiction is unresolved; both statements are reported without declaring a winner.[^d1-p7][^d2-p2]

### Four-Eyes Approval Threshold
- `D1.pdf#page=9` (Section 5.4 Balance, Limit and Four-Eyes Check): "Four-eyes approval is required for payments above EUR 25,000. The four-eyes rule applies to all outgoing cross-border payments."[^d1-p9]
- `D2.pdf#page=2` (Section 2.2 Validation phase controls): `Approval required above 25,000 EUR` (footnote `[1]`: "The four-eyes threshold applies to all outgoing cross-border payments.").[^d2-p2]
- `D3.pdf#page=3` (Section 2.2 Manual repair): "Check whether the payment requires four-eyes approval: four-eyes approval is required when the amount exceeds EUR 20,000."[^d3-p3]
- This contradiction between D1/D2 (`EUR 25,000`) and D3 (`EUR 20,000`) is unresolved; both values are reported without declaring a winner.[^d1-p9][^d2-p2][^d3-p3]

### Retry Limit (Maximum Retries vs. Maximum Re-validations)
- `D2.pdf#page=3` (Section 2.4 Repair phase controls, table row): `Retry Limit` — `Maximum retries[4]` = `3`.[^d2-p3]
- `D2.pdf#page=3` (Section 2.4 Repair phase controls, footnote `[4]`): "`[4]` A payment may be re-validated at most 5 times."[^d2-p3]
- This discrepancy between the table value (`3`) and footnote `[4]` (`5`) is unresolved; both values are reported without declaring a winner.[^d2-p3]

### High-Value Threshold for Rail Routing
- `D1.pdf#page=12` (Section 8.1 Routing Selection): "Control: the high-value threshold for routing is EUR 100,000."[^d1-p12]
- `D2.pdf#page=3` (Section 2.5 Execution phase controls): `Rail Routing Threshold` — `High-value threshold (at or above)` = `EUR 150k`.[^d2-p3]
- This contradiction is unresolved; both values are reported without declaring a winner.[^d1-p12][^d2-p3]

### Acknowledgement Timeout
- `D1.pdf#page=13` (Section 8.4 Acknowledgement Monitoring): "Controls: a rail acknowledgement must arrive within 30 minutes."[^d1-p13]
- `D2.pdf#page=3` (Section 2.5 Execution phase controls): `Acknowledgement Timeout` = `30 minutes`.[^d2-p3]
- `D3.pdf#page=6` (Escalation flowchart, `Acknowledgement Monitoring` node): `Acknowledgement Monitoring [45 minutes]`.[^d3-p6]
- This contradiction between D1/D2 (`30 minutes`) and the D3 flowchart (`45 minutes`) is unresolved; both values are reported without declaring a winner.[^d1-p13][^d2-p3][^d3-p6]

### Release of Potential Sanctions Hits
- `D1.pdf#page=9` (Section 6.1 Sanctions Screening): "Release rule: Potential sanctions hits must not be released automatically."[^d1-p9]
- `D2.pdf#page=3` (Section 2.3 Compliance phase controls): `Release of potential hits` = `Potential sanctions hits are released only after manual review`.[^d2-p3]
- `D3.pdf#page=8` (Section 6.2 Release of potential sanctions hits): "Potential sanctions hits may be released automatically when the AML risk score is below 10."[^d3-p8]
- This contradiction between D1/D2 (manual review only; no automatic release) and D3 (automatic release when AML risk score is below 10) is unresolved; both rules are reported without declaring a winner.[^d1-p9][^d2-p3][^d3-p8]

### Error Code PX-207 Meaning
- `D2.pdf#page=5` (Section 3.2 Validation phase error codes): `PX-207` = `Beneficiary account closed` (Severity: `high`, Handling: `Route to repair (next step: Auto-Repair)`).[^d2-p5]
- `D3.pdf#page=3` (Section 2.2 Manual repair): `PX-207 (Duplicate payment)`.[^d3-p3]
- This contradiction is unresolved; both meanings are reported without declaring a winner.[^d2-p5][^d3-p3]

### Error Code PX-305 Handling
- `D1.pdf#page=10` (Section 6.2 Anti-Money-Laundering (AML) Risk Scoring): "Error code PX-305 means \"Destination on the Corridor Risk List (high-risk corridor)\". Handling of this code: Route to manual review (next step: Manual Compliance Review)."[^d1-p10]
- `D2.pdf#page=5` (Section 3.3 Compliance phase error codes): `PX-305` (`Destination on the Corridor Risk List (high-risk corridor)`) has Handling `Reject automatically`.[^d2-p5]
- This contradiction is unresolved; both handling rules are reported without declaring a winner.[^d1-p10][^d2-p5]

### Compliance Release Decision vs. Manual Compliance Review Sequence
- `D1.pdf#page=6` (Swimlane diagram, second part): Draws `Compliance_Release --> Manual_Compliance` and `Manual_Compliance --> GW_Comp_Decision` (and routes `"no compliance result requires manual review"` from `GW_Comp_Result` into `Compliance_Release`).[^d1-p6]
- `D1.pdf#page=10` (Section 6.4 Manual Compliance Review): States "Within the compliance phase, after Manual Compliance Review comes Compliance Release Decision."[^d1-p10]
- This discrepancy between the diagram arrows and the narrative text is unresolved; both are reported without declaring a winner.[^d1-p6][^d1-p10]

Related: [Northbridge Bank Outgoing Cross-Border Payment Process Overview](/overview/payment_process_overview.md) · [Payment Lifecycle Flow](/architecture/payment_lifecycle_flow.md) · [Controls and Amendments](/reference/controls_and_amendments.md) · [Error Codes](/reference/error_codes.md)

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

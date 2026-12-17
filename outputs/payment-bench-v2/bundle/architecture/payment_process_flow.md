---
type: Architecture
title: "Architecture: End-to-End Payment Process Flow & Swimlane Diagrams"
description: "Complete swimlane Mermaid flowcharts for Intake, Validation, Compliance, Repair, Execution, and Post-processing phases, including concurrent gateways and loops."
resource: "D1.pdf#page=5"
tags: [architecture, mermaid, swimlane, concurrent-processing, loops, gateways]
status: stable
stale_after: "2027-02-28T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-16T11:55:04Z" }
sources:
  - { id: d1-p4, resource: "D1.pdf#page=4", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p5, resource: "D1.pdf#page=5", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p6, resource: "D1.pdf#page=6", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-16T11:44:34Z" }
---

**Architecture** · End-to-End Payment Process Flow & Swimlane Diagrams[^d1-p4][^d1-p5][^d1-p6]

# Concurrent Processing & Loops
- **Sanctions screening in parallel with AML scoring:** `Sanctions Screening` and `AML Risk Scoring` are carried out concurrently for each payment, and neither check waits for the result of the other.[^d1-p4]
- **Repair re-validation loop:** Payments enter `Auto-Repair` from `IBAN and BIC Validation`, from `Beneficiary Bank Reachability`, or after a negative rail acknowledgement; from `Retry Re-validation` the payment re-enters `IBAN and BIC Validation`, and each pass counts against the retry limit.[^d1-p4]
- **Customer information loop:** Connects `Manual Repair Queue` with `Customer Contact` and is bounded by the customer response window.[^d1-p4]
- **Acknowledgement retransmission loop:** A payment for which the rail sends no acknowledgement in time is retransmitted to the same rail; bounded by the maximum number of retransmissions.[^d1-p4]

# Swimlane Diagram — Part 1: Intake and Validation Phases

```mermaid
flowchart TD
    subgraph Analyst["Payments Operations Analyst"]
        Start(("Start"))
        ChannelReceipt["Channel Receipt"]
        FormatValidation["Format Validation"]
        GW1{"Format valid?"}
        DuplicateCheck["Duplicate Check"]
        GW2{"Duplicate check passed?"}
        CutoffAssignment["Cut-off Assignment"]
        GW3{"Cut-off status?"}
        FromRetry["from decision after Retry Re-validation"]
        IBANBICValidation["IBAN and BIC Validation"]
        GW4{"IBAN and BIC valid?"}
        BeneficiaryBankReachability["Beneficiary Bank Reachability"]
        ToAutoRepair1(["to Auto-Repair"])
        GW5{"Beneficiary bank reachable?"}
        DebtorAccountStatusCheck["Debtor Account Status Check"]
        ToAutoRepair2(["to Auto-Repair"])
        GW6{"Debtor account active?"}
        BalanceLimitFourEyesCheck["Balance, Limit and Four-Eyes Check"]
        GW7{"Balance, limit, and four-eyes check passed?"}
        GW8{"Payment currency EUR?"}
        FXDetermination["FX Determination"]
        ToParallel1(["to parallel block before Sanctions Screening"])
        GW9{"Currency supported and FX within tolerance?"}
        ToParallel2(["to parallel block before Sanctions Screening"])
        End_Rejected(("Rejected"))

        Start --> ChannelReceipt
        ChannelReceipt --> FormatValidation
        FormatValidation --> GW1

        GW1 -->|"message is valid against the NBX-pacs schema and all mandatory fields are present"| DuplicateCheck
        GW1 -->|"message is invalid, has a missing mandatory field or an unsupported message version"| End_Rejected

        DuplicateCheck --> GW2
        GW2 -->|"no matching instruction within the duplicate window, or suspected duplicate released by the Payments Operations Analyst"| CutoffAssignment
        GW2 -->|"duplicate confirmed by the Payments Operations Analyst"| End_Rejected

        CutoffAssignment --> GW3
        GW3 -->|"received before the applicable cut-off"| IBANBICValidation
        GW3 -->|"received after the applicable cut-off or requested execution date in the past"| IBANBICValidation
        FromRetry -.-> IBANBICValidation

        IBANBICValidation --> GW4
        GW4 -->|"IBAN and BIC are valid"| BeneficiaryBankReachability
        GW4 -->|"IBAN or BIC invalid"| ToAutoRepair1
        GW4 -->|"debtor and beneficiary accounts are identical"| End_Rejected

        BeneficiaryBankReachability --> GW5
        GW5 -->|"beneficiary bank reachable on at least one rail and beneficiary account open"| DebtorAccountStatusCheck
        GW5 -->|"beneficiary bank unreachable or suspended, or beneficiary account closed"| ToAutoRepair2

        DebtorAccountStatusCheck --> GW6
        GW6 -->|"debtor account active"| BalanceLimitFourEyesCheck
        GW6 -->|"debtor account blocked or closed"| End_Rejected

        BalanceLimitFourEyesCheck --> GW7
        GW7 -->|"sufficient balance, within daily limit, and four-eyes approval given where required"| GW8
        GW7 -->|"insufficient available balance or daily customer limit exceeded"| End_Rejected
        GW7 -->|"four-eyes approval declined"| End_Rejected

        GW8 -->|"payment currency is not EUR"| FXDetermination
        GW8 -->|"payment currency is EUR"| ToParallel1

        FXDetermination --> GW9
        GW9 -->|"currency supported and FX quote within tolerance"| ToParallel2
        GW9 -->|"currency not supported"| End_Rejected
    end
```

<!-- okf:mermaid-transitions:start -->
- Channel Receipt -> Format Validation[^d1-p4]
- Format Validation -> message is valid against the NBX-pacs schema and all mandatory fields are present -> Duplicate Check[^d1-p4]
- Format Validation -> message is invalid, has a missing mandatory field or an unsupported message version -> Rejected[^d1-p4]
- Duplicate Check -> no matching instruction within the duplicate window, or suspected duplicate released by the Payments Operations Analyst -> Cut-off Assignment[^d1-p4]
- Duplicate Check -> duplicate confirmed by the Payments Operations Analyst -> Rejected[^d1-p4]
- Cut-off Assignment -> received before the applicable cut-off -> IBAN and BIC Validation[^d1-p4]
- Cut-off Assignment -> received after the applicable cut-off or requested execution date in the past -> IBAN and BIC Validation[^d1-p4]
- IBAN and BIC Validation -> IBAN and BIC are valid -> Beneficiary Bank Reachability[^d1-p4]
- IBAN and BIC Validation -> IBAN or BIC invalid -> to Auto-Repair[^d1-p4]
- IBAN and BIC Validation -> debtor and beneficiary accounts are identical -> Rejected[^d1-p4]
- Beneficiary Bank Reachability -> beneficiary bank reachable on at least one rail and beneficiary account open -> Debtor Account Status Check[^d1-p4]
- Beneficiary Bank Reachability -> beneficiary bank unreachable or suspended, or beneficiary account closed -> to Auto-Repair[^d1-p4]
- Debtor Account Status Check -> debtor account active -> Balance, Limit and Four-Eyes Check[^d1-p4]
- Debtor Account Status Check -> debtor account blocked or closed -> Rejected[^d1-p4]
- Balance, Limit and Four-Eyes Check -> sufficient balance, within daily limit, and four-eyes approval given where required -> Payment currency EUR?[^d1-p4]
- Balance, Limit and Four-Eyes Check -> insufficient available balance or daily customer limit exceeded -> Rejected[^d1-p4]
- Balance, Limit and Four-Eyes Check -> four-eyes approval declined -> Rejected[^d1-p4]
- Balance, limit, and four-eyes check passed? -> payment currency is not EUR -> FX Determination[^d1-p4]
- Balance, limit, and four-eyes check passed? -> payment currency is EUR -> to parallel block before Sanctions Screening[^d1-p4]
- FX Determination -> currency supported and FX quote within tolerance -> to parallel block before Sanctions Screening[^d1-p4]
- FX Determination -> currency not supported -> Rejected[^d1-p4]
<!-- okf:mermaid-transitions:end -->



Caption: Swimlane diagram, first part: Intake and Validation phases.[^d1-p5]

# Swimlane Diagram — Part 2: Compliance, Repair, Execution and Post-processing Phases

```mermaid
flowchart TD
    subgraph CO ["Compliance Officer"]
        Entry_Balance["from decision after Balance, Limit and Four-Eyes Check"]
        Entry_FX["from decision after FX Determination"]
        GW_CO_ParallelSplit{"parallel split gateway"}
        SanctionsScreening["Sanctions Screening"]
        AMLRiskScoring["AML Risk Scoring"]
        GW_CO_ParallelJoin{"parallel join gateway"}
        PEPCheck["PEP Check"]
        GW_CO_ComplianceResult{"Compliance result requires manual review?"}
        ComplianceReleaseDecision["Compliance Release Decision"]
        ManualComplianceReview["Manual Compliance Review"]
        GW_CO_Release{"Compliance decision?"}
        End_Rejected(("Payment rejected by compliance"))
        End_Frozen(("Payment frozen (confirmed sanctions hit)"))
    end

    subgraph POA ["Payments Operations Analyst"]
        RoutingSelection["Routing Selection"]
        GW_POA_Routing{"Payment amount, priority and rail eligibility?"}
        FeeCalculation["Fee Calculation"]
        RailSubmission["Rail Submission"]
        AcknowledgementMonitoring["Acknowledgement Monitoring"]
        GW_POA_Ack{"Acknowledgement received?"}
    end

    subgraph RRA ["Reconciliation & Reporting Analyst"]
        Reconciliation["Reconciliation"]
        GW_RRA_Return{"Return or recall received?"}
        ReturnAndRecallHandling["Return and Recall Handling"]
        PaymentReporting["Payment Reporting"]
        End_Completed(("Payment completed"))
    end

    subgraph RDS ["Repair Desk Specialist"]
        Entry_IBAN["from decision after IBAN and BIC Validation"]
        Entry_Reachability["from decision after Beneficiary Bank Reachability"]
        AutoRepair["Auto-Repair"]
        GW_RDS_Confidence{"Auto-repair confidence?"}
        ManualRepairQueue["Manual Repair Queue"]
        GW_RDS_ManualOutcome{"Manual repair outcome?"}
        RetryRevalidation["Retry Re-validation"]
        GW_RDS_Retry{"Retry count below retry limit?"}
        Exit_IBAN["to IBAN and BIC Validation"]
    end

    subgraph CSR ["Client Service Representative"]
        CustomerContact["Customer Contact"]
        GW_CSR_Response{"Customer responded?"}
    end

    subgraph POL ["Payments Operations Lead"]
        EscalationAndCancellation["Escalation and Cancellation"]
        End_Cancelled(("Payment cancelled"))
    end

    Entry_Balance --> GW_CO_ParallelSplit
    Entry_FX --> GW_CO_ParallelSplit
    GW_CO_ParallelSplit --> SanctionsScreening
    GW_CO_ParallelSplit --> AMLRiskScoring
    SanctionsScreening --> GW_CO_ParallelJoin
    AMLRiskScoring --> GW_CO_ParallelJoin
    GW_CO_ParallelJoin --> PEPCheck
    PEPCheck --> GW_CO_ComplianceResult
    GW_CO_ComplianceResult -->|"no compliance result requires manual review"| ComplianceReleaseDecision
    GW_CO_ComplianceResult -->|"potential sanctions hit, AML score at or above the review threshold, high-risk corridor, or PEP match"| ManualComplianceReview
    ComplianceReleaseDecision --> ManualComplianceReview
    ManualComplianceReview --> GW_CO_Release
    GW_CO_Release -->|"payment released by compliance"| RoutingSelection
    GW_CO_Release -->|"payment rejected by compliance"| End_Rejected
    GW_CO_Release -->|"confirmed sanctions hit"| End_Frozen

    RoutingSelection --> GW_POA_Routing
    GW_POA_Routing -->|"amount below the high-value threshold and standard priority"| FeeCalculation
    GW_POA_Routing -->|"amount at or above the high-value threshold, or urgent priority"| FeeCalculation
    GW_POA_Routing -->|"no eligible rail for the corridor"| EscalationAndCancellation
    FeeCalculation --> RailSubmission
    RailSubmission --> AcknowledgementMonitoring
    AcknowledgementMonitoring --> GW_POA_Ack
    GW_POA_Ack -->|"no acknowledgement within the timeout and fewer than the maximum retransmissions made [acknowledgement retransmission loop]"| RailSubmission
    GW_POA_Ack -->|"negative acknowledgement received"| AutoRepair
    GW_POA_Ack -->|"no acknowledgement within the timeout and the maximum retransmissions made"| EscalationAndCancellation
    GW_POA_Ack -->|"positive acknowledgement received within the acknowledgement timeout"| Reconciliation

    Reconciliation --> GW_RRA_Return
    GW_RRA_Return -->|"return from the beneficiary bank or customer recall request received"| ReturnAndRecallHandling
    GW_RRA_Return -->|"no return or recall received"| PaymentReporting
    ReturnAndRecallHandling --> PaymentReporting
    PaymentReporting --> End_Completed

    Entry_IBAN --> AutoRepair
    Entry_Reachability --> AutoRepair
    AutoRepair --> GW_RDS_Confidence
    GW_RDS_Confidence -->|"auto-repair confidence below the minimum"| ManualRepairQueue
    GW_RDS_Confidence -->|"auto-repair confidence at or above the minimum"| RetryRevalidation
    ManualRepairQueue --> GW_RDS_ManualOutcome
    GW_RDS_ManualOutcome -->|"information from the customer is required"| CustomerContact
    GW_RDS_ManualOutcome -->|"payment repaired by the Repair Desk Specialist"| RetryRevalidation
    GW_RDS_ManualOutcome -->|"repair would change a protected field"| EscalationAndCancellation

    CustomerContact --> GW_CSR_Response
    GW_CSR_Response -->|"customer responded within the response window [Customer information loop]"| ManualRepairQueue
    GW_CSR_Response -->|"no customer response within the response window"| EscalationAndCancellation

    RetryRevalidation --> GW_RDS_Retry
    GW_RDS_Retry -->|"retry count below the retry limit [Repair re-validation loop]"| Exit_IBAN
    GW_RDS_Retry -->|"retry count has reached the retry limit"| EscalationAndCancellation

    EscalationAndCancellation --> End_Cancelled
```

<!-- okf:mermaid-transitions:start -->
- from decision after Balance, Limit and Four-Eyes Check -> parallel split gateway[^d1-p4]
- from decision after FX Determination -> parallel split gateway[^d1-p4]
- parallel split gateway -> Sanctions Screening[^d1-p4]
- parallel split gateway -> AML Risk Scoring[^d1-p4]
- Sanctions Screening -> parallel join gateway[^d1-p4]
- AML Risk Scoring -> parallel join gateway[^d1-p4]
- parallel join gateway -> PEP Check[^d1-p4]
- PEP Check -> potential sanctions hit, AML score at or above the review threshold, high-risk corridor, or PEP match -> Manual Compliance Review[^d1-p4]
- Manual Compliance Review -> payment released by compliance -> Routing Selection[^d1-p4]
- Manual Compliance Review -> payment rejected by compliance -> Payment rejected by compliance[^d1-p4]
- Manual Compliance Review -> confirmed sanctions hit -> Payment frozen (confirmed sanctions hit)[^d1-p4]
- Routing Selection -> amount below the high-value threshold and standard priority -> Fee Calculation[^d1-p4]
- Routing Selection -> amount at or above the high-value threshold, or urgent priority -> Fee Calculation[^d1-p4]
- Routing Selection -> no eligible rail for the corridor -> Escalation and Cancellation[^d1-p4]
- Fee Calculation -> Rail Submission[^d1-p4]
- Rail Submission -> Acknowledgement Monitoring[^d1-p4]
- Acknowledgement Monitoring -> no acknowledgement within the timeout and fewer than the maximum retransmissions made -> Rail Submission[^d1-p4]
- Acknowledgement Monitoring -> negative acknowledgement received -> Auto-Repair[^d1-p4]
- Acknowledgement Monitoring -> no acknowledgement within the timeout and the maximum retransmissions made -> Escalation and Cancellation[^d1-p4]
- Acknowledgement Monitoring -> positive acknowledgement received within the acknowledgement timeout -> Reconciliation[^d1-p4]
- Reconciliation -> return from the beneficiary bank or customer recall request received -> Return and Recall Handling[^d1-p4]
- Reconciliation -> no return or recall received -> Payment Reporting[^d1-p4]
- Return and Recall Handling -> Payment Reporting[^d1-p4]
- Auto-Repair -> auto-repair confidence below the minimum -> Manual Repair Queue[^d1-p4]
- Auto-Repair -> auto-repair confidence at or above the minimum -> Retry Re-validation[^d1-p4]
- Manual Repair Queue -> information from the customer is required -> Customer Contact[^d1-p4]
- Manual Repair Queue -> payment repaired by the Repair Desk Specialist -> Retry Re-validation[^d1-p4]
- Manual Repair Queue -> repair would change a protected field -> Escalation and Cancellation[^d1-p4]
- Customer Contact -> customer responded within the response window -> Manual Repair Queue[^d1-p4]
- Customer Contact -> no customer response within the response window -> Escalation and Cancellation[^d1-p4]
- Retry Re-validation -> retry count below the retry limit -> to IBAN and BIC Validation[^d1-p4]
- Retry Re-validation -> retry count has reached the retry limit -> Escalation and Cancellation[^d1-p4]
<!-- okf:mermaid-transitions:end -->



Caption: Swimlane diagram, second part: Compliance, Repair, Execution and Post-processing phases (Compliance Officer parallel split annotation: `Sanctions screening in parallel with AML scoring`).[^d1-p6]

# Conflicts

### Compliance Release Decision vs. Manual Compliance Review Sequence
- `D1.pdf#page=10`: Narrative text in Section 6.4 states: "Within the compliance phase, after Manual Compliance Review comes Compliance Release Decision."[^d1-p10]
- `D1.pdf#page=6`: The swimlane diagram routes `"no compliance result requires manual review"` to `Compliance Release Decision`, which then has an arrow `ComplianceReleaseDecision --> ManualComplianceReview` (and from `ManualComplianceReview` to `GW_CO_Release`), contradicting the narrative order (unresolved).[^d1-p6]

Related: [Overview](/overview/payment_processing_overview.md), [Intake & Validation](/phases/intake_and_validation.md), [Compliance](/phases/compliance.md), [Repair & Escalation](/phases/repair_and_escalation.md), [Conflicts & Discrepancies](/reference/conflicts_and_discrepancies.md)

[^d1-p4]: D1.pdf, p. 4
[^d1-p5]: D1.pdf, p. 5
[^d1-p6]: D1.pdf, p. 6
[^d1-p10]: D1.pdf, p. 10

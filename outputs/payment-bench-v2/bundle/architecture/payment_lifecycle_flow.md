---
type: Architecture
title: "Payment Lifecycle Flow, Concurrent Gateways, and Swimlanes"
description: "End-to-end payment lifecycle flow, concurrent compliance screening, repeating loops, and two-part swimlane diagrams for Northbridge Bank."
resource: "D1.pdf#page=5"
tags: [architecture, swimlane, flowchart, concurrent-processing, loops, mermaid]
status: stable
stale_after: "2027-03-01T00:00:00Z"
generated: { by: okf-bundle/gemini-4-hydrogen, at: "2026-09-01T00:00:00Z" }
verified:
  - { by: okf-bundle-verifier/gemini-4-hydrogen, at: "2026-12-17T10:17:31Z" }
sources:
  - { id: d1-p4, resource: "D1.pdf#page=4", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p5, resource: "D1.pdf#page=5", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p6, resource: "D1.pdf#page=6", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
  - { id: d1-p10, resource: "D1.pdf#page=10", title: "D1.pdf", last_modified: "2026-12-17T10:11:16Z" }
---

**Architecture** · Payment Lifecycle Flow & Swimlanes[^d1-p4]

# Lifecycle Structure
- Every payment passes through the **Intake**, **Validation**, and **Compliance** phases before execution.[^d1-p4]
- The **Repair** phase is entered only by payments that need correction or escalation.[^d1-p4]
- The **Post-processing** phase closes the life cycle of every executed payment.[^d1-p4]

# Concurrent Processing
- **Sanctions screening in parallel with AML scoring**: `Sanctions Screening` and `AML Risk Scoring` are carried out concurrently for each payment, and neither check waits for the result of the other.[^d1-p4][^d1-p6]

# Process Loops
- **Repair re-validation loop**: Payments enter `Auto-Repair` from `IBAN and BIC Validation`, from `Beneficiary Bank Reachability`, or after a negative rail acknowledgement; from `Retry Re-validation` the payment re-enters `IBAN and BIC Validation`. Each pass through `Retry Re-validation` counts against the retry limit, which bounds this loop.[^d1-p4]
- **Customer information loop**: Connects `Manual Repair Queue` with `Customer Contact` and is bounded by the customer response window.[^d1-p4]
- **Acknowledgement retransmission loop**: A payment for which the rail sends no acknowledgement in time is retransmitted to the same rail (`Rail Submission`); bounded by the maximum number of retransmissions.[^d1-p4]

# Swimlane Diagram — Part 1: Intake and Validation
```mermaid
flowchart TD
    subgraph POA["Payments Operations Analyst"]
        Start(("Start"))
        ChannelReceipt["Channel Receipt"]
        FormatValidation["Format Validation"]
        GW1{"Format valid?"}
        DuplicateCheck["Duplicate Check"]
        GW2{"Duplicate check passed?"}
        CutoffAssignment["Cut-off Assignment"]
        GW3{"Cut-off time check?"}
        FromRetry["from decision after Retry Re-validation"]
        IBANBICValidation["IBAN and BIC Validation"]
        GW4{"IBAN and BIC valid?"}
        BeneficiaryBankReachability["Beneficiary Bank Reachability"]
        ToAutoRepair1["to Auto-Repair"]
        GW5{"Beneficiary bank reachable and account open?"}
        DebtorAccountStatusCheck["Debtor Account Status Check"]
        ToAutoRepair2["to Auto-Repair"]
        GW6{"Debtor account active?"}
        BalanceLimitFourEyes["Balance, Limit and Four-Eyes Check"]
        GW7{"Balance, limit and four-eyes check passed?"}
        GW8{"Payment currency is EUR?"}
        FXDetermination["FX Determination"]
        ToParallelBlock1["to parallel block before Sanctions Screening"]
        GW9{"Currency supported and FX quote within tolerance?"}
        ToParallelBlock2["to parallel block before Sanctions Screening"]
        End_Rejected(("Rejected"))
    end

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
    GW6 -->|"debtor account active"| BalanceLimitFourEyes
    GW6 -->|"debtor account blocked or closed"| End_Rejected

    BalanceLimitFourEyes --> GW7
    GW7 -->|"sufficient balance, within daily limit, and four-eyes approval given where required"| GW8
    GW7 -->|"insufficient available balance or daily customer limit exceeded"| End_Rejected
    GW7 -->|"four-eyes approval declined"| End_Rejected

    GW8 -->|"payment currency is not EUR"| FXDetermination
    GW8 -->|"payment currency is EUR"| ToParallelBlock1

    FXDetermination --> GW9
    GW9 -->|"currency supported and FX quote within tolerance"| ToParallelBlock2
    GW9 -->|"currency not supported"| End_Rejected
```

<!-- okf:mermaid-transitions:start -->
- Channel Receipt -> Format Validation[^d1-p5]
- Format Validation -> message is valid against the NBX-pacs schema and all mandatory fields are present -> Duplicate Check[^d1-p5]
- Format Validation -> message is invalid, has a missing mandatory field or an unsupported message version -> Rejected[^d1-p5]
- Duplicate Check -> no matching instruction within the duplicate window, or suspected duplicate released by the Payments Operations Analyst -> Cut-off Assignment[^d1-p5]
- Duplicate Check -> duplicate confirmed by the Payments Operations Analyst -> Rejected[^d1-p5]
- Cut-off Assignment -> received before the applicable cut-off -> IBAN and BIC Validation[^d1-p5]
- Cut-off Assignment -> received after the applicable cut-off or requested execution date in the past -> IBAN and BIC Validation[^d1-p5]
- IBAN and BIC Validation -> IBAN and BIC are valid -> Beneficiary Bank Reachability[^d1-p5]
- IBAN and BIC Validation -> IBAN or BIC invalid -> to Auto-Repair[^d1-p5]
- IBAN and BIC Validation -> debtor and beneficiary accounts are identical -> Rejected[^d1-p5]
- Beneficiary Bank Reachability -> beneficiary bank reachable on at least one rail and beneficiary account open -> Debtor Account Status Check[^d1-p5]
- Beneficiary Bank Reachability -> beneficiary bank unreachable or suspended, or beneficiary account closed -> to Auto-Repair[^d1-p5]
- Debtor Account Status Check -> debtor account active -> Balance, Limit and Four-Eyes Check[^d1-p5]
- Debtor Account Status Check -> debtor account blocked or closed -> Rejected[^d1-p5]
- Balance, Limit and Four-Eyes Check -> sufficient balance, within daily limit, and four-eyes approval given where required -> Payment currency is EUR?[^d1-p5]
- Balance, Limit and Four-Eyes Check -> insufficient available balance or daily customer limit exceeded -> Rejected[^d1-p5]
- Balance, Limit and Four-Eyes Check -> four-eyes approval declined -> Rejected[^d1-p5]
- Balance, limit and four-eyes check passed? -> payment currency is not EUR -> FX Determination[^d1-p5]
- Balance, limit and four-eyes check passed? -> payment currency is EUR -> to parallel block before Sanctions Screening[^d1-p5]
- FX Determination -> currency supported and FX quote within tolerance -> to parallel block before Sanctions Screening[^d1-p5]
- FX Determination -> currency not supported -> Rejected[^d1-p5]
<!-- okf:mermaid-transitions:end -->


[^d1-p5]

# Swimlane Diagram — Part 2: Compliance, Repair, Execution and Post-processing
```mermaid
flowchart TD
    subgraph Compliance_Officer["Compliance Officer"]
        From_Balance_Limit["from decision after Balance, Limit and Four-Eyes Check"]
        From_FX["from decision after FX Determination"]
        GW_Comp_Split{"parallel split gateway"}
        Sanctions_Screening["Sanctions Screening"]
        AML_Scoring["AML Risk Scoring"]
        GW_Comp_Join{"parallel join gateway"}
        PEP_Check["PEP Check"]
        GW_Comp_Result{"Compliance result?"}
        Compliance_Release["Compliance Release Decision"]
        Manual_Compliance["Manual Compliance Review"]
        GW_Comp_Decision{"Compliance decision?"}
        End_Rejected(("Payment rejected by compliance"))
        End_Frozen(("Payment frozen (confirmed sanctions hit)"))

        From_Balance_Limit --> GW_Comp_Split
        From_FX --> GW_Comp_Split
        GW_Comp_Split --> Sanctions_Screening
        GW_Comp_Split --> AML_Scoring
        Sanctions_Screening --> GW_Comp_Join
        AML_Scoring --> GW_Comp_Join
        GW_Comp_Join --> PEP_Check
        PEP_Check --> GW_Comp_Result
        GW_Comp_Result -->|"no compliance result requires manual review"| Compliance_Release
        GW_Comp_Result -->|"potential sanctions hit, AML score at or above the review threshold, high-risk corridor, or PEP match"| Manual_Compliance
        Compliance_Release --> Manual_Compliance
        Manual_Compliance --> GW_Comp_Decision
        GW_Comp_Decision -->|"payment rejected by compliance"| End_Rejected
        GW_Comp_Decision -->|"confirmed sanctions hit"| End_Frozen
    end

    subgraph Payments_Operations_Analyst["Payments Operations Analyst"]
        Routing_Selection["Routing Selection"]
        GW_Routing{"Routing and priority?"}
        Fee_Calculation["Fee Calculation"]
        Rail_Submission["Rail Submission"]
        Ack_Monitoring["Acknowledgement Monitoring"]
        GW_Ack{"Acknowledgement received?"}

        Routing_Selection --> GW_Routing
        GW_Routing -->|"amount below the high-value threshold and standard priority"| Fee_Calculation
        GW_Routing -->|"amount at or above the high-value threshold, or urgent priority"| Fee_Calculation
        Fee_Calculation --> Rail_Submission
        Rail_Submission --> Ack_Monitoring
        Ack_Monitoring --> GW_Ack
        GW_Ack -->|"no acknowledgement within the timeout and fewer than the maximum retransmissions made [acknowledgement retransmission loop]"| Rail_Submission
    end

    subgraph Repair_Desk_Specialist["Repair Desk Specialist"]
        From_IBAN_BIC["from decision after IBAN and BIC Validation"]
        From_Beneficiary_Bank["from decision after Beneficiary Bank Reachability"]
        Auto_Repair["Auto-Repair"]
        GW_Auto_Repair{"Auto-repair confidence?"}
        Manual_Repair_Queue["Manual Repair Queue"]
        GW_Manual_Repair{"Manual repair outcome?"}
        Retry_Revalidation["Retry Re-validation"]
        GW_Retry_Count{"Retry count?"}
        To_IBAN_BIC["to IBAN and BIC Validation"]

        From_IBAN_BIC --> Auto_Repair
        From_Beneficiary_Bank --> Auto_Repair
        Auto_Repair --> GW_Auto_Repair
        GW_Auto_Repair -->|"auto-repair confidence below the minimum"| Manual_Repair_Queue
        GW_Auto_Repair -->|"auto-repair confidence at or above the minimum"| Retry_Revalidation
        Manual_Repair_Queue --> GW_Manual_Repair
        GW_Manual_Repair -->|"payment repaired by the Repair Desk Specialist"| Retry_Revalidation
        Retry_Revalidation --> GW_Retry_Count
        GW_Retry_Count -->|"retry count below the retry limit [Repair re-validation loop]"| To_IBAN_BIC
    end

    subgraph Client_Service_Representative["Client Service Representative"]
        Customer_Contact["Customer Contact"]
        GW_Customer_Response{"Customer responded?"}

        Customer_Contact --> GW_Customer_Response
    end

    subgraph Reconciliation_Reporting_Analyst["Reconciliation & Reporting Analyst"]
        Reconciliation["Reconciliation"]
        GW_Return_Recall{"Return or recall received?"}
        Return_Recall_Handling["Return and Recall Handling"]
        Payment_Reporting["Payment Reporting"]
        End_Completed(("Payment completed"))

        Reconciliation --> GW_Return_Recall
        GW_Return_Recall -->|"return from the beneficiary bank or customer recall request received"| Return_Recall_Handling
        GW_Return_Recall -->|"no return or recall received"| Payment_Reporting
        Return_Recall_Handling --> Payment_Reporting
        Payment_Reporting --> End_Completed
    end

    subgraph Payments_Operations_Lead["Payments Operations Lead"]
        Escalation_Cancellation["Escalation and Cancellation"]
        End_Cancelled(("Payment cancelled"))

        Escalation_Cancellation --> End_Cancelled
    end

    GW_Comp_Decision -->|"payment released by compliance"| Routing_Selection
    GW_Routing -->|"no eligible rail for the corridor"| Escalation_Cancellation
    GW_Ack -->|"negative acknowledgement received"| Auto_Repair
    GW_Ack -->|"positive acknowledgement received within the acknowledgement timeout"| Reconciliation
    GW_Ack -->|"no acknowledgement within the timeout and the maximum retransmissions made"| Escalation_Cancellation
    GW_Manual_Repair -->|"information from the customer is required"| Customer_Contact
    GW_Manual_Repair -->|"repair would change a protected field"| Escalation_Cancellation
    GW_Retry_Count -->|"retry count has reached the retry limit"| Escalation_Cancellation
    GW_Customer_Response -->|"customer responded within the response window [Customer information loop]"| Manual_Repair_Queue
    GW_Customer_Response -->|"no customer response within the response window"| Escalation_Cancellation
```

<!-- okf:mermaid-transitions:start -->
- from decision after Balance, Limit and Four-Eyes Check -> parallel split gateway[^d1-p6]
- from decision after FX Determination -> parallel split gateway[^d1-p6]
- parallel split gateway -> Sanctions Screening[^d1-p6]
- parallel split gateway -> AML Risk Scoring[^d1-p6]
- Sanctions Screening -> parallel join gateway[^d1-p6]
- AML Risk Scoring -> parallel join gateway[^d1-p6]
- parallel join gateway -> PEP Check[^d1-p6]
- PEP Check -> potential sanctions hit, AML score at or above the review threshold, high-risk corridor, or PEP match -> Manual Compliance Review[^d1-p6]
- Manual Compliance Review -> payment rejected by compliance -> Payment rejected by compliance[^d1-p6]
- Manual Compliance Review -> confirmed sanctions hit -> Payment frozen (confirmed sanctions hit)[^d1-p6]
- Routing Selection -> amount below the high-value threshold and standard priority -> Fee Calculation[^d1-p6]
- Routing Selection -> amount at or above the high-value threshold, or urgent priority -> Fee Calculation[^d1-p6]
- Fee Calculation -> Rail Submission[^d1-p6]
- Rail Submission -> Acknowledgement Monitoring[^d1-p6]
- Acknowledgement Monitoring -> no acknowledgement within the timeout and fewer than the maximum retransmissions made -> Rail Submission[^d1-p6]
- Auto-Repair -> auto-repair confidence below the minimum -> Manual Repair Queue[^d1-p6]
- Auto-Repair -> auto-repair confidence at or above the minimum -> Retry Re-validation[^d1-p6]
- Manual Repair Queue -> payment repaired by the Repair Desk Specialist -> Retry Re-validation[^d1-p6]
- Retry Re-validation -> retry count below the retry limit -> to IBAN and BIC Validation[^d1-p6]
- Reconciliation -> return from the beneficiary bank or customer recall request received -> Return and Recall Handling[^d1-p6]
- Reconciliation -> no return or recall received -> Payment Reporting[^d1-p6]
- Return and Recall Handling -> Payment Reporting[^d1-p6]
- Manual Compliance Review -> payment released by compliance -> Routing Selection[^d1-p6]
- Routing Selection -> no eligible rail for the corridor -> Escalation and Cancellation[^d1-p6]
- Acknowledgement Monitoring -> negative acknowledgement received -> Auto-Repair[^d1-p6]
- Acknowledgement Monitoring -> positive acknowledgement received within the acknowledgement timeout -> Reconciliation[^d1-p6]
- Acknowledgement Monitoring -> no acknowledgement within the timeout and the maximum retransmissions made -> Escalation and Cancellation[^d1-p6]
- Manual Repair Queue -> information from the customer is required -> Customer Contact[^d1-p6]
- Manual Repair Queue -> repair would change a protected field -> Escalation and Cancellation[^d1-p6]
- Retry Re-validation -> retry count has reached the retry limit -> Escalation and Cancellation[^d1-p6]
- Customer Contact -> customer responded within the response window -> Manual Repair Queue[^d1-p6]
- Customer Contact -> no customer response within the response window -> Escalation and Cancellation[^d1-p6]
<!-- okf:mermaid-transitions:end -->


[^d1-p6]

# Conflicts
### Compliance Release Decision vs. Manual Compliance Review Sequence
- `D1.pdf#page=6` (Swimlane diagram, second part): Draws `Compliance_Release --> Manual_Compliance` and `Manual_Compliance --> GW_Comp_Decision` (and routes `"no compliance result requires manual review"` from `GW_Comp_Result` into `Compliance_Release`).[^d1-p6]
- `D1.pdf#page=10` (Section 6.4 Manual Compliance Review): States "Within the compliance phase, after Manual Compliance Review comes Compliance Release Decision."[^d1-p10]
- This discrepancy between the diagram arrows and the narrative text is unresolved; both sources are reported without declaring a winner.[^d1-p6][^d1-p10]

Related: [Northbridge Bank Outgoing Cross-Border Payment Process Overview](/overview/payment_process_overview.md) · [Intake and Validation](/procedures/intake_and_validation.md) · [Compliance Screening](/procedures/compliance_screening.md) · [Repair and Escalation](/procedures/repair_and_escalation.md) · [Execution and Post-Processing](/procedures/execution_and_post_processing.md)

[^d1-p4]: D1.pdf, p. 4
[^d1-p5]: D1.pdf, p. 5
[^d1-p6]: D1.pdf, p. 6
[^d1-p10]: D1.pdf, p. 10

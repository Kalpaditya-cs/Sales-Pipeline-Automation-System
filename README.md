# Enterprise Contract, PO & Sales Pipeline Automation System (Microsoft 365)

![Microsoft 365](https://img.shields.io/badge/Microsoft_365-Standard_Connectors_Only-0078D4?style=flat-square&logo=microsoft)
![SharePoint Online](https://img.shields.io/badge/SharePoint_Online-Relational_Lists-038387?style=flat-square)
![Power Automate](https://img.shields.io/badge/Power_Automate-3_Production_Flows-0066FF?style=flat-square)
![Microsoft Teams](https://img.shields.io/badge/Microsoft_Teams-Embedded_Hub-6264A7?style=flat-square)

> **Note on Confidentiality:** This system was architected and deployed inside a private enterprise Microsoft 365 tenant. This repository serves as a sanitized architectural blueprint containing the relational schema, workflow logic, expressions, and JSON form formatting using placeholder data.

---

## Overview

Replaced fragmented spreadsheets, email chains, and local folders with a centralized, auditable **Contract, Purchase Order (PO), and Sales Pipeline Management System** built entirely on **standard Microsoft 365 licensing** (zero premium connectors, zero Dataverse costs, zero third-party SaaS dependencies).

The platform establishes a single source of truth that strictly separates **potential pipeline** from **confirmed revenue**, validates commercial data before ERP/Finance handover, automates compliance escalations, and embeds directly inside **Microsoft Teams**.

---

## Business Problems Solved

| Operational Gap | Root Cause | Engineered Solution |
| :--- | :--- | :--- |
| **Scattered Contract Visibility** | Agreements and POs spread across emails and drives | Centralized `Master Agreements & Pipeline` SharePoint List + `Agreement Documents` Library |
| **Blurred Revenue Reporting** | Draft proposals mixed with legally binding deals | Strict `Sales Stage` gating feeding 5 isolated Executive Dashboard views |
| **Multi-Project / Multi-PO Complexity** | Free-text project names caused duplicates and broken reporting | Relational Lookup architecture (`Customer → Project → Multiple Agreements/POs`) |
| **Invoicing Errors** | Incomplete commercial data handed over to Finance | Automated **Finance Handover Gate** enforcing mandatory field validation before ERP entry |
| **Missing Signed Contracts** | Deals marked "Signed" without uploading executed PDFs | Daily **Missing Document Auditor** with 3-day grace period and manager escalation |
| **Missed Contract Renewals** | Manual calendar tracking for expiry dates | Automated **90-Day Contract Expiry Assistant** alerting Account Executives daily |

---

## Relational Database Architecture

To prevent typos and support one customer having multiple projects—and each project having multiple Agreements and Purchase Orders—the database is structured across two connected SharePoint Lists and one SharePoint Document Library:

```mermaid
erDiagram
    MASTER_PROJECTS ||--o{ MASTER_AGREEMENTS_PIPELINE : "Project (Lookup)"
    MASTER_AGREEMENTS_PIPELINE ||--o| AGREEMENT_DOCUMENTS : "Linked via Agreement ID & URL"

    MASTER_PROJECTS {
        int ID PK
        string Title "Project Name (e.g., Nordic ERP Rollout)"
        string CustomerName "Parent Customer (e.g., Acme Corp)"
    }

    MASTER_AGREEMENTS_PIPELINE {
        int ID PK
        string AgreementID "Unique Ref (e.g., AGR-1001)"
        string CustomerName "Title Column"
        lookup Project "Lookup -> Master Projects"
        choice RecordType "Opportunity | License | PO | Amendment"
        choice SalesStage "Opportunity | Proposal | Pending Approval | Signed | Closed Lost | Expired"
        currency TotalValue
        date EffectiveDate
        date ExpiryDate
        choice BillingFrequency "Monthly | Annually | One-time"
        person Owner "M365 Directory User"
        string SignedDocLink "URL to SharePoint PDF"
        date MissingDocAlertDate "Anti-spam tracking stamp"
        choice FinanceStatus "Not Ready | Validation Required | Ready to Invoice | Invoiced"
        boolean SubmitToFinance "Loop-safe handover toggle"
    }

    AGREEMENT_DOCUMENTS {
        file SignedPDF "Executed Contract / PO"
        string AgreementID "Metadata tag matching Master List"
    }
```

---

## Production Power Automate Workflows

All workflows rely strictly on standard connectors (**SharePoint**, **Office 365 Outlook**, **Microsoft Teams**) and implement loop-safe trigger conditions and anti-spam date stamping.

### Flow 1: Missing Document Auditor (Compliance & Escalation)
* **Trigger:** Scheduled daily at `09:00 AM`
* **Logic:** Queries items where `Sales Stage = Signed` and `Signed Doc Link` is empty. Uses a `Missing Doc Alert Date` stamp to prevent daily inbox spam while enforcing a **3-day grace period** before escalating to Management.

```mermaid
flowchart TD
    A[Daily Recurrence - 9:00 AM] --> B[Get Items: Master Agreements & Pipeline]
    B --> C{Signed AND Signed Doc Link Empty?}
    C -->|No| D[Skip Record]
    C -->|Yes| E{Alert Date Blank?}
    E -->|Yes - Day 1| F[Email Owner: Upload Signed PDF]
    F --> G[Stamp Today's Date in Alert Date]
    E -->|No| H{Alert Date >= 3 Days Ago?}
    H -->|No - Grace Period| D
    H -->|Yes - Overdue| I[Send Escalation Email: Owner + CC Management]
```

### Flow 2: Finance Handover Gate (ERP-Ready Data Validation)
* **Trigger:** When an item is created or modified (protected by a **Trigger Condition** checking `SubmitToFinance eq true` to eliminate infinite self-trigger loops).
* **Logic:** Acts as an automated bouncer before Finance enters billing data into the accounting/ERP system (e.g., Tripletex).

```mermaid
flowchart TD
    A[Trigger: Item Modified & SubmitToFinance = Yes] --> B{Sales Stage = Signed?}
    B -->|No| F[Reset Toggle to No & Email Owner]
    B -->|Yes| C{All Mandatory Fields Filled?<br/>Value, Effective Date, Billing Freq, PDF Link}
    C -->|Yes| D[Update Finance Status = Ready to Invoice<br/>Reset SubmitToFinance = No]
    D --> E[Email Finance Team with Direct Link]
    C -->|No| G[Update Finance Status = Validation Required<br/>Reset SubmitToFinance = No]
    G --> H[Email Owner Listing Missing Fields]
```

**Loop-Safe Trigger Condition Expression:**
```text
@and(
  equals(triggerOutputs()?['body/SubmitToFinance'], true),
  not(equals(triggerOutputs()?['body/FinanceStatus/Value'], 'Ready to Invoice'))
)
```

### Flow 3: 90-Day Contract Expiry Assistant (Proactive Renewals)
* **Trigger:** Scheduled daily at `08:00 AM`
* **Logic:** Filters out drafts, lost deals, and perpetual agreements (null expiry dates), then matches contracts expiring in exactly 90 days using ISO date prefix matching.

```mermaid
flowchart TD
    A[Daily Recurrence - 8:00 AM] --> B[Get Items: Master Agreements & Pipeline]
    B --> C{Sales Stage = Signed AND Expiry Date != null?}
    C -->|No| D[Skip Record]
    C -->|Yes| E{Expiry Date starts with Today + 90 Days?}
    E -->|No| D
    E -->|Yes| F[Email Owner: 90-Day Renewal Alert + Value + Item Link]
```

**Date Matching Expression (avoids UTC timestamp mismatch):**
```text
addDays(utcNow(), 90, 'yyyy-MM-dd')
```

---

## Executive Dashboard & Teams Hub

Five pre-filtered Microsoft List views were embedded onto a single **SharePoint Executive Dashboard** page and pinned as native tabs inside a dedicated **`Sales & Pipeline` Microsoft Teams channel**:

1. **Pipeline View:** `Sales Stage` is `Opportunity`, `Proposal`, or `Pending Approval` (strictly isolated from confirmed revenue).
2. **Active Confirmed Business:** `Sales Stage = Signed` (supports instant `Group by Project` hierarchy rollup).
3. **Missing Documents:** `Sales Stage = Signed` AND `Signed Doc Link` is empty.
4. **Upcoming Renewals:** `Sales Stage = Signed` AND `Expiry Date <= [Today]+90`.
5. **Finance Queue:** `Finance Status = Ready to Invoice`.

---

## Custom UX: Sectioned JSON Intake Form

To maximize sales team adoption without building a separate Power App, the native SharePoint form body was customized using SharePoint JSON Layout Formatting to group inputs into 3 logical stages:

```json
{
  "sections": [
    {
      "displayname": "1. Client & Deal Info",
      "fields": [
        "Customer Name",
        "Project",
        "Record Type",
        "Sales Stage"
      ]
    },
    {
      "displayname": "2. Financials & Dates",
      "fields": [
        "Total Value",
        "Billing Frequency",
        "Effective Date",
        "Expiry Date",
        "Finance Status",
        "Submit to Finance"
      ]
    },
    {
      "displayname": "3. Compliance & Admin",
      "fields": [
        "Agreement ID",
        "Signed Doc Link",
        "Missing Doc Alert Date",
        "Owner"
      ]
    }
  ]
}
```

---

## Security, Governance & Architectural Trade-Offs

* **Role-Based Access Control (RBAC):** Broke permission inheritance on `Master Agreements & Pipeline` and `Master Projects`:
  * **Management / Admins (Full Control):** Manage schema, views, and master project lists.
  * **Sales & Finance (Contribute):** Add/edit deal records and trigger handovers, without ability to modify columns, views, or list structure.
  * **Stakeholders (Read):** Dashboard visibility only.
* **Auditability:** Enabled SharePoint **Version History (50 versions)** across all lists and the Document Library to preserve full pre-signing negotiation trails and allow instant rollback.
* **Known Standard M365 Limitation & Roadmap:** Native Microsoft Lists does not support column-level locking after a record reaches `Signed`. This architecture mitigates risk via Version History + RBAC, with **Phase 2** planned to deploy **Flow 4 (Post-Signature Change Monitor)** using SharePoint `Get changes for an item or a file` to alert management immediately if finalized financial values are modified post-signature.

---

## Documentation & User Enablement

Delivered two tailored, step-by-step operational manuals alongside deployment to ensure zero-friction onboarding:
* **Management User Manual (CEO):** Dashboard navigation, `Group by Project` rollups, adding approved records to `Master Projects`, and handling 3-day compliance escalations.
* **Sales Team User Manual:** Teams hub entry, sectioned form logging, stacking multiple POs under one project, PDF linking, and using the `Submit to Finance` toggle.

---

## Suggested Repository Structure

```text
m365-contract-pipeline-automation/
├── README.md
├── assets/
│   ├── executive-dashboard-dummy.png   # Redacted/dummy-data dashboard screenshot
│   ├── json-intake-form-dummy.png      # 3-section form screenshot
│   └── power-automate-logic.png        # Sanitized flow diagram screenshot
└── config/
    └── sharepoint-form-layout.json     # Reusable JSON body formatting config
```

# Vendor Lifecycle Governance: AI SaaS Integration

Built against a real Sr. Information Security & Privacy Analyst job posting. It takes an AI meeting assistant from intake to a conditional go-live decision, then runs lifecycle actions across a 5-vendor portfolio.

All companies, vendors and data are fictional.

## Scenario

Harborline Data is a 2,500-person SaaS company on Microsoft 365. Sales asked for Quillon AI, an AI meeting assistant that joins Teams calls, summarizes them and syncs notes to Salesforce.

## Data flows

```mermaid
flowchart LR
  subgraph Harborline
    Entra[Entra ID]
    Teams[Microsoft Teams]
    EXO[Exchange Online]
    SP[SharePoint site]
  end
  subgraph Quillon["Quillon AI (AWS US)"]
    Q[Quillon platform]
  end
  subgraph Fourth["Fourth parties"]
    TR[Transcription provider]
    LLM[LLM provider]
  end
  SF[Salesforce]
  Entra -- "DF-01 SSO / DF-02 SCIM" --> Q
  Teams -- "DF-03 audio, video, transcripts" --> Q
  EXO -- "DF-04 calendar events" --> Q
  Q -- "DF-05 audio" --> TR
  Q -- "DF-06 transcript text" --> LLM
  Q -- "DF-07 summaries" --> SF
  Q -- "DF-08 summaries" --> SP
```

## What's in the workbook

| Tab | What it shows | Posting responsibility |
|---|---|---|
| Inventory | 5 vendors across 17 fields | Centralized inventory of vendors, systems and integrations |
| Intake, Tiering | Business request and a 6-factor inherent risk score | Intake and due diligence |
| Evidence, Findings, CUECs | SOC 2 and DPA review, 20 findings, CUECs mapped to internal controls | Review vendor security documentation and audit reports |
| AI Assessment | 12 items across security, efficiency, ethical use and governance, mapped to NIST AI RMF and ISO 42001 | Assess vendor AI capabilities |
| Permissions, Data Flows | Microsoft Graph and Salesforce permission review, 8 mapped data flows | Review vendor integrations |
| UAT Plan, Defect Log, Sign-Off | 12 tests, 5 defects, 6 stakeholder sign-offs | Lead UAT and stakeholder sign-off |
| Contract, Lifecycle | 11 clause requirements; renewal, reassessment, change review and offboarding actions | Contract negotiation and vendor lifecycle |

## Key decisions

- Tiered Quillon at 17 of 18. Tenant-wide Graph consent made system access high risk even though users sign in through SSO.
- Rated the carved-out LLM and transcription providers as High. The SOC 2 opinion stops at Quillon's boundary.
- Narrowed tenant-wide meeting and file permissions and removed 2 permissions the business purpose didn't need.
- Closed findings only on passing UAT evidence. 5 of 20 closed that way.
- Approved with conditions. 3 retests and 5 contract clauses gate go-live.

## Files

- [Approval memo](approval-memo.md)
- [Workbook](P6%20Vendor%20Lifecycle%20Inventory.xlsx)
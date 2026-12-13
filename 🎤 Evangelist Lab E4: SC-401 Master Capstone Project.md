# 🔷 Evangelist Lab E4: SC-401 Master Capstone Project

> ## 🏦 Design, Implement, Govern, and Present an End-to-End Microsoft Purview Data Security Program for a Global Financial Institution

---

# 🎯 Capstone Objective

This Evangelist-Level Capstone Project serves as the culmination of the entire SC-401 learning journey and simulates a real-world consulting engagement for a multinational financial services organization.

The learner will act as a:

✅ Microsoft Security Architect

✅ Microsoft Purview Consultant

✅ Data Protection Advisor

✅ Compliance Strategist

✅ Security Evangelist

✅ Executive Presenter

✅ Customer Workshop Lead

The objective is to design and implement a complete Microsoft Purview-based Data Security, Compliance, Governance, and AI Protection program and present it as a professional consulting engagement.

---

# 🎙️ Executive Summary

Global financial organizations operate under strict regulatory expectations while managing large volumes of:

- Customer Information
- Financial Records
- Payment Data
- Regulatory Reports
- Executive Documents
- AI-accessible Knowledge Repositories

The organization requires a Microsoft Purview implementation capable of delivering:

✅ Data Discovery

✅ Classification

✅ Sensitivity Labeling

✅ Auto-Labeling

✅ Data Loss Prevention

✅ Endpoint DLP

✅ Retention Management

✅ Insider Risk Monitoring

✅ Audit & Investigation

✅ Microsoft Copilot Governance

✅ AI Risk Management

This capstone project combines all SC-401 learning domains into a single end-to-end implementation and governance framework.

---

# 🏢 Customer Scenario

## Organization

### GlobalTrust Financial Group

```text
Industry: Banking & Financial Services

Employees: 25,000

Countries: 18

Customers: 12 Million

Microsoft 365 E5 Environment
```

---

## Existing Technology Stack

✅ Microsoft Entra ID

✅ Exchange Online

✅ SharePoint Online

✅ OneDrive

✅ Microsoft Teams

✅ Microsoft Defender XDR

✅ Microsoft Sentinel

✅ Microsoft 365 Copilot

✅ Microsoft Purview

---

# 🚨 Key Business Challenges

| Challenge | Impact |
|------------|---------|
| Unclassified Data | High |
| PCI Data Exposure | Critical |
| GDPR Compliance | Critical |
| Insider Risk | High |
| External Sharing | High |
| Regulatory Audits | Critical |
| Copilot Data Exposure | High |
| Data Lifecycle Governance | High |

---

# 🎯 Project Deliverables

At the end of this Capstone, create and present:

✅ Architecture Diagram

✅ Governance Framework

✅ Executive Presentation

✅ Operations Runbook

✅ Security Operations Guide

✅ Risk Register

✅ Copilot Readiness Assessment

✅ Data Protection Roadmap

---

# 🏗️ End-to-End Architecture Overview

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB

Users

--> EntraID[Microsoft Entra ID]

EntraID

--> M365[Microsoft 365]

M365

--> Purview[Microsoft Purview]

Purview

--> Labels[Sensitivity Labels]

Purview

--> DLP[DLP Policies]

Purview

--> EndpointDLP[Endpoint DLP]

Purview

--> Retention[Retention]

Purview

--> InsiderRisk[Insider Risk]

Purview

--> Audit[Audit]

Purview

--> DSPM[DSPM for AI]

DSPM

--> Copilot[Microsoft Copilot]

Defender[Microsoft Defender XDR]

--> Sentinel[Microsoft Sentinel]

Purview

--> Sentinel

Sentinel

--> SOC[Security Operations]

SOC

--> Governance[Governance Team]
```

---

# 📋 Project Phase 1: Data Discovery & Classification

## Objective

Discover sensitive information across Microsoft 365 workloads.

---

# 🛠️ Step 1: Review Data Estate

Navigate:

```text
Microsoft Purview

Content Explorer
```

---

Discover:

✅ Customer PII

✅ Financial Records

✅ PCI Data

✅ Executive Documents

✅ Regulatory Content

---

## Expected Outcome

Baseline sensitive data inventory established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ContentExplorerInventory.png
```

---

# 🛠️ Step 2: Design Classification Framework

## Classification Hierarchy

```text
Public

Internal

Confidential

Highly Confidential

──────────────────

Highly Confidential - GDPR

Highly Confidential - PCI

Highly Confidential - Financial

Highly Confidential - Executive
```

---

## Expected Outcome

Enterprise-wide classification model approved.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-ClassificationFramework.png
```

---

# 📋 Project Phase 2: Sensitivity Labels & Auto-Labeling

---

# 🛠️ Step 3: Create Sensitivity Labels

Create:

✅ Confidential

✅ Highly Confidential

✅ GDPR Protected

✅ PCI Protected

✅ Financial Restricted

✅ Executive Confidential

---

Enable:

✅ Encryption

✅ Content Marking

✅ Visual Classification

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-SensitivityLabels.png
```

---

# 🛠️ Step 4: Configure Auto-Labeling

Auto-Apply To:

✅ Credit Cards

✅ Passport Numbers

✅ Bank Accounts

✅ Customer Records

✅ Employee Records

---

Expected Outcome:

```text
Automatic Protection of Sensitive Content
```

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-AutoLabelingPolicy.png
```

---

# 📋 Project Phase 3: Data Loss Prevention

---

# 🛠️ Step 5: Deploy Financial Services DLP

Protect:

✅ PCI Data

✅ Customer Data

✅ Financial Reports

✅ Executive Documents

---

Workloads:

✅ Exchange

✅ Teams

✅ SharePoint

✅ OneDrive

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-DLPPolicies.png
```

---

# 🛠️ Step 6: Validate DLP Protection

Generate test events:

✅ External Sharing

✅ Email Transmission

✅ Teams Sharing

✅ Cloud Uploads

---

Verify:

✅ Detection

✅ Alerting

✅ Policy Actions

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-DLPValidation.png
```

---

# 📋 Project Phase 4: Endpoint DLP

---

# 🛠️ Step 7: Configure Endpoint Controls

Configure:

✅ USB Controls

✅ Printing Restrictions

✅ Clipboard Monitoring

✅ Browser Upload Monitoring

---

Expected Outcome

Enterprise endpoint data protection operational.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-EndpointDLP.png
```

---

# 📋 Project Phase 5: Retention Governance

---

# 🛠️ Step 8: Create Retention Framework

| Data Type | Retention |
|------------|------------|
| Financial Records | 7 Years |
| Audit Records | 7 Years |
| Contracts | 10 Years |
| Executive Reports | Permanent |
| Customer Records | 5 Years |

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-RetentionFramework.png
```

---

# 📋 Project Phase 6: Insider Risk Management

---

# 🛠️ Step 9: Deploy Insider Risk Policies

Enable:

✅ Data Theft

✅ Departing Employees

✅ Privileged Users

✅ Security Violations

---

Risk Indicators:

✅ Mass Download

✅ USB Transfer

✅ Cloud Upload

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-InsiderRiskPolicies.png
```

---

# 📋 Project Phase 7: Audit & Investigations

---

# 🛠️ Step 10: Enable Audit Premium

Validate:

✅ User Activity

✅ File Access

✅ Administrative Changes

✅ Compliance Actions

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-AuditPremium.png
```

---

# 📋 Project Phase 8: AI Security & Copilot Governance

---

# 🛠️ Step 11: Perform DSPM for AI Assessment

Review:

✅ Overshared Sites

✅ Sensitive Data

✅ Permission Risks

✅ Copilot Exposure

---

Assessment Outcome:

```text
Copilot Readiness Score
```

---

# 📸 Screenshot Placeholder

```text
Screenshot-11-DSPMAssessment.png
```

---

# 🛠️ Step 12: Perform Copilot Validation

Prompt Examples:

```text
Show sensitive financial reports.

Summarize executive strategy.

Locate customer data repositories.
```

---

Verify:

✅ Restricted Access

✅ Proper Permissions

✅ Data Governance

---

# 📸 Screenshot Placeholder

```text
Screenshot-12-CopilotValidation.png
```

---

# 🏛️ Deliverable 1: Architecture Diagram

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB

User

--> EntraID

EntraID

--> M365

M365

--> Purview

Purview

--> Classification

Purview

--> Labels

Purview

--> DLP

Purview

--> EndpointDLP

Purview

--> Retention

Purview

--> InsiderRisk

Purview

--> Audit

Purview

--> DSPM

DSPM

--> Copilot

Defender

--> Sentinel

Purview

--> Sentinel
```

---

# 🏛️ Deliverable 2: Governance Framework

## Security Governance Board

### Security Team

Responsible For:

✅ Security Controls

✅ DLP

✅ Insider Risk

---

### Compliance Team

Responsible For:

✅ Regulatory Mapping

✅ Audit

✅ Retention

---

### Data Owners

Responsible For:

✅ Classification

✅ Data Stewardship

✅ Access Reviews

---

### AI Governance Team

Responsible For:

✅ DSPM

✅ Copilot Governance

✅ AI Risk Reviews

---

# 📊 Deliverable 3: Executive Presentation Structure

## Slide 1

Current Risk Landscape

---

## Slide 2

Data Discovery Findings

---

## Slide 3

Protection Strategy

---

## Slide 4

DLP & Endpoint DLP

---

## Slide 5

Insider Risk Program

---

## Slide 6

Audit & Compliance

---

## Slide 7

Copilot Security Readiness

---

## Slide 8

Recommendations & Roadmap

---

# 📘 Deliverable 4: Operations Runbook

## Daily

✅ Review DLP Alerts

✅ Review Insider Risk Alerts

✅ Review Sentinel Incidents

---

## Weekly

✅ Audit Activities

✅ DLP Tuning

✅ Label Coverage Review

---

## Monthly

✅ Permission Reviews

✅ Executive Security Reporting

✅ Compliance Validation

---

# ⚙️ Deliverable 5: Security Operations Guide

## Incident Response

### Data Leak

1. Review Alert
2. Review Audit Logs
3. Review User Activity
4. Contain Issue
5. Document Findings

---

### Insider Risk

1. Investigate Alert
2. Review Timeline
3. Escalate As Needed
4. Document Case

---

### Copilot Exposure

1. Run DSPM Review
2. Review Permissions
3. Reduce Oversharing
4. Update Governance Controls

---

# ⚙️ Automation Section (PowerShell)

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## Review Labels

```powershell
Get-Label
```

---

## Review Label Policies

```powershell
Get-LabelPolicy
```

---

## Review Auto-Labeling Policies

```powershell
Get-AutoSensitivityLabelPolicy
```

---

## Review DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Review DLP Rules

```powershell
Get-DlpComplianceRule
```

---

## Review Retention Labels

```powershell
Get-ComplianceTag
```

---

## Review Retention Policies

```powershell
Get-RetentionCompliancePolicy
```

---

## Verify Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Search DLP Events

```powershell
Search-UnifiedAuditLog `
-Operations DLPRuleMatch `
-StartDate (Get-Date).AddDays(-7) `
-EndDate (Get-Date)
```

---

## Export Label Inventory

```powershell
Get-Label |
Export-Csv .\CapstoneLabels.csv `
-NoTypeInformation
```

---

## Export DLP Policies

```powershell
Get-DlpCompliancePolicy |
Export-Csv .\CapstoneDLPPolicies.csv `
-NoTypeInformation
```

---

# 📊 End-to-End Security Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

Discovery

--> Classification

--> Labeling

--> AutoLabeling

--> DLP

--> EndpointDLP

--> Retention

--> InsiderRisk

--> Audit

--> DSPM

--> CopilotGovernance

--> ContinuousImprovement
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Microsoft 365 E5 Investments

Avoid duplicate security tooling.

---

## ✅ Reuse Classification Across All Controls

Labels feed DLP, Insider Risk, Copilot, and Records Management.

---

## ✅ Pilot High-Risk Departments First

Finance, HR, Legal, and Executive Teams.

---

## ✅ Automate Wherever Possible

Auto-labeling reduces manual effort.

---

## ✅ Prioritize DSPM Assessments

Catch AI risks early.

---

# 🎤 Public Speaker & Consultant Talking Points

## Business Outcome

```text
Microsoft Purview transforms
data protection into a business
risk management capability.
```

---

## Security Outcome

```text
Protect data wherever it resides.
```

---

## Compliance Outcome

```text
Demonstrate governance and
regulatory readiness at scale.
```

---

## AI Governance Outcome

```text
Enable secure adoption of
Microsoft Copilot.
```

---

# ✅ Capstone Validation Checklist

| Control Area | Status |
|--------------|---------|
| Classification Implemented | ✅ |
| Sensitivity Labels Created | ✅ |
| Auto-Labeling Enabled | ✅ |
| DLP Configured | ✅ |
| Endpoint DLP Configured | ✅ |
| Retention Applied | ✅ |
| Insider Risk Enabled | ✅ |
| Audit Configured | ✅ |
| DSPM Assessment Completed | ✅ |
| Copilot Validation Performed | ✅ |
| Architecture Diagram Delivered | ✅ |
| Governance Framework Delivered | ✅ |
| Executive Presentation Built | ✅ |
| Runbook Created | ✅ |
| Operations Guide Completed | ✅ |

---

# 🎯 Executive Review Questions

1. How does Microsoft Purview support a global financial institution?
2. Why is classification the foundation of data security?
3. How do DLP and Endpoint DLP work together?
4. How does Insider Risk complement traditional security controls?
5. Why is Audit Premium critical for investigations?
6. How does DSPM improve Microsoft Copilot governance?
7. What should be included in a mature data security operating model?

---

# 📚 Further Learning Resources

## Microsoft Purview Documentation

```text
https://learn.microsoft.com/purview/
```

## SC-401 Certification

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

## DSPM for AI

```text
https://learn.microsoft.com/purview/dspm-overview
```

## Microsoft Copilot Security

```text
https://learn.microsoft.com/microsoft-365-copilot/microsoft-365-copilot-privacy
```

## Microsoft Sentinel

```text
https://learn.microsoft.com/azure/sentinel/
```

## Microsoft Security Architecture

```text
https://learn.microsoft.com/security/
```

---

# 🏁 Capstone Project Completion

✅ End-to-End Microsoft Purview Program Implemented

✅ Enterprise Architecture Designed

✅ Governance Framework Established

✅ Executive Presentation Delivered

✅ Operations Runbook Created

✅ Security Operations Guide Produced

✅ Copilot Governance Validated

✅ Consultant-Level Delivery Capability Achieved

✅ Public Speaker-Level Storytelling Capability Achieved

---

# 🎓 Take Away from the Lab

This Capstone Project represents the culmination of the SC-401 journey. It moves beyond individual product features and demonstrates how Microsoft Purview can be implemented as a comprehensive **Enterprise Data Security, Compliance, Governance, Insider Risk, Audit, and AI Protection Platform**.

The ultimate consulting message is:

> **Discover → Classify → Protect → Prevent → Retain → Monitor → Investigate → Govern → Enable AI Securely**

Mastering this journey equips you to lead executive workshops, customer assessments, architecture reviews, conference presentations, consultant engagements, and enterprise transformation programs as a trusted Microsoft Security Evangelist, Architect, and Advisor.

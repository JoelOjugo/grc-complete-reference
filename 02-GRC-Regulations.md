# GRC Regulations Reference Guide

> **Category:** Regulations — Legally mandatory requirements with penalties for non-compliance
> **Author:** Your Name
> **Last Updated:** March 2026
> **Part of:** GRC Portfolio — Phase 1, Project 1B

---

## What is a Regulation?

A **regulation** is a legally enforceable requirement passed by a government or authority. Unlike frameworks, regulations are:

- ❗ **Mandatory** — you must comply or face legal penalties
- ❗ **Enforced** by a regulatory body with audit and penalty powers
- ❗ **Specific** to an industry, geography, or data type
- ❗ **Non-negotiable** — you cannot opt out

**Key distinction:** Regulations tell you **what you must do**. Frameworks tell you how to organize your approach to doing it. Many organizations use NIST CSF or ISO 27001 as the framework to *achieve* regulatory compliance.

---

## Regulations Covered

| # | Regulation | Geography | Industry | Enforced By |
|---|-----------|-----------|----------|-------------|
| 1 | **HIPAA** | USA | Healthcare | HHS / OCR |
| 2 | **HITECH** | USA | Healthcare | HHS / OCR |
| 3 | **GDPR** | EU / Global | All (personal data) | National DPAs |
| 4 | **CCPA / CPRA** | California, USA | All (CA residents) | California AG / CPPA |
| 5 | **SOX** | USA | Public companies | SEC / PCAOB |
| 6 | **GLBA** | USA | Financial services | FTC / Federal regulators |
| 7 | **FISMA** | USA | Federal agencies | OMB / CISA |
| 8 | **CMMC 2.0** | USA | Defense contractors | DoD |
| 9 | **NIS2** | EU | Critical infrastructure | National authorities |
| 10 | **DORA** | EU | Financial sector | ESAs |

---

## At-a-Glance Comparison

| Regulation | Geography | Who It Applies To | Data Type | Max Penalty |
|-----------|-----------|------------------|-----------|-------------|
| **HIPAA** | USA | Healthcare orgs + vendors | PHI | $1.9M/yr per violation category |
| **HITECH** | USA | Healthcare orgs + vendors | PHI | $1.9M/yr (enhanced HIPAA) |
| **GDPR** | EU/Global | Any org handling EU resident data | Personal data | €20M or 4% global revenue |
| **CCPA/CPRA** | California | Orgs serving CA residents | Personal data | $7,500 per intentional violation |
| **SOX** | USA | Public companies | Financial data | $5M fine + 20 yrs imprisonment |
| **GLBA** | USA | Financial institutions | Financial/personal data | $100K per violation |
| **FISMA** | USA | Federal agencies + contractors | Federal data | Loss of funding / contracts |
| **CMMC 2.0** | USA | DoD contractors | CUI / FCI | Loss of DoD contracts |
| **NIS2** | EU | Critical infrastructure operators | Operational data | €10M or 2% global revenue |
| **DORA** | EU | Financial entities | ICT/operational data | 1% average daily turnover |

---

## 1. HIPAA — Health Insurance Portability and Accountability Act

**Geography:** United States
**Year Enacted:** 1996
**Enforced By:** Department of Health and Human Services (HHS) / Office for Civil Rights (OCR)

### What it is
HIPAA protects **Protected Health Information (PHI)** — any individually identifiable health information held or transmitted by covered entities and their business associates.

### Who Must Comply
- **Covered Entities** — healthcare providers, health plans, healthcare clearinghouses
- **Business Associates** — any vendor/contractor that handles PHI on behalf of a covered entity (cloud providers, billing companies, IT vendors)

### Key Rules

| Rule | Description |
|------|-------------|
| **Privacy Rule** | Governs use and disclosure of PHI. Patients have rights to access their records. |
| **Security Rule** | Administrative, physical, and technical safeguards for electronic PHI (ePHI) |
| **Breach Notification Rule** | Notify affected individuals, HHS, and sometimes media within 60 days of a breach |
| **Enforcement Rule** | Investigation and penalty procedures |
| **Omnibus Rule** | Extended HIPAA requirements directly to Business Associates |

### Security Rule Safeguards

| Type | Examples |
|------|---------|
| **Administrative** | Risk analysis, workforce training, access management policies |
| **Physical** | Facility access controls, workstation security, device disposal |
| **Technical** | Access controls, audit controls, encryption, automatic logoff |

### Penalty Tiers

| Tier | Situation | Penalty Range |
|------|-----------|--------------|
| 1 | Did not know | $100–$50,000 per violation |
| 2 | Reasonable cause | $1,000–$50,000 per violation |
| 3 | Willful neglect — corrected | $10,000–$50,000 per violation |
| 4 | Willful neglect — not corrected | $50,000 per violation |
| **Annual cap** | Per violation category | **$1.9 million** |

### GRC Framework Alignment
NIST CSF 2.0 maps directly to HIPAA Security Rule requirements. Many organizations use NIST CSF as their framework to achieve HIPAA compliance.

---

## 2. HITECH — Health Information Technology for Economic and Clinical Health Act

**Geography:** United States
**Year Enacted:** 2009
**Enforced By:** HHS / OCR

### What it is
HITECH strengthened and extended HIPAA in response to the growth of electronic health records (EHRs). It significantly increased penalties, extended obligations directly to Business Associates, and introduced mandatory breach notification.

### Key Changes HITECH Made to HIPAA

| Change | Detail |
|--------|--------|
| **Increased penalties** | Raised maximum penalties significantly |
| **Business Associate liability** | BAs now directly liable under HIPAA — not just through contracts |
| **Breach notification** | Mandatory notification requirements introduced |
| **Audit program** | Required HHS to conduct periodic audits of covered entities |
| **EHR incentives** | Financial incentives for adopting certified EHR systems |

### Relationship to HIPAA
HITECH does not replace HIPAA — it **strengthens and extends** it. In practice, compliance professionals refer to "HIPAA/HITECH compliance" as a single program. If you comply with HIPAA fully including all HITECH amendments, you are compliant with both.

---

## 3. GDPR — General Data Protection Regulation

**Geography:** European Union (applies globally to any org handling EU resident data)
**Year Enacted:** 2018
**Enforced By:** National Data Protection Authorities (DPAs) in each EU member state

### What it is
The world's most comprehensive data privacy regulation. GDPR governs how organizations collect, store, process, and transfer **personal data** of EU residents — regardless of where the organization is based.

### Key Principles (Article 5)

| Principle | Meaning |
|-----------|---------|
| **Lawfulness, Fairness, Transparency** | Process data legally with a valid lawful basis |
| **Purpose Limitation** | Collect data only for specified, explicit purposes |
| **Data Minimisation** | Collect only what is necessary |
| **Accuracy** | Keep data accurate and up to date |
| **Storage Limitation** | Don't keep data longer than necessary |
| **Integrity & Confidentiality** | Protect data with appropriate security |
| **Accountability** | Be able to demonstrate compliance |

### Individual Rights

| Right | Description |
|-------|-------------|
| Right to Access | Individuals can request a copy of their data |
| Right to Erasure | "Right to be forgotten" — request deletion |
| Right to Rectification | Correct inaccurate data |
| Right to Portability | Receive data in machine-readable format |
| Right to Object | Object to processing for marketing etc. |
| Right to Restrict Processing | Limit how data is processed |

### Key Requirements for Organizations
- Appoint a **Data Protection Officer (DPO)** if processing at large scale
- Conduct **Data Protection Impact Assessments (DPIAs)** for high-risk processing
- Maintain **Records of Processing Activities (RoPA)**
- Report breaches to DPA within **72 hours**
- Obtain valid **consent** or establish another lawful basis for processing
- Implement **Privacy by Design** and **Privacy by Default**

### Penalties
- **Tier 1:** Up to €10M or 2% of global annual turnover
- **Tier 2:** Up to €20M or 4% of global annual turnover (for most serious violations)

---

## 4. CCPA / CPRA — California Consumer Privacy Act / Privacy Rights Act

**Geography:** California, USA (applies to orgs serving California residents globally)
**Year Enacted:** CCPA 2020, CPRA amendments 2023
**Enforced By:** California Attorney General + California Privacy Protection Agency (CPPA)

### What it is
California's comprehensive privacy law — often called the "U.S. GDPR." CCPA gave California residents privacy rights over their personal information. CPRA (2023) significantly strengthened CCPA and created the CPPA as a dedicated enforcement agency.

### Who Must Comply
Organizations that do business in California AND meet any one of:
- Annual gross revenue over $25 million
- Buy/sell/receive personal data of 100,000+ consumers or households
- Derive 50%+ of revenue from selling personal data

### Consumer Rights

| Right | Description |
|-------|-------------|
| Right to Know | What personal information is collected and why |
| Right to Delete | Request deletion of personal information |
| Right to Opt-Out | Opt out of sale/sharing of personal information |
| Right to Non-Discrimination | Cannot be penalized for exercising rights |
| Right to Correct | Correct inaccurate personal information (CPRA addition) |
| Right to Limit | Limit use of sensitive personal information (CPRA addition) |

### Penalties
- $2,500 per unintentional violation
- $7,500 per intentional violation
- Private right of action for data breaches: $100–$750 per consumer per incident

---

## 5. SOX — Sarbanes-Oxley Act

**Geography:** United States
**Year Enacted:** 2002
**Enforced By:** Securities and Exchange Commission (SEC) / Public Company Accounting Oversight Board (PCAOB)

### What it is
SOX was enacted after the Enron and WorldCom accounting scandals to restore investor confidence. It requires public companies to maintain accurate financial records and implement internal controls over financial reporting (ICFR).

### Who Must Comply
- All U.S. publicly traded companies
- Foreign companies listed on U.S. exchanges
- Accounting firms auditing public companies

### Key Sections

| Section | Description |
|---------|-------------|
| **Section 302** | CEO/CFO must personally certify accuracy of financial reports |
| **Section 404** | Management must assess and report on internal controls over financial reporting — most IT-relevant section |
| **Section 409** | Real-time disclosure of material changes |
| **Section 802** | Criminal penalties for destroying financial records |
| **Section 906** | Criminal penalties for certifying false reports |

### IT Relevance (Section 404)
Section 404 requires controls over **IT systems that process financial data**. This brings SOX directly into GRC and IT audit scope:
- Access controls to financial systems
- Change management for financial applications
- Data integrity and audit trails
- Disaster recovery for financial systems

### Penalties
- Fines up to $5 million
- Up to 20 years imprisonment for executives
- Criminal penalties for auditors who knowingly certify false reports

### COSO Connection
SOX Section 404 compliance is typically assessed using the **COSO Internal Controls framework** — making COSO directly relevant to SOX compliance programs.

---

## 6. GLBA — Gramm-Leach-Bliley Act

**Geography:** United States
**Year Enacted:** 1999 (Safeguards Rule updated 2023)
**Enforced By:** FTC + Federal financial regulators (OCC, Fed, FDIC, SEC)

### What it is
GLBA requires **financial institutions** to protect the privacy and security of customers' nonpublic personal information (NPI). The FTC's **Safeguards Rule** (significantly updated in 2023) specifies the security requirements.

### Who Must Comply
- Banks, credit unions, mortgage companies
- Securities firms, insurance companies
- Any company "significantly engaged" in financial activities (tax preparers, car dealerships offering financing, etc.)

### Three Key Rules

| Rule | Description |
|------|-------------|
| **Financial Privacy Rule** | Requires privacy notices; customers can opt out of data sharing |
| **Safeguards Rule** | Requires written information security program with specific technical controls |
| **Pretexting Provisions** | Prohibits obtaining customer information under false pretenses |

### Safeguards Rule Requirements (2023 Update)
- Designate a qualified individual to oversee the security program
- Conduct risk assessments
- Implement access controls, encryption, MFA
- Monitor and test security controls
- Incident response plan
- Annual reporting to the Board

---

## 7. FISMA — Federal Information Security Modernization Act

**Geography:** United States Federal Government
**Year Enacted:** 2002 (modernized 2014)
**Enforced By:** Office of Management and Budget (OMB) / CISA

### What it is
FISMA requires all U.S. federal agencies and their contractors to implement information security programs to protect federal information and systems. It is effectively mandatory NIST RMF compliance for the federal government.

### Key Requirements
- Categorize information systems (using FIPS 199)
- Implement NIST 800-53 security controls
- Conduct annual security assessments
- Authorize systems to operate (Authority to Operate — ATO)
- Report security incidents to US-CERT
- Maintain continuous monitoring programs

### Who Must Comply
- All U.S. federal agencies
- Contractors and vendors operating federal systems
- Organizations receiving federal grants (in some cases)

### FISMA → FedRAMP Connection
**FedRAMP** (Federal Risk and Authorization Management Program) is the cloud-specific implementation of FISMA. If a cloud provider wants to offer services to federal agencies, they must achieve FedRAMP authorization — which is FISMA compliance applied to cloud services.

---

## 8. CMMC 2.0 — Cybersecurity Maturity Model Certification

**Geography:** United States Defense Industrial Base
**Year:** CMMC 2.0 finalized 2024
**Enforced By:** Department of Defense (DoD)

### What it is
CMMC requires all DoD contractors and subcontractors to achieve a specific cybersecurity maturity level before they can be awarded DoD contracts. It is based on NIST SP 800-171 controls.

### Three Levels

| Level | Name | Requirements | Assessment |
|-------|------|-------------|------------|
| **Level 1** | Foundational | 17 basic cybersecurity practices | Annual self-assessment |
| **Level 2** | Advanced | 110 NIST 800-171 practices | Triennial third-party assessment (C3PAO) |
| **Level 3** | Expert | 110+ practices from NIST 800-172 | Government-led assessment |

### Data Types Protected
- **FCI** — Federal Contract Information (any info provided by government under a contract)
- **CUI** — Controlled Unclassified Information (sensitive but unclassified government info)

### Who Must Comply
Any organization in the DoD supply chain — prime contractors and all subcontractors down the chain.

---

## 9. NIS2 — Network and Information Security Directive 2

**Geography:** European Union
**Year Enacted:** 2023 (replaced NIS1)
**Enforced By:** National competent authorities in each EU member state

### What it is
NIS2 significantly expanded the EU's cybersecurity requirements for critical infrastructure and digital service providers. It replaced NIS1 with much stronger requirements, broader scope, and higher penalties.

### Who Must Comply
Significantly expanded from NIS1 — now covers 18 sectors including:
- Energy, transport, banking, financial markets
- Healthcare, drinking water, wastewater
- Digital infrastructure, ICT service management
- Public administration, space

Two tiers: **Essential Entities** (higher requirements) and **Important Entities** (slightly lower).

### Key Requirements
- Implement risk management measures (technical and organizational)
- Report significant incidents within 24 hours (initial) and 72 hours (full report)
- Supply chain security requirements
- Management body accountability (executives personally liable)
- Business continuity measures

### Penalties
- Essential Entities: Up to €10M or 2% of global annual turnover
- Important Entities: Up to €7M or 1.4% of global annual turnover

---

## 10. DORA — Digital Operational Resilience Act

**Geography:** European Union
**Year:** Effective January 2025
**Enforced By:** European Supervisory Authorities (ESAs) — EBA, EIOPA, ESMA

### What it is
DORA establishes uniform requirements for **digital operational resilience** in the EU financial sector. It addresses ICT risk management, incident reporting, digital resilience testing, and third-party ICT risk.

### Who Must Comply
- Banks, insurance companies, investment firms
- Crypto-asset service providers
- ICT third-party service providers to financial entities

### 5 Pillars

| Pillar | Requirements |
|--------|-------------|
| **ICT Risk Management** | Comprehensive ICT risk management framework |
| **ICT Incident Reporting** | Classify and report major ICT incidents |
| **Digital Resilience Testing** | Regular testing including threat-led penetration testing |
| **Third-Party Risk** | Oversight of critical ICT third-party providers |
| **Information Sharing** | Voluntary threat intelligence sharing |

---

## Regulation Relationships Map

```
Healthcare Data (USA)
  HIPAA ──→ HITECH (strengthens HIPAA)

Personal Data Privacy
  GDPR (EU/Global) ──→ CCPA/CPRA (California)

Financial & Corporate
  SOX (public companies) ──→ GLBA (financial institutions)

US Federal Government
  FISMA ──→ FedRAMP (cloud-specific FISMA)
         ──→ CMMC (defense contractors)

EU Critical Infrastructure
  NIS2 (critical sectors) ──→ DORA (financial sector specific)
```

---

## Which Regulations Apply to You?

| Your Organization Type | Likely Applicable Regulations |
|-----------------------|------------------------------|
| US Healthcare provider | HIPAA + HITECH |
| Any org with EU customers | GDPR |
| California-based / serving CA residents | CCPA/CPRA |
| US public company | SOX |
| US financial institution | GLBA |
| US federal agency | FISMA |
| DoD contractor | CMMC 2.0 |
| EU critical infrastructure | NIS2 |
| EU financial entity | DORA |
| SaaS company (global) | GDPR + CCPA + possibly HIPAA if healthcare |

---

## References

| Regulation | Official Resource |
|-----------|-----------------|
| HIPAA | https://www.hhs.gov/hipaa |
| HITECH | https://www.hhs.gov/hipaa/for-professionals/special-topics/hitech-act-enforcement |
| GDPR | https://gdpr.eu |
| CCPA/CPRA | https://oag.ca.gov/privacy/ccpa |
| SOX | https://www.sec.gov/spotlight/sarbanes-oxley.htm |
| GLBA | https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act |
| FISMA | https://www.cisa.gov/federal-information-security-modernization-act |
| CMMC 2.0 | https://www.dodcmmc.mil |
| NIS2 | https://www.enisa.europa.eu/topics/cybersecurity-policy/nis-directive-new |
| DORA | https://www.eba.europa.eu/regulation-and-policy/dora |

---
*Part of the GRC Portfolio — [Back to README](./README.md)*

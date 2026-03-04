# GRC Standards Reference Guide

> **Category:** Standards — Specific technical requirements, often industry-driven, with defined compliance criteria
> **Author:** Your Name
> **Last Updated:** March 2026
> **Part of:** GRC Portfolio — Phase 1, Project 1B

---

## What is a Standard?

A **standard** sits between a framework and a regulation. Standards provide **specific, measurable requirements** for a particular area, technology, or industry. They are:

- 📋 More specific than frameworks — detailed technical requirements
- 📋 Often industry-driven — created by industry bodies, not governments
- 📋 May be voluntary or contractually required (not legally mandatory like regulations)
- 📋 Compliance is verifiable — you either meet the requirements or you don't
- 📋 Often lead to formal reports, attestations, or certifications

**Key distinction:** Standards tell you **exactly what controls to implement** in a specific context. Frameworks tell you how to organize your approach. Regulations tell you what the law requires.

---

## Standards Covered

| # | Standard | Governing Body | Focus Area | Mandatory? |
|---|---------|---------------|------------|------------|
| 1 | **PCI DSS v4.0** | PCI SSC | Payment card security | Contractually (card brands) |
| 2 | **SOC 2** | AICPA | Service org controls | Contractually (customers) |
| 3 | **FedRAMP** | GSA / OMB | US federal cloud | Mandatory (for federal cloud) |
| 4 | **NIST SP 800-53** | NIST | Federal security controls | Mandatory (US federal) |
| 5 | **NIST SP 800-171** | NIST | CUI protection | Mandatory (DoD contractors) |
| 6 | **ISO/IEC 27017** | ISO / IEC | Cloud security | Voluntary |
| 7 | **ISO/IEC 27018** | ISO / IEC | Cloud privacy (PII) | Voluntary |
| 8 | **FIPS 140-3** | NIST | Cryptographic modules | Mandatory (US federal) |
| 9 | **OWASP Top 10** | OWASP | Web application security | Voluntary (best practice) |
| 10 | **SWIFT CSP** | SWIFT | Financial messaging security | Mandatory (SWIFT members) |

---

## At-a-Glance Comparison

| Standard | Who It Applies To | Audit/Report Type | Frequency | Cost |
|---------|------------------|------------------|-----------|------|
| **PCI DSS v4.0** | Card payment handlers | QSA audit / SAQ | Annual | High |
| **SOC 2** | Service organizations | CPA audit report | Annual | High |
| **FedRAMP** | Cloud providers (federal) | 3PAO assessment | Annual + continuous | Very high |
| **NIST 800-53** | Federal agencies | FISMA assessment | Continuous | Internal |
| **NIST 800-171** | DoD contractors | Self-assessment / C3PAO | Annual | Medium |
| **ISO 27017** | Cloud providers | Paired with ISO 27001 audit | Annual | Medium |
| **ISO 27018** | Cloud PII processors | Paired with ISO 27001 audit | Annual | Medium |
| **FIPS 140-3** | Cryptographic product vendors | NIST lab testing | Per product | High |
| **OWASP Top 10** | Web app developers | Pen test / code review | Per release | Low |
| **SWIFT CSP** | SWIFT network members | Independent assessment | Annual | Medium |

---

## 1. PCI DSS v4.0 — Payment Card Industry Data Security Standard

**Governing Body:** PCI Security Standards Council (PCI SSC) — founded by Visa, Mastercard, Amex, Discover, JCB
**Latest Version:** PCI DSS v4.0 — March 2022 (v3.2.1 retired March 2024)
**Mandatory:** Contractually required by card brands and acquiring banks

### What it is
PCI DSS specifies security requirements for any organization that **stores, processes, or transmits cardholder data (CHD)**. Non-compliance can result in fines, increased transaction fees, or loss of ability to accept card payments.

### Who Must Comply
- Merchants accepting credit/debit cards
- Payment processors and acquirers
- Service providers handling cardholder data
- Any organization in the payment card ecosystem

### Compliance Levels (Merchants)

| Level | Transaction Volume | Assessment Required |
|-------|------------------|---------------------|
| **Level 1** | 6M+ transactions/year | Annual QSA on-site audit + quarterly network scan |
| **Level 2** | 1M–6M transactions/year | Annual SAQ + quarterly network scan |
| **Level 3** | 20K–1M e-commerce transactions | Annual SAQ + quarterly network scan |
| **Level 4** | Under 20K e-commerce / up to 1M other | Annual SAQ + quarterly network scan (recommended) |

### 12 Requirements (v4.0)

| # | Requirement | Category |
|---|------------|---------|
| 1 | Install and maintain network security controls | Network Security |
| 2 | Apply secure configurations to all system components | Network Security |
| 3 | Protect stored account data | Data Protection |
| 4 | Protect cardholder data with strong cryptography during transmission | Data Protection |
| 5 | Protect all systems and networks from malicious software | Vulnerability Management |
| 6 | Develop and maintain secure systems and software | Vulnerability Management |
| 7 | Restrict access to system components and cardholder data | Access Control |
| 8 | Identify users and authenticate access to system components | Access Control |
| 9 | Restrict physical access to cardholder data | Access Control |
| 10 | Log and monitor all access to network resources and cardholder data | Logging & Monitoring |
| 11 | Test security of systems and networks regularly | Testing |
| 12 | Support information security with organizational policies and programs | Policy & Governance |

### Key New in v4.0
- Customized approach — flexibility to implement alternative controls
- Stronger authentication requirements (MFA expanded)
- Enhanced e-commerce and phishing requirements
- Targeted risk analysis for control frequencies

### Penalties for Non-Compliance
- Fines from card brands: $5,000–$100,000/month
- Increased transaction fees
- Loss of ability to process card payments
- Liability for fraud losses in the event of a breach

---

## 2. SOC 2 — System and Organization Controls 2

**Governing Body:** AICPA (American Institute of Certified Public Accountants)
**Based On:** COSO Internal Controls framework + Trust Services Criteria
**Mandatory:** Contractually — enterprise customers frequently require it

### What it is
SOC 2 is an auditing standard where a **licensed CPA firm** evaluates whether a service organization's controls meet the **Trust Services Criteria (TSC)**. The result is a formal audit report — not a certification. Widely considered the gold standard for B2B SaaS trust assurance in North America.

### Trust Services Criteria

| Criteria | Required? | What It Covers |
|----------|-----------|---------------|
| **Security (CC)** | ✅ Always | Protection against unauthorized access — the Common Criteria |
| **Availability (A)** | Optional | System availability per commitments |
| **Processing Integrity (PI)** | Optional | Complete, accurate, timely processing |
| **Confidentiality (C)** | Optional | Protection of confidential information |
| **Privacy (P)** | Optional | Collection, use, retention of personal information |

### Type I vs. Type II

| | SOC 2 Type I | SOC 2 Type II |
|-|-------------|---------------|
| **Tests** | Design of controls at a point in time | Operating effectiveness over time (min. 6 months) |
| **Assurance** | Lower | Higher |
| **Typical use** | Early-stage companies, quick wins | Enterprise sales, mature programs |
| **Cost** | $10K–$30K | $30K–$100K+ |
| **Report validity** | Point in time | Covers the audit period |

### Common Criteria (CC) Structure
The Security criteria is organized into 9 categories:
- CC1: Control Environment
- CC2: Communication & Information
- CC3: Risk Assessment
- CC4: Monitoring of Controls
- CC5: Control Activities
- CC6: Logical & Physical Access
- CC7: System Operations
- CC8: Change Management
- CC9: Risk Mitigation

### GRC Tools for SOC 2
Vanta, Drata, Secureframe, Tugboat Logic — automated compliance platforms that continuously monitor controls and collect evidence.

---

## 3. FedRAMP — Federal Risk and Authorization Management Program

**Governing Body:** General Services Administration (GSA) / OMB
**Mandatory:** Required for cloud providers selling to U.S. federal agencies
**Based On:** NIST SP 800-53

### What it is
FedRAMP standardizes the security assessment and authorization of cloud services used by U.S. federal agencies. Cloud Service Providers (CSPs) get assessed once and the authorization is reused by multiple agencies ("do once, use many times").

### Impact Levels

| Level | Data Sensitivity | Example |
|-------|-----------------|---------|
| **Low** | Information whose loss would have limited impact | Public websites |
| **Moderate** | Most federal data — loss would have serious impact | Benefits data, law enforcement records |
| **High** | Most sensitive — loss would have severe impact | Law enforcement, emergency services, financial systems |

### Authorization Paths

| Path | Description |
|------|-------------|
| **Agency Authorization** | Single agency sponsors the CSP through the process |
| **JAB Authorization** | Joint Authorization Board (DoD, DHS, GSA) — highest reuse value |
| **FedRAMP Ready** | Preliminary designation — not full authorization |

### Key Steps
1. Prepare — document system, implement NIST 800-53 controls
2. Assess — 3PAO (Third Party Assessment Organization) conducts assessment
3. Authorize — agency AO or JAB grants ATO
4. Monitor — continuous monitoring, annual assessments, incident reporting

### Control Counts (Moderate baseline)
~325 controls from NIST 800-53 — the most comprehensive control baseline in common use.

---

## 4. NIST SP 800-53

**Governing Body:** NIST
**Latest Version:** Rev 5 — 2020
**Mandatory:** For U.S. federal agencies and systems (via FISMA)

### What it is
The most comprehensive security controls catalog in existence. NIST 800-53 provides a catalog of security and privacy controls for federal information systems. It is the control baseline referenced by FISMA, FedRAMP, and CMMC.

### Control Families (20 families)

| ID | Family |
|----|--------|
| AC | Access Control |
| AT | Awareness and Training |
| AU | Audit and Accountability |
| CA | Assessment, Authorization & Monitoring |
| CM | Configuration Management |
| CP | Contingency Planning |
| IA | Identification and Authentication |
| IR | Incident Response |
| MA | Maintenance |
| MP | Media Protection |
| PE | Physical & Environmental Protection |
| PL | Planning |
| PM | Program Management |
| PS | Personnel Security |
| PT | PII Processing & Transparency |
| RA | Risk Assessment |
| SA | System & Services Acquisition |
| SC | System & Communications Protection |
| SI | System & Information Integrity |
| SR | Supply Chain Risk Management |

### Impact Baselines
- **Low:** ~100 controls
- **Moderate:** ~~260 controls
- **High:** ~325+ controls

### Who Uses It
Federal agencies (mandatory), FedRAMP cloud providers, DoD contractors, and any organization wanting the most comprehensive control framework available.

---

## 5. NIST SP 800-171

**Governing Body:** NIST
**Latest Version:** Rev 3 — 2024
**Mandatory:** For DoD contractors handling CUI

### What it is
NIST 800-171 specifies 110 security requirements for protecting **Controlled Unclassified Information (CUI)** in non-federal systems. It is a subset of NIST 800-53 tailored for contractors rather than federal agencies.

### 14 Control Families — 110 Requirements

| Family | # Requirements |
|--------|---------------|
| Access Control | 22 |
| Awareness & Training | 3 |
| Audit & Accountability | 9 |
| Configuration Management | 9 |
| Identification & Authentication | 11 |
| Incident Response | 3 |
| Maintenance | 6 |
| Media Protection | 9 |
| Personnel Security | 2 |
| Physical Protection | 6 |
| Risk Assessment | 3 |
| Security Assessment | 4 |
| System & Communications Protection | 16 |
| System & Information Integrity | 7 |

### Relationship to CMMC
CMMC Level 2 requires full compliance with all 110 NIST 800-171 requirements. CMMC is essentially the audit/verification mechanism for 800-171.

---

## 6. ISO/IEC 27017 — Cloud Security

**Governing Body:** ISO / IEC
**Latest Version:** ISO 27017:2015
**Mandatory:** Voluntary (often paired with ISO 27001)

### What it is
An extension of ISO 27001 providing additional security controls specifically for **cloud services**. Addresses both cloud service providers (CSPs) and cloud service customers.

### Additional Controls Beyond ISO 27001
- Shared roles and responsibilities in the cloud
- Removal/return of assets when contract ends
- Segregation in virtual environments
- Virtual machine hardening
- Administrative operations and procedures for cloud

### Best For
Cloud service providers wanting to extend ISO 27001 with cloud-specific controls. Often obtained alongside ISO 27001 certification.

---

## 7. ISO/IEC 27018 — Cloud Privacy (PII)

**Governing Body:** ISO / IEC
**Latest Version:** ISO 27018:2019
**Mandatory:** Voluntary

### What it is
Establishes controls for protection of **Personally Identifiable Information (PII)** in public cloud computing. Addresses cloud providers acting as PII processors.

### Key Controls
- Consent for using PII for marketing
- Transparency about subcontractors processing PII
- Access to PII only by authorized personnel
- Records of PII disclosures to third parties
- Notification of data breaches involving PII

### Best For
Cloud providers processing personal data, especially those needing to demonstrate GDPR alignment.

---

## 8. FIPS 140-3 — Cryptographic Module Validation

**Governing Body:** NIST + Canadian Centre for Cyber Security
**Latest Version:** FIPS 140-3 — 2019
**Mandatory:** For cryptographic modules used in U.S. federal systems

### What it is
FIPS (Federal Information Processing Standard) 140-3 specifies security requirements for **cryptographic modules** — hardware or software that implements encryption. If you sell security products to the U.S. federal government, your cryptographic components must be FIPS 140-3 validated.

### Security Levels

| Level | Description |
|-------|-------------|
| **Level 1** | Basic security requirements — software-only implementations |
| **Level 2** | Adds tamper-evident physical security |
| **Level 3** | Adds tamper resistance and identity-based authentication |
| **Level 4** | Complete physical security envelope — highest level |

### Common FIPS 140-3 Validated Products
AES-256 encryption, RSA key management modules, hardware security modules (HSMs), VPN appliances used in federal environments.

---

## 9. OWASP Top 10

**Governing Body:** Open Web Application Security Project (OWASP)
**Latest Version:** OWASP Top 10 — 2021
**Mandatory:** Voluntary (referenced by PCI DSS, SOC 2)

### What it is
The OWASP Top 10 is the most widely referenced list of the **10 most critical web application security risks**. Updated periodically based on real-world vulnerability data. Not a standard per se, but treated as one in practice.

### 2021 Top 10

| # | Risk | Description |
|---|------|-------------|
| A01 | Broken Access Control | Failures that allow unauthorized access |
| A02 | Cryptographic Failures | Weak encryption, data exposed in transit/rest |
| A03 | Injection | SQL, NoSQL, OS, LDAP injection attacks |
| A04 | Insecure Design | Missing security controls at design phase |
| A05 | Security Misconfiguration | Default configs, unnecessary features enabled |
| A06 | Vulnerable & Outdated Components | Using components with known vulnerabilities |
| A07 | Identification & Authentication Failures | Weak passwords, no MFA, session issues |
| A08 | Software & Data Integrity Failures | CI/CD pipeline attacks, insecure deserialization |
| A09 | Security Logging & Monitoring Failures | Insufficient logging, slow breach detection |
| A10 | Server-Side Request Forgery (SSRF) | Server making unintended requests |

### GRC Relevance
PCI DSS Requirement 6 references OWASP. SOC 2 auditors look for OWASP awareness in development teams. Any GRC analyst auditing software development should understand the Top 10.

---

## 10. SWIFT CSP — Customer Security Programme

**Governing Body:** SWIFT (Society for Worldwide Interbank Financial Telecommunication)
**Latest Version:** CSCF v2024
**Mandatory:** Required for all SWIFT network members

### What it is
SWIFT CSP establishes security requirements for financial institutions connected to the **SWIFT network** — the global financial messaging system used for international bank transfers. After the 2016 Bangladesh Bank heist ($81M stolen via fraudulent SWIFT messages), SWIFT made security compliance mandatory.

### Mandatory vs. Advisory Controls
- **Mandatory controls** — must be implemented by all members
- **Advisory controls** — best practice recommendations

### Key Security Areas
- Restrict internet access for SWIFT infrastructure
- Segregate SWIFT environment from general IT
- Protect local SWIFT infrastructure
- Prevent compromise of credentials
- Manage identities and separate privileges
- Detect anomalous activity in SWIFT systems

---

## Standards Relationships Map

```
Payment Card Data
  PCI DSS v4.0  ──→  Required by card brands for any cardholder data handling

US Federal Systems
  NIST 800-53   ──→  Master control catalog (FISMA mandatory)
       │
       ├──→  FedRAMP     ──→  Cloud-specific 800-53 implementation
       │
       └──→  NIST 800-171 ──→  CUI-focused subset for contractors
                  │
                  └──→  CMMC 2.0  ──→  Audit/verification of 800-171

Service Organization Trust
  SOC 2  ──→  AICPA trust report for service orgs (built on COSO)

Cloud Security
  ISO 27017  ──→  Cloud controls extension of ISO 27001
  ISO 27018  ──→  Cloud PII extension of ISO 27001

Application Security
  OWASP Top 10  ──→  Referenced by PCI DSS, SOC 2, pen test reports

Cryptography
  FIPS 140-3  ──→  Required for crypto modules in federal systems

Financial Messaging
  SWIFT CSP  ──→  Required for SWIFT network participants
```

---

## Which Standards Apply to You?

| Your Context | Relevant Standards |
|-------------|-------------------|
| Accepting/processing card payments | PCI DSS v4.0 |
| SaaS company with enterprise customers | SOC 2 Type II |
| Cloud provider selling to US government | FedRAMP + NIST 800-53 |
| DoD contractor handling CUI | NIST 800-171 + CMMC 2.0 |
| Cloud provider (general) | ISO 27017 + ISO 27018 |
| Building web applications | OWASP Top 10 |
| Financial institution on SWIFT network | SWIFT CSP |
| Selling crypto products to US government | FIPS 140-3 |

---

## References

| Standard | Official Resource |
|---------|-----------------|
| PCI DSS v4.0 | https://www.pcisecuritystandards.org |
| SOC 2 | https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2 |
| FedRAMP | https://www.fedramp.gov |
| NIST SP 800-53 | https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final |
| NIST SP 800-171 | https://csrc.nist.gov/publications/detail/sp/800-171/rev-3/final |
| ISO 27017 | https://www.iso.org/standard/43757.html |
| ISO 27018 | https://www.iso.org/standard/76559.html |
| FIPS 140-3 | https://csrc.nist.gov/publications/detail/fips/140/3/final |
| OWASP Top 10 | https://owasp.org/www-project-top-ten |
| SWIFT CSP | https://www.swift.com/myswift/customer-security-programme-csp |

---
*Part of the GRC Portfolio — [Back to README](./README.md)*

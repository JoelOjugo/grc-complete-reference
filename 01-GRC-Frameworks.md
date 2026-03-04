# GRC Frameworks Reference Guide

> **Category:** Frameworks — Voluntary, flexible, broad guidance for organizing your GRC program
> **Author:** Your Name
> **Last Updated:** March 2026
> **Part of:** GRC Portfolio — Phase 1, Project 1B

---

## What is a GRC Framework?

A **framework** is a voluntary, structured set of best practices that helps organizations organize their approach to governance, risk, and security. Frameworks are:

- ✅ Flexible — you choose what applies to your organization
- ✅ Not legally mandatory (unless referenced by a regulation)
- ✅ Designed to be adapted, not followed rigidly
- ✅ Often used as the foundation on which regulations and standards are built

**Key distinction:** Frameworks tell you **how to think** about GRC. Regulations tell you **what you must do by law**. Standards tell you **exactly how to do it technically**.

---

## Frameworks Covered

| # | Framework | Governing Body | Focus Area | Cost |
|---|-----------|---------------|------------|------|
| 1 | **NIST CSF 2.0** | NIST (U.S.) | Cybersecurity risk management | Free |
| 2 | **ISO/IEC 27001:2022** | ISO / IEC | Information security management | Paid |
| 3 | **COBIT 2019** | ISACA | IT governance & management | Paid |
| 4 | **CIS Controls v8** | Center for Internet Security | Prescriptive security controls | Free |
| 5 | **COSO ERM** | COSO | Enterprise risk management | Paid |
| 6 | **NIST RMF** | NIST (U.S.) | Risk management for federal systems | Free |
| 7 | **ISO 31000:2018** | ISO | General risk management | Paid |
| 8 | **ITIL 4** | Axelos/PeopleCert | IT service management | Paid |

---

## At-a-Glance Comparison

| Attribute | NIST CSF 2.0 | ISO 27001 | COBIT 2019 | CIS Controls v8 | COSO ERM | NIST RMF | ISO 31000 | ITIL 4 |
|-----------|-------------|-----------|------------|-----------------|----------|----------|-----------|--------|
| **Certification** | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ (ATO) | ❌ | ✅ |
| **Cost** | Free | Paid | Paid | Free | Paid | Free | Paid | Paid |
| **Audience** | All orgs | All orgs | Enterprises | All orgs | All orgs | US Federal | All orgs | IT teams |
| **Prescriptive?** | Flexible | Moderate | High | Very high | Flexible | High | Flexible | Moderate |
| **Geographic Focus** | Global | Global | Global | Global | Global | USA | Global | Global |
| **Maps to others?** | ✅ Extensively | ✅ | ✅ | ✅ | Partial | ✅ | Partial | Partial |

---

## 1. NIST Cybersecurity Framework (CSF) 2.0

**Governing Body:** National Institute of Standards and Technology (U.S.)
**Latest Version:** CSF 2.0 — February 2024
**Cost:** Free | **Certification:** None

### What it is
The most widely adopted cybersecurity framework globally. Originally built for U.S. critical infrastructure in 2014, CSF 2.0 expanded to all organizations of any size and sector. It is outcomes-based — it tells you *what to achieve*, not *exactly how to achieve it*.

### Structure — 6 Core Functions

| Function | Key Question | Examples |
|----------|-------------|---------|
| **GOVERN (GV)** | How do we manage cybersecurity organizationally? | Risk appetite, roles, policies |
| **IDENTIFY (ID)** | What do we need to protect? | Asset inventory, risk assessment |
| **PROTECT (PR)** | How do we prevent incidents? | Access control, encryption, training |
| **DETECT (DE)** | How do we spot incidents? | SIEM, anomaly detection, logging |
| **RESPOND (RS)** | What do we do during an incident? | IR plan, communications, containment |
| **RECOVER (RC)** | How do we get back to normal? | DR plan, backups, lessons learned |

### Best For
Building or maturing a cybersecurity program from scratch. The best general starting point for any organization.

| ✅ Pros | ❌ Cons |
|---------|---------|
| Free and publicly available | No formal certification |
| Maps to almost every other framework | Flexibility can lead to inconsistency |
| Works for any size organization | Requires interpretation |

---

## 2. ISO/IEC 27001:2022

**Governing Body:** ISO / IEC
**Latest Version:** ISO 27001:2022
**Cost:** ~$130 USD + $15K–$50K+ certification | **Certification:** ✅ Formal third-party audit

### What it is
The international standard for Information Security Management Systems (ISMS). The 2022 revision reduced Annex A controls from 114 to 93 across 4 themes.

### Structure

**Mandatory Clauses (4–10):**

| Clause | Title |
|--------|-------|
| 4 | Context of the Organization |
| 5 | Leadership |
| 6 | Planning (risk assessment & treatment) |
| 7 | Support (resources, awareness) |
| 8 | Operation |
| 9 | Performance Evaluation |
| 10 | Improvement |

**Annex A — 93 Controls, 4 Themes:**

| Theme | Controls | Examples |
|-------|---------|---------|
| Organizational | 37 | Policies, supplier security, threat intelligence |
| People | 8 | Screening, awareness, confidentiality |
| Physical | 14 | Perimeter security, clear desk policy |
| Technological | 34 | Access control, encryption, logging, malware |

### Best For
Organizations competing for EU/UK/APAC contracts or regulated industries needing formal certification.

| ✅ Pros | ❌ Cons |
|---------|---------|
| Globally recognized in 150+ countries | Expensive certification |
| Formal third-party certification | 6–18 months to achieve |
| Comprehensive ISMS lifecycle | Requires ongoing surveillance audits |

---

## 3. COBIT 2019

**Governing Body:** ISACA
**Cost:** Paid | **Certification:** None (individual CGEIT cert available)

### What it is
Focuses on **IT governance and management** — aligning IT with business objectives. COBIT is about ensuring IT delivers value, manages risk, and uses resources efficiently. Best paired with a security framework like NIST CSF or ISO 27001.

### Structure — 5 Domains

| Domain | Type | Focus |
|--------|------|-------|
| **EDM** — Evaluate, Direct & Monitor | Governance | Board/executive oversight |
| **APO** — Align, Plan & Organize | Management | Strategy, architecture, risk |
| **BAI** — Build, Acquire & Implement | Management | Solutions delivery, change mgmt |
| **DSS** — Deliver, Service & Support | Management | Operations, incident management |
| **MEA** — Monitor, Evaluate & Assess | Management | Performance, compliance, assurance |

### Best For
Large enterprises needing IT/business alignment, audit teams, organizations pairing with ISO 27001.

---

## 4. CIS Controls v8

**Governing Body:** Center for Internet Security
**Latest Version:** v8 — 2021
**Cost:** Free | **Certification:** None

### What it is
18 prioritized, prescriptive security controls ordered by impact. Highly actionable — tells you exactly *what* to implement and in what order. Organized into 3 Implementation Groups (IG) based on org size and resources.

### The 18 Controls

| # | Control | IG Level |
|---|---------|---------|
| 1 | Inventory & Control of Enterprise Assets | IG1 |
| 2 | Inventory & Control of Software Assets | IG1 |
| 3 | Data Protection | IG1 |
| 4 | Secure Configuration | IG1 |
| 5 | Account Management | IG1 |
| 6 | Access Control Management | IG1 |
| 7 | Continuous Vulnerability Management | IG1 |
| 8 | Audit Log Management | IG1 |
| 9 | Email & Web Browser Protections | IG1 |
| 10 | Malware Defenses | IG1 |
| 11 | Data Recovery | IG1 |
| 12 | Network Infrastructure Management | IG2 |
| 13 | Network Monitoring & Defense | IG2 |
| 14 | Security Awareness & Skills Training | IG1 |
| 15 | Service Provider Management | IG2 |
| 16 | Application Software Security | IG2 |
| 17 | Incident Response Management | IG2 |
| 18 | Penetration Testing | IG3 |

### Best For
Organizations wanting prescriptive, actionable guidance. Start with IG1 (Controls 1–11) as essential cyber hygiene.

---

## 5. COSO ERM Framework

**Governing Body:** Committee of Sponsoring Organizations
**Latest Version:** COSO ERM 2017
**Cost:** Paid | **Certification:** None

### What it is
Provides frameworks for **internal controls and enterprise risk management (ERM)**. Bridges financial controls and operational risk — popular with CFOs, audit committees, and boards. SOC 2 is partly built on COSO principles.

### 5 Components (Internal Controls)

| Component | Description |
|-----------|-------------|
| Control Environment | Tone at the top, ethics, organizational structure |
| Risk Assessment | Identify and analyze risks to objectives |
| Control Activities | Policies and procedures that mitigate risk |
| Information & Communication | Relevant info shared at right time |
| Monitoring | Ongoing evaluation of control effectiveness |

### Best For
Finance and audit teams, SOX-regulated organizations, boards needing enterprise risk oversight.

---

## 6. NIST Risk Management Framework (RMF)

**Governing Body:** NIST
**Reference:** NIST SP 800-37 Rev 2
**Cost:** Free | **Certification:** Authority to Operate (ATO)

### What it is
A structured 7-step process for managing security and privacy risk for **U.S. federal information systems**. Mandatory for federal agencies. Integrates with NIST CSF and NIST 800-53.

### 7 Steps

| Step | Name | Description |
|------|------|-------------|
| 1 | Prepare | Essential organizational preparation |
| 2 | Categorize | Classify system impact (Low/Moderate/High) |
| 3 | Select | Choose appropriate NIST 800-53 controls |
| 4 | Implement | Implement selected controls |
| 5 | Assess | Evaluate control effectiveness |
| 6 | Authorize | Senior official grants ATO |
| 7 | Monitor | Continuously monitor controls |

### Best For
U.S. federal agencies, government contractors, cloud providers seeking FedRAMP authorization.

---

## 7. ISO 31000:2018

**Governing Body:** ISO
**Cost:** Paid (~$120 USD) | **Certification:** None

### What it is
The international standard for **general risk management** — applicable to any type of risk in any organization. Intentionally broad, not specific to cybersecurity. Provides principles and guidelines for designing a risk management framework.

### Key Principles
- Risk management creates and protects value
- Risk management is integral to all organizational processes
- Risk management explicitly addresses uncertainty
- Risk management is systematic, structured, and timely
- Risk management is based on the best available information

### Best For
Organizations wanting a universal risk management approach. Pairs well with ISO 27001 (security risk) and COSO (financial risk).

---

## 8. ITIL 4

**Governing Body:** Axelos (now PeopleCert)
**Latest Version:** ITIL 4 — 2019
**Cost:** Paid | **Certification:** ✅ Tiered (Foundation → Master)

### What it is
A framework for **IT service management (ITSM)**. Focuses on delivering IT services that meet business needs efficiently. Relevant to GRC because good service management underpins operational resilience and continuity.

### Key Concepts
- **Service Value System (SVS)** — how all components work together to enable value
- **4 Dimensions** — Organizations & People, Information & Technology, Partners & Suppliers, Value Streams & Processes
- **34 Management Practices** — including incident management, change control, problem management

### Best For
IT operations teams, pairing with COBIT for full IT governance coverage.

---

## Framework Relationships Map

```
NIST CSF 2.0  ──→  Universal foundation — start here
     │
     ├──→  CIS Controls v8   ──→  Prescriptive "how to" layer
     │
     ├──→  ISO 27001         ──→  Adds formal certification + ISMS
     │          │
     │          └──→  ISO 31000  ──→  Broader risk principles
     │
     ├──→  NIST RMF          ──→  Federal systems implementation
     │
     └──→  COBIT 2019        ──→  IT governance + business alignment
                │
                └──→  ITIL 4 ──→  IT service management layer

COSO ERM  ──→  Financial/enterprise risk (pairs with all)
```

---

## References

| Framework | Official Resource |
|-----------|-----------------|
| NIST CSF 2.0 | https://www.nist.gov/cyberframework |
| ISO 27001 | https://www.iso.org/standard/27001 |
| COBIT 2019 | https://www.isaca.org/resources/cobit |
| CIS Controls v8 | https://www.cisecurity.org/controls |
| COSO ERM | https://www.coso.org |
| NIST RMF | https://csrc.nist.gov/projects/risk-management |
| ISO 31000 | https://www.iso.org/iso-31000-risk-management.html |
| ITIL 4 | https://www.axelos.com/certifications/itil-service-management |

---
*Part of the GRC Portfolio — [Back to README](./README.md)*

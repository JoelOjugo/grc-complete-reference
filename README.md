# 📚 GRC Complete Reference Guide

[![GRC](https://img.shields.io/badge/Domain-GRC-blue)](https://github.com/topics/grc)
[![Frameworks](https://img.shields.io/badge/Category-Frameworks%20%7C%20Regulations%20%7C%20Standards-green)](https://github.com/topics/cybersecurity)
[![Phase](https://img.shields.io/badge/Roadmap-Phase%201%20%E2%80%94%20Foundations-orange)](https://github.com/topics/risk-management)

> A comprehensive, structured reference covering GRC Frameworks, Regulations, and Standards — organized into three distinct categories to reflect how they actually function in practice.

---

## 🎯 Why Three Categories?

One of the most common mistakes in GRC is treating frameworks, regulations, and standards as the same thing. They are fundamentally different:

| Category | What it is | Mandatory? | Example |
|----------|-----------|------------|---------|
| **Framework** | Voluntary best practice guidance | ❌ No | NIST CSF, ISO 27001 |
| **Regulation** | Law with legal penalties | ✅ Yes (by law) | HIPAA, GDPR |
| **Standard** | Specific technical requirements | ⚠️ Contractually | PCI DSS, SOC 2 |

Understanding this distinction is fundamental to working effectively in GRC.

---

## 📁 Repository Structure

```
grc-complete-reference/
│
├── README.md                    ← You are here
├── 01-GRC-Frameworks.md         ← 8 frameworks covered
├── 02-GRC-Regulations.md        ← 10 regulations covered
└── 03-GRC-Standards.md          ← 10 standards covered
```

---

## 📄 Documents Overview

### 01 — Frameworks (8 covered)
Voluntary, flexible guidance for organizing your GRC program.

| Framework | Governing Body | Key Use |
|-----------|---------------|---------|
| NIST CSF 2.0 | NIST | Universal cybersecurity foundation |
| ISO/IEC 27001:2022 | ISO/IEC | International ISMS certification |
| COBIT 2019 | ISACA | IT governance & business alignment |
| CIS Controls v8 | CIS | Prescriptive, prioritized security controls |
| COSO ERM | COSO | Enterprise & financial risk management |
| NIST RMF | NIST | Federal system risk management |
| ISO 31000:2018 | ISO | General risk management principles |
| ITIL 4 | Axelos | IT service management |

### 02 — Regulations (10 covered)
Legally mandatory requirements with penalties for non-compliance.

| Regulation | Geography | Industry |
|-----------|-----------|---------|
| HIPAA | USA | Healthcare |
| HITECH | USA | Healthcare (extends HIPAA) |
| GDPR | EU / Global | All (personal data) |
| CCPA / CPRA | California | All (CA residents) |
| SOX | USA | Public companies |
| GLBA | USA | Financial services |
| FISMA | USA | Federal agencies |
| CMMC 2.0 | USA | Defense contractors |
| NIS2 | EU | Critical infrastructure |
| DORA | EU | Financial sector |

### 03 — Standards (10 covered)
Specific technical requirements, often contractually required.

| Standard | Governing Body | Key Use |
|---------|---------------|---------|
| PCI DSS v4.0 | PCI SSC | Payment card security |
| SOC 2 | AICPA | Service org trust assurance |
| FedRAMP | GSA/OMB | US federal cloud authorization |
| NIST SP 800-53 | NIST | Federal security controls catalog |
| NIST SP 800-171 | NIST | CUI protection for contractors |
| ISO 27017 | ISO/IEC | Cloud security controls |
| ISO 27018 | ISO/IEC | Cloud PII protection |
| FIPS 140-3 | NIST | Cryptographic module validation |
| OWASP Top 10 | OWASP | Web application security risks |
| SWIFT CSP | SWIFT | Financial messaging security |

---

## 💡 Key Takeaways

1. **Start with NIST CSF 2.0** — it's free, flexible, and maps to almost everything else
2. **NIST CSF + ISO 27001** gives you ~80% coverage toward most other frameworks and standards
3. **Regulations apply based on your industry and geography** — not your choice
4. **Standards are often contractually required** — your customers or partners may mandate them
5. **Frameworks, regulations, and standards overlap significantly** — doing one well makes others easier

---

## 🗺️ The Big Picture

```
FRAMEWORKS (how to think about GRC)
  NIST CSF 2.0 ──→ foundation for everything
       │
       ├──→ ISO 27001    (add for certification)
       ├──→ CIS Controls (add for prescriptive controls)
       ├──→ COBIT 2019   (add for IT governance)
       └──→ NIST RMF     (add for federal systems)

REGULATIONS (what the law requires)
  Geography-based: GDPR (EU) | HIPAA (US Healthcare) | CCPA (California)
  Industry-based:  SOX (public cos) | GLBA (finance) | CMMC (defense)
  Government:      FISMA (federal) | NIS2 (EU critical) | DORA (EU finance)

STANDARDS (exactly how to implement)
  Payments:   PCI DSS
  Trust:      SOC 2
  Federal:    NIST 800-53 → FedRAMP → NIST 800-171 → CMMC
  Cloud:      ISO 27017 + ISO 27018
  AppSec:     OWASP Top 10
```

---

## 🧠 Skills Demonstrated

- Deep research across 28 GRC frameworks, regulations, and standards
- Understanding of the structural differences between frameworks, regulations, and standards
- Control mapping and relationship analysis
- Technical documentation and knowledge management
- GRC program design thinking

---

## 🗂️ Part of My GRC Portfolio

This is **Phase 1, Project 1B** of a 12-month GRC learning roadmap.

**Completed:**
- [x] Phase 1 — GRC Framework Comparison Matrix (4 core frameworks)
- [x] Phase 1 — GRC Complete Reference (28 frameworks, regulations, standards)

**Coming next:**
- [ ] Phase 1 — Personal Risk Register
- [ ] Phase 2 — Information Security Policy Suite
- [ ] Phase 2 — CIS Controls Gap Assessment Tool

---

*Built as part of a GRC analyst career development portfolio.*

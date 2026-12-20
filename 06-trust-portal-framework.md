# 06 — Security Trust Portal Framework

A blueprint for designing a **Security Trust Portal** (e.g., `trust.company.example`) that helps B2B customers, auditors, and non-technical stakeholders verify an organization's security posture quickly—without flooding the security team with repetitive email questionnaires.

> **Disclaimer:** This framework is an anonymized architectural concept. It contains no proprietary company URLs, policies, or certifications.

---

## 1. Public vs. NDA-Gated Content

| Tier | Who Can View | What Goes Here | Why |
| :--- | :--- | :--- | :--- |
| **Public** | Anyone (prospects, customers, partners) | High-level security overview, encryption standards (TLS 1.2+, AES-256), uptime/status link, privacy notice, responsible disclosure email, list of active compliance frameworks | Builds instant trust and answers 80% of initial sales/security questions |
| **Gated (NDA / Approved Request)** | Verified prospects & enterprise clients | Penetration test executive summary (redacted), SOC 2 / ISO 27001 certificates, full InfoSec policies, Business Continuity summary, completed SIG/CAIQ questionnaire | Protects sensitive architectural and audit details from unnecessary public exposure |

---

## 2. Core Sections of a Clean Trust Portal
1. **Hero & Security Summary:** Plain-English statement of how customer data is protected + direct link to report a vulnerability (`security@company.example`).
2. **Compliance Badges:** Clear distinction between **Certified / Audited** vs. **In Progress / Aligned** (never claim a certification before the audit closes).
3. **Security Controls Grid:** Concise cards covering *Data Encryption*, *Access & MFA*, *Monitoring & SIEM*, *Vulnerability Management*, and *Incident Response*.
4. **Subprocessors List:** Transparent table of third-party vendors that process customer data (name, purpose, hosting region).
5. **Request Access Flow:** Simple form/email workflow to request NDA-gated documents with owner approval.

---

## 3. Business Value
* Cuts repetitive back-and-forth security questionnaires during B2B sales cycles.
* Keeps security messaging honest, consistent, and accessible to non-technical decision makers.
* Reduces the risk of staff accidentally emailing outdated policies or unredacted audit PDFs.

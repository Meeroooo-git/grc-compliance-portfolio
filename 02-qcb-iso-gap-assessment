# 02 — QCB & ISO 27001 Style Gap Assessment Matrix

A structured control-assessment template demonstrating how an organization can map its current security posture against **ISO/IEC 27001** and **Qatar Central Bank (QCB)**–aligned fintech/banking cybersecurity domains.

> **Disclaimer:** This is a **generic portfolio template** using simulated compliance statuses. It does not reproduce proprietary regulatory text or reflect any real institution's audit.

---

## Status Legend
* **Compliant:** Control is implemented, operating, and backed by verifiable evidence.
* **Partial:** Control exists in practice, but documentation, coverage, or testing is incomplete.
* **Gap:** Control is missing or not yet enforced; requires a remediation item in the Risk Register.
* **N/A:** Control does not apply to the current scope (must include justification).

---

## Sample Control Assessment Matrix

| Control ID | Domain | Requirement Summary | ISO 27001 Ref (Theme) | Current Status | Evidence Required | Next Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CTL-01** | **Access Control** | MFA enforced for all admin, cloud, and email accounts | A.5.15 / A.8.5 | ✅ Compliant | IdP MFA enforcement screenshot | Maintain quarterly review |
| **CTL-02** | **Access Control** | Quarterly user access reviews completed for privileged accounts | A.5.18 | ⚠️ Partial | Review log & sign-off sheet | Formalize sign-off workflow |
| **CTL-03** | **Logging & Monitoring** | Centralized SIEM collecting auth, firewall, and endpoint alerts | A.8.15 / A.8.16 | ✅ Compliant | SIEM ingestion dashboard & alert rules | Expand coverage to new staging hosts |
| **CTL-04** | **Vulnerability Mgmt** | Regular vulnerability scans with tracked remediation SLAs | A.8.8 | ⚠️ Partial | Scan report + Risk Register | Track open CVEs to verified closure |
| **CTL-05** | **Incident Response** | Documented IR playbooks and tested escalation contacts | A.5.24 – A.5.26 | ✅ Compliant | IR Policy + tabletop exercise notes | Run annual phishing simulation |
| **CTL-06** | **Encryption** | TLS 1.2+ enforced in transit; encryption enabled at rest | A.8.24 | ✅ Compliant | SSL Labs / cloud disk config export | Schedule cert expiry alerts |
| **CTL-07** | **Vendor Risk** | Critical third-party vendors reviewed for security posture annually | A.5.19 – A.5.21 | ❌ Gap | Vendor questionnaire & SOC 2 / ISO certs | Create Tier-1 vendor register |
| **CTL-08** | **Business Continuity** | Tested backup restore procedure with defined RTO/RPO | A.8.13 | ⚠️ Partial | Restore drill report & timestamps | Complete Q1 restore test |

---

## How to Use in Audits
1. Collect **dated evidence** (screenshots, config exports, signed approvals) for every `Compliant` row.
2. Link every `Partial` or `Gap` row directly to an entry in **`01-risk-register`** with a target due date.
3. Re-evaluate statuses after remediation—never overwrite historical snapshots.

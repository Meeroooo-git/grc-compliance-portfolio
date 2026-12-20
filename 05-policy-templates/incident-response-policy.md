# Incident Response Policy (Template)

| Document Owner | Security / IT Lead | Review Cycle | Annual |
| :--- | :--- | :--- | :--- |
| **Version** | 1.0 | **Status** | Draft Template |

## 1. Purpose
Provide a consistent, calm process to detect, contain, investigate, and recover from security incidents while minimizing impact.

## 2. Severity Levels
* **Low (P3):** Isolated policy violation or blocked automated scan with no confirmed access.
* **Medium (P2):** Suspicious activity requiring verification, single phishing click without confirmed compromise, or minor misconfiguration.
* **High / Critical (P1):** Confirmed unauthorized access, credential compromise, active malware/ransomware, or suspected data exposure.

## 3. Response Lifecycle (NIST-Aligned)
1. **Triage & Detection:** Log the alert, verify timestamps, and rule out authorized engineering/user activity.
2. **Containment:** Isolate affected hosts, revoke compromised tokens/sessions, or block malicious IPs immediately.
3. **Eradication:** Remove root cause (patch vulnerability, delete persistence, rotate affected credentials).
4. **Recovery:** Restore services cleanly and monitor closely for 48 hours.
5. **Lessons Learned:** Hold a brief, blameless review within 5 business days and update detection rules or controls.

## 4. Reporting
Anyone who suspects a security issue must report it immediately via the designated security channel/email—never attempt to conceal or delete evidence.

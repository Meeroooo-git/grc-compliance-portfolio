# Access Control Policy (Template)

| Document Owner | Security / IT Lead | Review Cycle | Annual |
| :--- | :--- | :--- | :--- |
| **Version** | 1.0 | **Status** | Draft Template |

## 1. Purpose
Ensure that access to company systems, cloud platforms, and data is granted strictly on a **least-privilege, need-to-know** basis.

## 2. Scope
Applies to all employees, contractors, interns, and service accounts accessing company-managed systems or data.

## 3. Core Rules
1. **Individual Accounts:** Shared logins are prohibited for human users. Every person must authenticate with a unique account.
2. **Multi-Factor Authentication (MFA):** MFA is mandatory on email, cloud consoles, source control, VPN, and all administrative portals.
3. **Least Privilege:** Users receive only the minimum permissions required for their role. Admin rights are granted separately from daily user accounts.
4. **Joiner / Mover / Leaver (JML):**
   * *Joiners:* Access is approved by a manager before provisioning.
   * *Movers:* Unneeded permissions from previous roles are revoked upon role change.
   * *Leavers:* All accounts, VPN access, and API keys are disabled on the final working day.
5. **Access Reviews:** Privileged and admin accounts are reviewed **quarterly** by the system owner.

## 4. Exceptions
Any temporary exception must be documented, approved in writing by the Security Lead, and given an expiry date.

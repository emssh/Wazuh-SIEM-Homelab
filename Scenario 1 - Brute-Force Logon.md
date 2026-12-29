# Scenario #1: Brute-Force Logon Detection
**Objective:** To detect suspicious patterns of failed authentication attempts that indicate an attacker is attempting to guess user passwords via brute force.

This scenario simulates an attacker repeatedly failing to log in to a workstation account before successfully gaining access. The goal is to monitor Event IDs 4625 (failure) and 4624 (success).

**Skill Demonstrated:** Real-Time Log Monitoring, Threat Pattern Recognition using a SIEM Tool.
### Steps Performed (The Simulation)
1.  Locked the workstation and entered **6 wrong passwords** for an administrative account (`admin`).
2.  Attempted a final login with the correct password.
3.  Navigated to the Wazuh Dashboard's search interface.

![Dashboard](Images/dashboard.png)

5.  Searched specifically using the Windows Event ID filter: `data.win.system.eventID: 4625`.

![Failed Logon Results](Images/fail-results.png)

5.  Followed up by searching for successful logins using: `data.win.system.eventID: 4624`. Finding initial logon and logon after failed attempts.

![Successful Logon Results](Images/success-results.png)
### Analysis & Detection (What I Found)
*   **Key Event IDs:**
    *   `4625`: Failed Logon Attempt (Indicates brute force activity).
    *   `4624`: Successful Logon Attempt (Marks the moment of successful compromise).
*   **Detection Query Focus:** I found the most valuable detection signature is monitoring for a high volume of `4625` events originating from a single source IP or machine within a short time frame by filtering through logs to find the failed logons (`X` failures per minute).

### Recommended Response & Remediation (The Playbook)
This section outlines the full lifecycle response:

1.  **Containment:** Immediately block all login attempts originating from the suspicious source IP address at the network firewall level. If the source is internal, temporarily disable the compromised user account in Active Directory until credentials are reset.
2.  **Eradication:** Force a mandatory password reset for *all* accounts that failed or succeeded during the incident window. This mitigates the risk of credential reuse.
3.  **Recovery & Hardening (Prevention):**
    *   Implement **Multi-Factor Authentication (MFA)** on all privileged accounts (Domain Admins, etc.).
    *   Configure Domain Policy to enforce account lockout after a maximum of 5 attempts within a rolling window (e.g., 30 minutes).

### Lessons Learned
The weakest link is the reliance solely on local passwords. Implementing MFA and enforcing strict password policies are critical preventative controls that should be mandatory across the environment.

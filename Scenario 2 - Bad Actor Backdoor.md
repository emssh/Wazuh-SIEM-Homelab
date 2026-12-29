# Scenario #2: Bad Actor Backdoor & Persistence
**Objective:** To simulate, detect, and respond to a sophisticated attacker who gains initial access and then establishes persistence by creating unauthorized high-privilege accounts (a backdoor).

This scenario models an internal threat or compromised credential used to quietly escalate privileges. The attack path involves: 1) User creation $\rightarrow$ 2) Enabling the account $\rightarrow$ 3) Group modification (adding the new user to Administrators).

**Skill Demonstrated:** Threat Hunting, Lateral Movement Analysis, Privilege Escalation Detection.
### Steps Performed (The Simulation)
1.  **Initial Access:** Using PowerShell with elevated administrative rights, a new user account was created (`pwned`) and basic credentials were established. Then the `pwned` account was also given admin access to the computer (simulating an attacker creating a backdoor)

![Creating the Attacker Account](Images/making-user.png)

3.  **Persistence Establishment (Detection):** Monitoring the Wazuh Dashboard's Threat Hunting page revealed a chain of suspicious, low-volume events:
    *   Event A: Account creation.
    *   Event B: The account was enabled/activated.
    *   Event C: Group membership changes occurred, specifically adding `[pwned]` user (bad actor) to the **Administrators** group. 

![User Added Logs](Images/user-added-log.png)
(*Events bottom to top*)
### Analysis & Detection (What I Found)
 **Key Indicators of Compromise (IOCs):**
1.  **Unauthorized Account Creation:** Look for `NewUser` events without a preceding ticket or justification.
2.  **Group Membership Changes:** The most critical detection point is monitoring for any event on core security groups (e.g., 'Domain Admins', 'Administrators') that was initiated by an account.
3.  **Pattern Recognition:** Detection requires linking these disparate events: **Creation $\rightarrow$ Enablement $\rightarrow$ Privilege Elevation** and then responding with the right actions.

### Recommended Response & Remediation (The Playbook)
1.  **Triage:** Immediately investigate the source user and method used to execute the group membership change. Confirm if the account is genuinely needed.
2.  **Containment:** Disable the compromised backdoor account (`[Bad_Username]`) and revoke all credentials associated with it.
3.  **Eradication & Hardening (Prevention):**
    * **Implement Principle of Least Privilege** - Users should only belong to groups necessary for their job function, never directly into 'Administrators' and those in the Admin group should be verified before their groups are changed.
    * Configure a dedicated alert on all `Write` operations targeting core security group memberships in the SIEM. This must be a high-priority, automated alert.

### Lessons Learned
A true defense requires proactive threat hunting based on known attack patterns (like persistence mechanisms), rather than waiting for an explicit alert. Auditing all changes to critical groups is essential in keeping organizations safe.

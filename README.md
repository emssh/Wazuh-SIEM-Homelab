# SIEM Lab: Defensive Security Operations Showcase

## Introduction
This lab was created with the goal of understanding and practicing advanced security monitoring using Wazuh alongside Windows endpoints. The following scenarios detail key offensive techniques and the corresponding defensive detection and response measures achievable within a modern SIEM environment. For full technical details, remediation playbooks, and deep dives, please refer to the individual scenario documents linked below.

### **Tools Used:**
*   Wazuh Dashboard / SIEM Platform
*   Windows 11 Virtual Machine (Target/Endpoint)

### Project Diagram
![Diagram of the Lab Components](Images/lab-diagram.png)

### **Lab Scope**
Both scenarios demonstrate key skills in:
*   Real-Time Log Monitoring and Querying (Wazuh/SIEM).
*   Threat Pattern Recognition (Detecting sequences like Failure $\rightarrow$ Success, or Create $\rightarrow$ Elevate).
*   Developing proactive playbooks for Containment, Eradication, and Hardening.

---

## Scenario #1: Brute-Force Logon Detection
**Description:** This scenario simulates an attacker repeatedly failing to log in using brute force techniques. The goal is to demonstrate how to check SIEM tools monitoring failed authentication attempts (Event ID 4625) and alert security teams before a successful breach occurs.
**Read the full lab guide here: [[Scenario 1 - Brute-Force Logon]]**

---

## Scenario #2: Bad Actor Backdoor & Persistence
**Description:** This scenario simulates a sophisticated attack where an attacker gains initial access and establishes persistence by quietly creating unauthorized high-privilege accounts (a backdoor). The focus is on detecting subtle privilege escalation via group membership changes within the SIEM.
**Read the full lab guide here: [[Scenario 2 - Bad Actor Backdoor]]**

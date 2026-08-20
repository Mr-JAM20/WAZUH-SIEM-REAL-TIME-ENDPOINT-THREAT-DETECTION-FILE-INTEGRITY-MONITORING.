# WAZUH-SIEM-REAL-TIME-ENDPOINT-THREAT-DETECTION-FILE-INTEGRITY-MONITORING.
This project demonstrates the setup, simulation, and analysis of a cyber attack within a controlled sandbox environment. It highlights hands-on experience with EDR capabilities, File Integrity Monitoring (FIM), and centralized log analysis using Wazuh and Kali Linux.
---
 Project OverviewThe objective was to simulate a common attacker technique—persistence via the Windows Startup folder—and verify how modern security tools detect and log the threat.The environment consists of a Kali Linux attacker machine, a Windows 11 victim endpoint, and a Wazuh Security Monitoring server to aggregate logs.
---
# Technical ImplementationStep 
1: Adversary Simulation & EDR TriggerObjective: Establish persistence on the victim machine by placing a payload into a sensitive system folder.Action: Utilizing `PowerShell` on the Windows endpoint `(agent.name: JAM)`, an administrative command was executed to download an industry-standard threat simulation file (EICAR) directly into the global Windows Startup path`:C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup`EDR Response: RAV Endpoint Protection immediately flagged the file arrival in real-time, matching the signature `Test.Eicar!YGN`, restricting its execution, and alerting the local user interface.

Step 2: SIEM Log Collection & File Integrity Monitoring (FIM)Objective: Centralize the event details to verify that a security analyst would have full visibility into the file modifications.Action: The Wazuh Agent installed on the endpoint actively monitored the system directories using its Syscheck engine.Result: The event details were successfully parsed and shipped to the centralized Wazuh Dashboard for investigation.
---
# Log Analysis & Investigation Findings
The Wazuh log capture highlights 4 critical hits generated during the simulation window.Chronological Event Timeline
1.File Creation (Startup): The threat actor successfully dropped a file into the sensitive ...\Programs\Startup folder, triggering a Rule Level 5 (File added) alert.
2.EDR Intervention / Deletion: The local endpoint protection software immediately deleted or quarantined the file to minimize damage, triggering a Rule Level 7 (File deleted) alert.
3.Secondary Activity (Documents Directory): Additional file integrity tracking monitored a separate file path at `c:\users\public\documents\audit_proof.txt`, documenting its automated creation and rapid deletion

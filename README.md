# splunk-soc-lab
SOC monitoring lab using Splunk Enterprise for Windows Security Event Log analysis and brute-force detection simulation.
SOC Monitoring Lab (Splunk Enterprise)

This project demonstrates a Security Operations Center (SOC) style monitoring environment built using Splunk Enterprise to analyze Windows Security Event Logs and simulate brute-force attack detection.

🎯 Objectives
Ingest Windows Security Event Logs into Splunk Enterprise
Detect authentication failures (Event ID 4625)
Build dashboards for security monitoring
Simulate brute-force attack patterns
🧰 Tools Used
Splunk Enterprise
Windows Event Logs
Windows Operating System
📊 Key Detection Query
index=* EventCode=4625
| timechart count
🔍 Security Focus
Failed login attempts
Authentication monitoring
Basic intrusion detection concepts
📸 Dashboard Preview

<img width="2154" height="1660" alt="PANEL 1" src="https://github.com/user-attachments/assets/e3121d7b-8de7-4752-904f-e859b1abfb12" />


📚 What I Learned
SIEM fundamentals and log analysis
Event-based security monitoring
Basic detection engineering concepts
How brute-force attacks appear in logs

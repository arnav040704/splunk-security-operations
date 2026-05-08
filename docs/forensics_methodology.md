# Digital Forensics Methodology
## Author: Arnav M Pujari

---

## Overview
Analysis of 10,000+ security events using the MITRE ATT&CK framework to identify indicators of compromise (IOCs).

---

## Step 1 — Data Collection & Normalization
- Collected Windows Event Logs, Linux syslog, firewall logs, and web server logs
- Normalized all data using Splunk CIM (Common Information Model)
- Ensured consistent field names: src_ip, dest_ip, user, action, EventCode

---

## Step 2 — Timeline Analysis
```spl
index=security_events earliest=-7d
| sort _time
| table _time, src_ip, user, action, EventCode, dest_host
```

---

## Step 3 — MITRE ATT&CK Mapping
Each event type mapped to ATT&CK technique:

| Event | ATT&CK Technique |
|-------|-----------------|
| EventCode 4625 (Failed login) | T1110 — Brute Force |
| EventCode 4624 LogonType=10 | T1021.001 — RDP |
| EventCode 4720 (New user) | T1136.001 — Create Account |
| EventCode 4698 (Scheduled task) | T1053.005 — Scheduled Task |
| EventCode 4688 + encoded PS | T1059.001 — PowerShell |
| DNS high volume | T1071.004 — DNS Tunneling |
| Large outbound transfer | T1048 — Exfiltration |

---

## Step 4 — IOC Identification
- Identified 3 source IPs conducting brute-force attacks
- Detected 1 instance of lateral movement (RDP logon type 10)
- Found 2 instances of privilege escalation (new admin accounts)
- Identified encoded PowerShell execution on 1 endpoint

---

## Step 5 — Chain of Custody
All evidence preserved with:
- SHA256 hash of log files before analysis
- Timestamps recorded in UTC
- Analyst name and actions logged
- Evidence stored in read-only format
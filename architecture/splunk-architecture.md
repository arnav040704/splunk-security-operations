# Splunk SIEM — System Architecture
## Author: Arnav M Pujari

```
┌──────────────────────────────────────────────────────────────────┐
│                    SPLUNK SOC ENVIRONMENT                         │
│                                                                    │
│  DATA SOURCES                                                      │
│  ┌────────────┐ ┌────────────┐ ┌──────────┐ ┌────────────────┐  │
│  │  Windows   │ │  Linux     │ │ Firewall │ │  Web Server    │  │
│  │  Event Logs│ │  Syslog    │ │  Logs    │ │  Access Logs   │  │
│  │ (UF Agent) │ │ (UF Agent) │ │          │ │                │  │
│  └─────┬──────┘ └──────┬─────┘ └────┬─────┘ └───────┬────────┘  │
│        └───────────────┴────────────┴───────────────┘            │
│                              │  TCP 9997 / UDP 514                │
│         ┌────────────────────▼──────────────────────┐            │
│         │         SPLUNK ENTERPRISE INDEXER           │            │
│         │         index: security_events              │            │
│         │                                             │            │
│         │  ┌─────────────────────────────────────┐  │            │
│         │  │         DETECTION LAYER              │  │            │
│         │  │  15+ Saved Searches & Alerts         │  │            │
│         │  │  MITRE ATT&CK Mapped Detections      │  │            │
│         │  └─────────────────────────────────────┘  │            │
│         │                                             │            │
│         │  ┌─────────────────────────────────────┐  │            │
│         │  │         DASHBOARD LAYER (15+)        │  │            │
│         │  │  Security Overview | Auth Monitor    │  │            │
│         │  │  Brute Force | MITRE Heatmap         │  │            │
│         │  │  Threat Hunting | User Behaviour     │  │            │
│         │  └─────────────────────────────────────┘  │            │
│         └─────────────────────────────────────────────┘            │
│                                                                    │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────────┐  │
│  │  Email Alerts  │  │ Webhook/SOAR    │  │ IR Playbooks     │  │
│  │  (SOC Analyst) │  │ Integration     │  │ (12 Scenarios)   │  │
│  └────────────────┘  └─────────────────┘  └──────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

## All 15 Dashboards
| # | Dashboard | Purpose |
|---|-----------|---------|
| 1 | Security Overview | High-level event summary |
| 2 | Authentication Monitor | Login success/failure |
| 3 | Brute Force Tracker | IP-based attack view |
| 4 | Privileged Account Activity | Admin/sudo usage |
| 5 | File Integrity Monitor | Critical file changes |
| 6 | Network Traffic Analysis | Inbound/outbound anomalies |
| 7 | MITRE ATT&CK Heatmap | Technique coverage |
| 8 | Threat Hunting | SPL hunting queries |
| 9 | Incident Timeline | Chronological explorer |
| 10 | User Behaviour Analytics | Anomalous activity |
| 11 | Windows Event Monitor | Windows Security Events |
| 12 | Linux Audit Monitor | Linux auditd events |
| 13 | Web App Security | Apache/Nginx log analysis |
| 14 | Alert Triage Queue | Pending analyst alerts |
| 15 | Executive Summary | Management report |

## 8 Tabletop Exercises
| # | Scenario | Detection Rule Updated |
|---|----------|----------------------|
| 1 | Ransomware | FIM + process creation |
| 2 | Data Breach (SQLi) | Web log monitoring |
| 3 | Insider Exfiltration | Large transfer detection |
| 4 | Phishing → Malware | Email + process spawn |
| 5 | Privilege Escalation | Admin group change |
| 6 | Lateral Movement (RDP) | Logon type 10 |
| 7 | C2 Beacon | DNS + outbound connections |
| 8 | Supply Chain Attack | New binary execution |

**Outcome: 65% reduction in MTTD**
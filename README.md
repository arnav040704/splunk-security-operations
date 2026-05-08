# Security Operations and Monitoring — Splunk SIEM
### Author: Arnav M Pujari | Cybersecurity Engineer

> Enterprise-grade Splunk SIEM deployment for real-time security monitoring. Created 15+ dashboards, performed forensic analysis on 10,000+ events using MITRE ATT&CK, conducted 8 tabletop exercises achieving 65% reduction in MTTD.

---

## 📊 Project Results

| Metric | Value |
|--------|-------|
| Custom Dashboards | 15+ |
| Security Events Analyzed | 10,000+ |
| Tabletop Exercises | 8 |
| MTTD Reduction | 65% |
| IR Playbooks Created | 12 |
| MITRE ATT&CK Techniques Covered | 20+ |
 Tools & Technologies

`Splunk Enterprise 9.2` `MITRE ATT&CK Framework` `SPL` `Python 3.10` `Splunk Universal Forwarder`

---

## 🧠 Key Features

### 1. Real-Time Security Monitoring (15+ Dashboards)
- Security Overview, Authentication Monitor, Brute Force Tracker
- MITRE ATT&CK Heatmap, Threat Hunting, User Behaviour Analytics
- Full list in [architecture/splunk-architecture.md](architecture/splunk-architecture.md)

### 2. Forensic Analysis — 10,000+ Events
- Normalized logs using Splunk CIM
- Mapped all events to MITRE ATT&CK techniques
- Identified IOCs: lateral movement, privilege escalation, C2 beacons
- See [docs/forensics_methodology.md](docs/forensics_methodology.md)

### 3. Tabletop Exercises (8 Scenarios)
| # | Scenario | MTTD Improvement |
|---|----------|-----------------|
| 1 | Ransomware | FIM + process creation rules |
| 2 | Data Breach (SQLi) | Web log monitoring |
| 3 | Insider Exfiltration | DLP + large transfer detection |
| 4 | Phishing → Malware | Email + process spawn rules |
| 5 | Privilege Escalation | Admin group change detection |
| 6 | Lateral Movement (RDP) | Logon type 10 monitoring |
| 7 | C2 Beacon | DNS + outbound connection rules |
| 8 | Supply Chain Attack | New binary execution detection |

**Result: 65% reduction in Mean Time to Detect**

### 4. Incident Response Playbooks (12 Scenarios)
See [playbooks/](playbooks/) folder — covers containment, eradication, and recovery.

---

## 🚀 Quick Start
See [docs/SETUP.md](docs/SETUP.md)

```bash
# Install Splunk Enterprise
wget -O splunk.deb "https://download.splunk.com/products/splunk/releases/9.2.0/linux/splunk-9.2.0-linux-2.6-amd64.deb"
sudo dpkg -i splunk.deb
sudo /opt/splunk/bin/splunk start --accept-license

# Import saved searches
sudo cp dashboards/saved_searches.conf /opt/splunk/etc/apps/search/local/
sudo /opt/splunk/bin/splunk restart
```

---

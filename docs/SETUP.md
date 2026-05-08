# Splunk SIEM — Full Setup Guide
## Author: Arnav M Pujari

---

## Prerequisites
- Ubuntu 22.04 or Windows Server 2019
- Minimum 8GB RAM, 4 vCPUs, 100GB disk
- Splunk Enterprise free trial (splunk.com)

---

## Step 1 — Install Splunk Enterprise
```bash
wget -O splunk-9.2.0-linux-2.6-amd64.deb \
  "https://download.splunk.com/products/splunk/releases/9.2.0/linux/splunk-9.2.0-linux-2.6-amd64.deb"
sudo dpkg -i splunk-9.2.0-linux-2.6-amd64.deb
sudo /opt/splunk/bin/splunk start --accept-license
sudo /opt/splunk/bin/splunk enable boot-start
# Access: http://localhost:8000
```

---

## Step 2 — Create Security Index
```bash
sudo /opt/splunk/bin/splunk add index security_events \
  -maxTotalDataSizeMB 10240 \
  -frozenTimePeriodInSecs 7776000
```

---

## Step 3 — Configure Data Inputs

### Syslog (UDP 514)
```bash
sudo /opt/splunk/bin/splunk add udp 514 -sourcetype syslog -index security_events
```

### Windows Universal Forwarder
```powershell
# Download UF from splunk.com, then:
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" add forward-server <SPLUNK_IP>:9997
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" add monitor "C:\Windows\System32\winevt\Logs\Security.evtx" -index security_events
```

### Enable Receiving on Indexer
```bash
sudo /opt/splunk/bin/splunk enable listen 9997
sudo /opt/splunk/bin/splunk restart
```

---

## Step 4 — Install Security Apps
In Splunk Web → Apps → Find More Apps:
1. Splunk Security Essentials
2. MITRE ATT&CK App for Splunk
3. Splunk CIM (Common Information Model)

---

## Step 5 — Import Dashboards & Saved Searches
```bash
sudo cp dashboards/saved_searches.conf /opt/splunk/etc/apps/search/local/
sudo /opt/splunk/bin/splunk restart
```

---

## Step 6 — Verify
```bash
sudo /opt/splunk/bin/splunk search "index=security_events | head 10"
```
Open http://localhost:8000 → Search → run: `index=security_events | stats count by sourcetype`
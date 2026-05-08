# IR Playbook — Ransomware
## Author: Arnav M Pujari | MITRE ATT&CK: T1486 | Severity: CRITICAL

---

## 1. Detection
- Mass file renaming with unknown extensions
- Shadow copy deletion: `vssadmin delete shadows /all`
- Splunk alert firing on FIM + process creation rules

```spl
index=security_events
| search CommandLine="*vssadmin*delete*" OR CommandLine="*wbadmin*delete*"
| table _time, src_user, CommandLine, dest_host
```

---

## 2. Containment (within 15 minutes)
```bash
# Isolate Linux endpoint
iptables -I INPUT -j DROP && iptables -I OUTPUT -j DROP
iptables -I INPUT -s <ADMIN_IP> -j ACCEPT
```
```powershell
# Isolate Windows endpoint
netsh advfirewall set allprofiles firewallpolicy blockinbound,blockoutbound
Disable-ADAccount -Identity <compromised_user>
```
- [ ] Block C2 IPs at firewall
- [ ] Preserve memory dump before cleanup

---

## 3. Eradication
- Identify patient zero via Splunk timeline
- Hash suspicious binaries → submit to VirusTotal
- Remove malware and persistence mechanisms
- Check registry run keys

---

## 4. Recovery
- Verify backup predates infection
- Test restore on isolated environment
- Patch all systems before reconnecting
- Reset all affected credentials

---

## 5. Post-Incident Metrics
| Metric | Value |
|--------|-------|
| Time to Detect | |
| Time to Contain | |
| Systems Affected | |
| Recovery Time | |
# IR Playbook — Phishing Attack
## Author: Arnav M Pujari | MITRE ATT&CK: T1566 | Severity: HIGH

---

## 1. Detection
```spl
index=security_events EventCode=4688
| search ParentProcessName="*outlook*" OR ParentProcessName="*thunderbird*"
| table _time, src_user, New_Process_Name, CommandLine, dest_host
```

---

## 2. Containment
- [ ] Isolate affected endpoint
- [ ] Preserve email headers as evidence
- [ ] Block sender domain at email gateway
- [ ] Block malicious URLs at proxy/firewall
- [ ] Disable user account if credentials stolen

---

## 3. Eradication
- [ ] Admin-purge phishing email from all mailboxes
- [ ] Submit attachment hash to VirusTotal
- [ ] Remove downloaded malware
- [ ] Check for scheduled tasks and registry persistence
- [ ] Reset compromised passwords

---

## 4. Recovery
- [ ] Restore from clean backup if needed
- [ ] Re-enable account after password reset + MFA
- [ ] Update email filtering rules

---

## 5. Post-Incident
- [ ] Add IOCs to threat intel feed
- [ ] Schedule phishing simulation training
- [ ] Update Splunk detection rules
# IR Playbook — Data Breach
## Author: Arnav M Pujari | MITRE ATT&CK: T1530, T1213 | Severity: CRITICAL

---

## 1. Detection
```spl
index=security_events sourcetype=firewall action=allowed
| stats sum(bytes_out) as total by src_ip, dest_ip
| where total > 50000000
| eval total_MB=round(total/1024/1024,2)
```

---

## 2. Containment
- [ ] Identify and block exfiltration destination IP/domain
- [ ] Isolate source system
- [ ] Disable compromised account
- [ ] Preserve all logs with chain of custody

---

## 3. Scope Assessment
- [ ] Identify what data was accessed
- [ ] Determine if PII/sensitive data was involved
- [ ] Estimate volume of data exfiltrated
- [ ] Identify entry point (phishing? SQLi? credential theft?)

---

## 4. Legal & Compliance Notification
- [ ] Notify Legal team immediately if PII involved
- [ ] Check breach notification requirements (GDPR: 72 hours)
- [ ] Document all findings for regulatory reporting

---

## 5. Eradication & Recovery
- [ ] Patch exploited vulnerability
- [ ] Reset all potentially compromised credentials
- [ ] Review and tighten access controls
- [ ] Enable enhanced monitoring on affected systems

---

## 6. Post-Incident
- [ ] Root cause analysis
- [ ] Update DLP rules in Splunk
- [ ] Regulatory notification if required
- [ ] Customer notification if required
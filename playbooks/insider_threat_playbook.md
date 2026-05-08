# IR Playbook — Insider Threat
## Author: Arnav M Pujari | MITRE ATT&CK: T1078, T1048 | Severity: HIGH

---

## 1. Detection
```spl
index=security_events EventCode=4624
| eval hour=strftime(_time,"%H")
| where hour < 7 OR hour > 20
| stats count by src_user, dest_host
| where count > 3
```

```spl
index=security_events sourcetype=firewall
| stats sum(bytes_out) as total by src_ip, src_user
| eval total_MB=round(total/1024/1024,2)
| where total_MB > 500
```

---

## 2. Containment
> ⚠️ Notify HR and Legal BEFORE taking action. Do NOT confront the individual.

- [ ] Begin covert monitoring (with authorization)
- [ ] Preserve logs with SHA256 hash (chain of custody)
- [ ] Do NOT alert the suspected insider

---

## 3. Investigation
- [ ] Collect 90 days of access logs for suspected user
- [ ] Review DLP alerts
- [ ] Identify all systems and data accessed
- [ ] Preserve email records

---

## 4. Eradication (Post-HR Decision)
- [ ] Revoke all access (AD, VPN, cloud)
- [ ] Remote wipe company devices
- [ ] Change shared passwords
- [ ] Audit for created backdoors

---

## 5. Recovery
- [ ] Least privilege access audit for all users
- [ ] Implement DLP policies
- [ ] Enable enhanced logging for sensitive data
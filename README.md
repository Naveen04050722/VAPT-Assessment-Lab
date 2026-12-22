# VAPT Assessment Lab

**Vulnerability Assessment · Active Directory Security Review · Splunk SIEM Monitoring**

Prepared by: **Naveen Babu Nallabothula**

---

## 📄 Full Report

**→ [Open the full VAPT &amp; Splunk Assessment Report](https://naveen04050722.github.io/VAPT-Assessment-Lab/)**

The report covers scope, methodology, confirmed vs scanner-reported findings, manual validation, Active Directory security review, Splunk SIEM monitoring, detection mapping, and a remediation/retest matrix.

---

## 1. Project Overview

A hands-on Vulnerability Assessment and security review conducted in an isolated, authorised virtual lab. The assessment focuses on Windows infrastructure, network service enumeration, Active Directory security, SMB and FTP configuration, vulnerability scanning, and security event monitoring using Splunk.

The objective is to identify security weaknesses, validate observations through technical evidence, assess potential impact, and provide practical remediation recommendations.

---

## 2. Lab Environment

| Component | Environment |
|---|---|
| Attacker machine | Kali Linux |
| Domain Controller | Windows Server 2019 |
| Client 01 | Windows 10 Pro |
| Client 02 | Windows 7 Ultimate SP1 |
| Active Directory domain | cyber.domain |
| SIEM platform | Splunk Enterprise |
| Virtualization | Oracle VirtualBox |

---

## 3. Tools Used

- Kali Linux
- Nmap
- Tenable Nessus Essentials
- Active Directory Users and Computers
- PowerShell
- Windows Event Viewer
- Splunk Enterprise
- FTP and SMB assessment utilities
- Metasploit Framework — **not used** (no exploit payloads were run)

---

## 4. Methodology

### Phase 1 — Network Discovery and Enumeration
- Identify lab hosts.
- Perform network and port scanning.
- Enumerate available services.
- Review exposed network services and configurations.

### Phase 2 — Vulnerability Assessment
- Perform vulnerability scans using Nessus.
- Investigate identified security weaknesses.
- Review SMB and FTP configurations.
- Validate relevant findings where possible.
- Record evidence and assessment limitations.

### Phase 3 — Active Directory Security Review
- Review domain and account configurations.
- Examine password policy settings.
- Assess privileged group membership.
- Review relevant Windows security configurations.

### Phase 4 — Splunk SIEM Monitoring
- Collect Windows security events.
- Review event ingestion from lab systems.
- Analyse failed login activity.
- Examine authentication-related events.
- Develop and review monitoring searches.

---

## 5. Key Security Observations

- Unsupported Windows 7 SP1 operating system (Client02).
- Anonymous FTP access with write and delete permissions, mapped to the IIS web root.
- ASP.NET web shell (`cmdasp.aspx`) found and statically inspected — execution not tested.
- SMB signing not required on Client01 and Client02.
- MS17-010 confirmed vulnerable on Client02; remediation attempt failed and retest still reported VULNERABLE.
- Active Directory lockout threshold = 0; minimum password length = 7; test accounts `Spray Test 01–03` enabled.
- Splunk ingested Security events from DC (112) and Client01 (23); Kerberos 4768/4769 baseline observed; failed-logon (4625) search and alert configured.

Full technical detail, validation results, impact, detection mapping, and remediation recommendations are in the **full report**.

---

## 6. Evidence and Screenshots

Screenshots and raw outputs are stored in the `evidence/` folder:

| Category | Folder |
|---|---|
| Lab network and host discovery | [`evidence/network/`](evidence/network/) |
| Nmap full TCP scans | [`evidence/nmap/`](evidence/nmap/) |
| Nessus scan summaries | [`evidence/nessus/`](evidence/nessus/) |
| FTP anonymous access and write test | [`evidence/ftp/`](evidence/ftp/) |
| SMB signing validation | [`evidence/smb/`](evidence/smb/) |
| Splunk ingestion and searches | [`evidence/splunk/`](evidence/splunk/) |
| Active Directory policy and groups | [`evidence/ad/`](evidence/ad/) |

---

## 7. Scope and Disclaimer

All activities were performed in an authorised, isolated virtual lab environment for educational and cybersecurity skill-development purposes.

The assessment is limited to the systems and configurations included in the lab. This project documents assessment observations and validation limitations. It does not claim successful exploitation, privilege escalation, or domain compromise unless supported by verifiable evidence.

---

## 8. Conclusion

This project provided practical experience in vulnerability assessment, network enumeration, Windows infrastructure security, Active Directory review, and SIEM-based security monitoring. It demonstrates a structured assessment workflow involving discovery, validation, evidence collection, analysis, and remediation recommendations.

**Author:** Naveen Babu Nallabothula  
**Focus Areas:** Vulnerability Assessment | Penetration Testing | Active Directory Security | SOC | SIEM

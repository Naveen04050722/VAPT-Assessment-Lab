# VAPT Assessment Lab

## Vulnerability Assessment | Active Directory Security Review | Splunk SIEM Monitoring

**Prepared by:** Naveen Babu Nallabothula

---

## 1. Project Overview

This project documents a hands-on Vulnerability Assessment and security review conducted in an isolated virtual lab environment.

The assessment focuses on Windows infrastructure, network service enumeration, Active Directory security, SMB and FTP configuration, vulnerability scanning, and security event monitoring using Splunk.

The objective is to identify security weaknesses, validate observations through technical evidence, assess potential impact, and provide practical remediation recommendations.

## 2. Project Objectives

- Discover hosts and enumerate exposed network services.
- Assess Windows operating system security.
- Identify potential vulnerabilities and misconfigurations.
- Review Active Directory security configurations.
- Examine SMB and FTP security.
- Analyse Windows security events.
- Use Splunk to monitor and investigate security events.
- Document findings, evidence, limitations, and remediation recommendations.

## 3. Lab Environment

| Component | Environment |
|---|---|
| Attacker machine | Kali Linux |
| Domain Controller | Windows Server 2019 |
| Client 01 | Windows 10 Pro |
| Client 02 | Windows 7 Ultimate SP1 |
| Active Directory domain | `cyber.domain` |
| SIEM platform | Splunk Enterprise |
| Virtualization | Oracle VirtualBox |

## 4. Tools and Technologies

- Kali Linux
- Nmap
- Tenable Nessus Essentials
- Metasploit Framework (where applicable)
- Windows Server administration tools
- Active Directory Users and Computers
- PowerShell
- Windows Event Viewer
- Splunk Enterprise
- FTP and SMB assessment utilities

## 5. Assessment Methodology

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

## 6. Key Security Observations

The assessment documented observations involving:

- Unsupported Windows 7 SP1 operating system.
- Anonymous FTP access and file permission exposure.
- SMB signing not required on certain client systems.
- Active Directory password policy weaknesses.
- Windows security event collection and monitoring through Splunk.

Detailed technical evidence, validation results, impact, and remediation recommendations should be reviewed in the project documentation.

## 7. Evidence and Screenshots

### Lab Network
![Kali Network Configuration](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/01_Kali_Network_Configuration.jpg?raw=true)

![Client01 IP and Hostname](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/02_Client01_IP_Hostname.jpg?raw=true)

### Network Enumeration
![Client01 Nmap](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/05_Client01_Nmap_Service_Enumeration.jpg?raw=true)

![Client02 Nmap](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/06_Client02_Nmap_Service_Enumeration.jpg?raw=true)

### FTP Assessment
![Anonymous FTP Validation](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/07_Client02_Anonymous_FTP_Validation.jpg?raw=true)

![FTP Write Test](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/08_Client02_FTP_Write_Test.jpg?raw=true)

### Nessus Vulnerability Assessment
![Nessus DC Overview](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/12_Nessus_DC_Overview.jpg?raw=true)

### Windows Security Evidence
![Windows CLI Evidence](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/17_Windows_CLI_Evidence.jpg?raw=true)

### Splunk SIEM Monitoring
![Splunk Event Ingestion](https://github.com/Naveen04050722/VAPT-Assessment-Lab/blob/main/evidence/screenshots/22_Splunk_Event_Ingestion.jpg?raw=true)

## 8. Scope and Disclaimer

All activities were performed in an authorized, isolated virtual lab environment for educational and cybersecurity skill-development purposes.

The assessment is limited to the systems and configurations included in the lab.

This project documents assessment observations and validation limitations. It does not claim successful exploitation, privilege escalation, or domain compromise unless supported by verifiable evidence.

## 9. Conclusion

This project provided practical experience in vulnerability assessment, network enumeration, Windows infrastructure security, Active Directory review, and SIEM-based security monitoring.

It demonstrates a structured assessment workflow involving discovery, validation, evidence collection, analysis, and remediation recommendations.

---

**Author:** Naveen Babu Nallabothula

**Focus Areas:** Vulnerability Assessment | Penetration Testing | Active Directory Security | SOC | SIEM

# VAPT Assessment Lab

**Vulnerability Assessment · Active Directory Security Review · Splunk SIEM Monitoring**

Prepared by: **Naveen Babu Nallabothula**

---

## 📄 Full Report

**→ [Open the full VAPT & Splunk Assessment Report](https://naveen04050722.github.io/VAPT-Assessment-Lab/)**

---

## 1. Project Overview

A hands-on Vulnerability Assessment and security review conducted in an isolated, authorised virtual lab. The assessment focuses on Windows infrastructure, network service enumeration, Active Directory security, SMB and FTP configuration, vulnerability scanning, and security event monitoring using Splunk.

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

## 4. Key Security Observations

- Unsupported Windows 7 SP1 operating system (Client02).
- Anonymous FTP access with write and delete permissions, mapped to the IIS web root.
- ASP.NET web shell (`cmdasp.aspx`) found and statically inspected — execution not tested.
- SMB signing not required on Client01 and Client02.
- MS17-010 confirmed vulnerable on Client02; remediation attempt failed and retest still reported VULNERABLE.
- Active Directory lockout threshold = 0; minimum password length = 7; test accounts `Spray Test 01–03` enabled.
- Splunk ingested Security events from DC (112) and Client01 (23); Kerberos 4768/4769 baseline observed; failed-logon (4625) search and alert configured.

Full detail is in the **full report**.

---

## 5. Evidence and Screenshots

Screenshots are in [`evidence/screenshots/`](evidence/screenshots/):

| File | Shows |
|---|---|
| [01_Kali_Network_Configuration.jpg](evidence/screenshots/01_Kali_Network_Configuration.jpg) | Kali network configuration |
| [02_Client01_IP_Hostname.jpg](evidence/screenshots/02_Client01_IP_Hostname.jpg) | Client01 IP and hostname |
| [05_Client01_Nmap_Service_Enumeration.jpg](evidence/screenshots/05_Client01_Nmap_Service_Enumeration.jpg) | Client01 Nmap service enumeration |
| [06_Client02_Nmap_Service_Enumeration.jpg](evidence/screenshots/06_Client02_Nmap_Service_Enumeration.jpg) | Client02 Nmap service enumeration |
| [07_Client02_Anonymous_FTP_Validation.jpg](evidence/screenshots/07_Client02_Anonymous_FTP_Validation.jpg) | Client02 anonymous FTP validation |
| [08_Client02_FTP_Write_Test.jpg](evidence/screenshots/08_Client02_FTP_Write_Test.jpg) | Client02 FTP write test |
| [12_Nessus_DC_Overview.jpg](evidence/screenshots/12_Nessus_DC_Overview.jpg) | Nessus DC overview |
| [17_Windows_CLI_Evidence.jpg](evidence/screenshots/17_Windows_CLI_Evidence.jpg) | Windows CLI evidence |
| [22_Splunk_Event_Ingestion.jpg](evidence/screenshots/22_Splunk_Event_Ingestion.jpg) | Splunk event ingestion |

---

## 6. Scope and Disclaimer

All activities were performed in an authorised, isolated virtual lab environment for educational and cybersecurity skill-development purposes.

The assessment is limited to the systems and configurations included in the lab. This project documents assessment observations and validation limitations. It does not claim successful exploitation, privilege escalation, or domain compromise unless supported by verifiable evidence.

---

## 7. Conclusion

This project provided practical experience in vulnerability assessment, network enumeration, Windows infrastructure security, Active Directory review, and SIEM-based security monitoring.

**Author:** Naveen Babu Nallabothula  
**Focus Areas:** Vulnerability Assessment | Penetration Testing | Active Directory Security | SOC | SIEM

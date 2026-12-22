# VAPT Assessment Lab
## Vulnerability Assessment, Active Directory Security Review & Splunk SIEM Monitoring

**Prepared by:** Naveen Babu Nallabothula

## 1. Project Overview

This project documents a hands-on cybersecurity assessment conducted in an isolated virtual lab environment.

The assessment combines vulnerability assessment, Windows infrastructure security review, Active Directory security analysis and SIEM monitoring using Splunk.

The objective was to identify security weaknesses, examine their potential impact, review security configurations and document appropriate remediation recommendations.

## 2. Project Objectives

- Identify exposed network services and potential vulnerabilities.
- Assess Windows operating system security.
- Review Active Directory security configurations.
- Examine SMB and FTP security.
- Analyse Windows security events.
- Configure and review log monitoring using Splunk.
- Document findings, evidence and remediation recommendations.

## 3. Lab Environment

| Component | Environment |
|---|---|
| Attacker machine | Kali Linux |
| Domain Controller | Windows Server 2019 |
| Client machine 1 | Windows 10 Pro |
| Client machine 2 | Windows 7 Ultimate SP1 |
| Domain | cyber.domain |
| SIEM | Splunk |
| Virtualization | Isolated virtual lab |

## 4. Tools Used

- Kali Linux
- Nmap
- Metasploit Framework (where applicable)
- Windows Server tools
- Active Directory Users and Computers
- PowerShell
- Splunk Enterprise
- Windows Event Viewer

## 5. Assessment Phases

### Phase 1 — Vulnerability Assessment

- Network discovery and service enumeration.
- Identification of exposed services.
- Vulnerability investigation.
- FTP and SMB security assessment.
- Evidence collection and risk analysis.

### Phase 2 — Active Directory Security Review and SIEM Monitoring

- Active Directory configuration review.
- Password policy assessment.
- SMB signing configuration review.
- Windows Security event collection.
- Splunk monitoring and event analysis.

## 6. Key Security Observations

The assessment documented the following observations:

- Unsupported Windows 7 SP1 operating system.
- Anonymous FTP access and insecure file permissions.
- SMB signing not required on certain client systems.
- Active Directory password policy weaknesses.
- Windows security event monitoring through Splunk.

Detailed findings, evidence and remediation recommendations will be documented separately.

## 7. Evidence and Documentation

Screenshots and technical evidence will be organized by assessment phase and activity.

See the `docs/`, `findings/` and `screenshots/` directories for detailed documentation.

## 8. Scope and Disclaimer

All activities were performed in an authorized, isolated virtual lab environment for educational and cybersecurity skill-development purposes.

This project documents assessment observations and validation limitations. It does not claim successful exploitation, privilege escalation or domain compromise unless supported by evidence.

## 9. Conclusion

This project provided practical experience in vulnerability assessment, Windows infrastructure security, Active Directory security review and SIEM-based monitoring.

It demonstrates a structured approach to identifying security weaknesses, analysing evidence and recommending remediation.

---

**Author:** Naveen Babu Nallabothula  
**Focus Areas:** Vulnerability Assessment | Penetration Testing | Active Directory Security | SOC | SIEM

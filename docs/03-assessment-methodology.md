# 03 — Assessment Methodology and Tools

## 1. Assessment Methodology

The assessment followed a structured approach across two phases in an authorized, isolated virtual lab.

### Phase 1 — Vulnerability Assessment and Validation

1. **Lab preparation:** Identified the in-scope virtual machines and confirmed the assessment environment.
2. **Network discovery:** Used Nmap to identify hosts and exposed network services.
3. **Service enumeration:** Reviewed discovered services and their configurations.
4. **Vulnerability assessment:** Investigated potential vulnerabilities using network assessment and vulnerability scanning tools.
5. **Manual validation:** Reviewed relevant security configurations and validated observations where evidence was available.
6. **Active Directory review:** Examined domain security settings, password policy and SMB signing configuration.
7. **Documentation:** Recorded observations, evidence, potential impact and remediation recommendations.

### Phase 2 — Active Directory and SIEM Monitoring

1. Reviewed Active Directory and domain health.
2. Examined Kerberos authentication activity.
3. Configured and reviewed Windows Security event collection.
4. Used Splunk to search and analyse collected events.
5. Reviewed monitoring dashboards and alert configuration.
6. Documented monitoring gaps and validation limitations.

## 2. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment platform |
| Nmap | Network discovery and service enumeration |
| Nessus | Vulnerability assessment |
| Windows Server tools | Domain and server security review |
| PowerShell | Windows configuration and event investigation |
| Windows Event Viewer | Security event inspection |
| Splunk Enterprise | Log collection, searching and monitoring |
| VirtualBox / VMware | Isolated lab virtualization |

## 3. Validation Approach

Assessment observations were reviewed using available scan results, configuration checks and screenshots.

The MS17-010 check used a non-exploit Nmap validation script. No destructive exploit payload was executed.

The ASP.NET web shell was inspected statically and was not executed.

Kerberos 4768 and 4769 events using AES-256 were treated as observed baseline activity, not evidence of Kerberoasting.

## 4. Monitoring Validation

Splunk Security log ingestion was evidenced for the Domain Controller and Client01 through TCP port 9997.

Client02 log forwarding and end-to-end alert delivery were not fully evidenced and remain open validation items.

## 5. Scope and Safety

Testing was restricted to the authorized lab systems:

- Kali Linux
- Windows Server 2019 Domain Controller
- Windows 10 Pro Client01
- Windows 7 Ultimate SP1 Client02

Other hosts discovered during network discovery were excluded from scanning and validation.

## 6. Methodology Limitations

The assessment does not claim successful exploitation, privilege escalation, lateral movement or domain compromise.

All findings must be interpreted according to the evidence and validation limitations documented in this project.

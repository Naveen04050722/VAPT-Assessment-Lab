# Consolidated Security Findings and Remediation

## 1. Executive Summary

The VAPT assessment identified security weaknesses across the Windows lab environment, including legacy operating system exposure, SMB configuration weaknesses, FTP access-control issues, Active Directory password policy weaknesses and monitoring gaps.

## 2. Consolidated Findings

| ID | Finding | Affected System | Severity / Priority |
|---|---|---|---|
| VAPT-01 | Unsupported Windows operating system | Client02 | Critical |
| VAPT-02 | MS17-010 / SMBv1 vulnerability | Client02 | High |
| VAPT-03 | Anonymous FTP read, write and delete access | Client02 | High |
| VAPT-04 | FTP upload directory exposed through IIS | Client02 | High |
| VAPT-05 | SMB signing not required | Client01 and Client02 | Medium |
| VAPT-06 | Weak password policy settings | Domain | High |
| VAPT-07 | Temporary test accounts enabled | Domain | Medium |
| VAPT-08 | ICMP timestamp information disclosure | Client01 | Low |
| VAPT-09 | Incomplete endpoint log forwarding | Client02 | Monitoring gap |

*Priorities are assessment recommendations; they are not all independently verified scanner severity ratings.*

## 3. Remediation Recommendations

### 3.1 Unsupported Operating System
- Upgrade or replace Windows 7.
- Use supported operating systems with current security updates.

### 3.2 MS17-010 / SMBv1
- Apply applicable security updates.
- Disable SMBv1 where possible.
- Restrict SMB network access.
- Perform an authorized vulnerability retest.

### 3.3 FTP and IIS
- Disable anonymous FTP access.
- Remove unnecessary write and delete permissions.
- Separate FTP uploads from the IIS web root.
- Prevent execution of uploaded scripts.
- Review suspicious ASP.NET files.

### 3.4 SMB Signing
- Require SMB signing on supported endpoints.
- Validate the configuration after remediation.

### 3.5 Active Directory
- Increase minimum password length.
- Configure an appropriate account lockout policy.
- Disable unused temporary accounts.
- Review account permissions regularly.

### 3.6 SIEM Monitoring
- Complete Client02 log forwarding.
- Monitor failed login events.
- Create and validate security alerts.
- Monitor forwarder health.

## 4. Validation Status

| Finding | Validation Status |
|---|---|
| MS17-010 | Confirmed by Nmap; retest remained vulnerable |
| SMB signing | Configuration observed and corroborated |
| Anonymous FTP | Access validated |
| FTP-to-IIS exposure | Upload and web access validated |
| ASP.NET web shell | Source inspected; not executed |
| Password policy | Configuration observed |
| Splunk ingestion | DC and Client01 ingestion evidenced |

## 5. Assessment Limitations

The assessment was conducted in an isolated authorized lab. No successful exploitation, privilege escalation, lateral movement or domain compromise is claimed.

Some Nessus detections were not independently validated. Findings should be retested after remediation.

## 6. Conclusion

The assessment identified several security improvement opportunities. Remediation should prioritize the unsupported operating system, SMBv1 exposure, FTP permissions and Active Directory security settings. Follow-up testing should verify that identified weaknesses have been resolved.

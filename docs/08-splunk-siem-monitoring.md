# Splunk SIEM Monitoring Assessment

## 1. Overview

Splunk Enterprise was used to collect and monitor Windows security events from the Active Directory environment.

The objective was to validate log forwarding, review authentication activity and observe security events.

## 2. SIEM Architecture

| Component | Role |
|---|---|
| Splunk Enterprise | Central log monitoring |
| Windows Server 2019 DC | Domain Controller log source |
| Windows 10 Client01 | Windows endpoint log source |
| Windows 7 Client02 | Additional endpoint under assessment |
| TCP 9997 | Splunk receiving port |

## 3. Log Ingestion Validation

Windows event logs were forwarded to Splunk using the Splunk Universal Forwarder.

The assessment report recorded the following event counts:

| Log Source | Events Recorded |
|---|---:|
| Domain Controller | 112 |
| Windows 10 Client01 | 23 |

Client02 forwarding was pending. End-to-end alert delivery for Client02 was not evidenced.

## 4. Failed Login Monitoring

Windows Security Event ID **4625** was reviewed to identify failed login attempts.

This event can help analysts investigate:

- Repeated authentication failures.
- Potential password guessing.
- Suspicious account activity.
- Unusual authentication patterns.

## 5. Kerberos Monitoring

Kerberos authentication events were reviewed:

- Event ID 4768 — Kerberos authentication ticket requested.
- Event ID 4769 — Kerberos service ticket requested.

AES-256 encryption (`0x12`) was observed in the recorded activity. This was treated as normal authentication baseline activity, not evidence of Kerberoasting.

## 6. Monitoring Limitations

- Client02 log forwarding was pending.
- End-to-end alert delivery was not evidenced for all endpoints.
- The observed event counts represent the assessment evidence, not continuous production monitoring.

## 7. Recommendations

- Complete log forwarding configuration for all in-scope endpoints.
- Monitor failed authentication events.
- Create alerts for repeated failed login attempts.
- Review Kerberos authentication activity for suspicious patterns.
- Validate alert delivery and investigate test alerts.
- Regularly monitor forwarder health and ingestion gaps.

## 8. Conclusion

The assessment demonstrated Windows event ingestion from the Domain Controller and Windows 10 Client01 into Splunk. Failed login and Kerberos activity were reviewed to establish a basic security monitoring baseline.

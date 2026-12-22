# 02 — Lab Architecture

## 1. Environment Overview

The assessment was performed in an isolated virtual lab environment containing Linux and Windows systems.

The environment was designed to assess network services, Windows infrastructure, Active Directory security and centralized event monitoring.

## 2. Lab Components

| Machine | Operating System | Role |
|---|---|---|
| Attacker | Kali Linux | Network discovery and security assessment |
| Domain Controller | Windows Server 2019 | Active Directory and DNS |
| Client01 | Windows 10 Pro | Domain client and Windows event monitoring |
| Client02 | Windows 7 Ultimate SP1 | Legacy operating system security assessment |
| SIEM | Splunk | Windows log collection and monitoring |

## 3. Active Directory Environment

- Domain: `cyber.domain`
- Domain Controller: Windows Server 2019
- Client systems: Windows 10 Pro and Windows 7 Ultimate SP1

## 4. Network Assessment

Network discovery and service enumeration were performed from the Kali Linux assessment machine against the authorized lab systems.

The Kali Linux IP address differed between assessment phases:

- Phase 2: `10.0.0.171`
- Phase 1: `10.0.0.157`

These addresses represent the assessment machine's recorded addresses during their respective phases.

## 5. SIEM Monitoring Architecture

Splunk was used to collect and analyse Windows Security events from the assessed environment.

The documented monitoring scope included:

- Domain Controller Windows Security logs.
- Client01 Windows Security logs.
- Authentication-related event analysis.

Client02 log forwarding and alert delivery were not fully verified and remain documented limitations.

## 6. Architecture Limitations

The architecture description reflects the systems and monitoring paths documented in the assessment.

It does not imply that all endpoints had successful log forwarding or that every monitoring alert was validated.

## 7. Security Considerations

- Assessment activities were conducted in an authorized lab.
- Systems were used for educational security testing.
- Findings were documented with their evidence and limitations.
- No unverified exploitation or compromise is claimed.

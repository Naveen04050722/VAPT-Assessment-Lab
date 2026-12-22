# 04 — Nmap Network Enumeration

## 1. Objective

Network enumeration was performed to identify exposed TCP services, service versions, operating system indicators and security configurations on the authorized lab systems.

## 2. Tool Used

**Nmap — Network Mapper**

The following scan command pattern was used for the in-scope systems:

```bash
sudo nmap -sV -sC -O -p- -T3 <TARGET_IP> -oN <HOST>_full_scan.txt
```

### Command Explanation

| Option | Purpose |
|---|---|
| `-sV` | Detect service versions |
| `-sC` | Run default NSE scripts |
| `-O` | Attempt OS detection |
| `-p-` | Scan all TCP ports |
| `-T3` | Normal timing template |
| `-oN` | Save results in normal text format |

## 3. Domain Controller Enumeration

**Target:** Windows Server 2019 Domain Controller  
**IP:** `10.0.0.132`  
**Hostname:** `WIN-VBNMIBCTJID`  
**Domain:** `cyber.domain`

### Observed Open Services

| Port | Service |
|---|---|
| 53 | DNS |
| 88 | Kerberos |
| 135 | MSRPC |
| 139 | NetBIOS |
| 389 | LDAP |
| 445 | SMB |
| 464 | kpasswd |
| 636 | LDAPS |
| 3268 | Global Catalog |
| 3269 | Global Catalog over SSL |
| 5985 | WinRM |

Additional RPC and HTTP-related services were also observed.

### Security Observation

LDAP enumeration identified the domain and hostname. SMB2 signing was enabled and required on the Domain Controller.

## 4. Client01 Enumeration

**Target:** Windows 10 Pro  
**IP:** `10.0.0.117`  
**Hostname:** Client01

### Observed Open Services

| Port | Service |
|---|---|
| 135 | MSRPC |
| 139 | NetBIOS |
| 445 | SMB |
| 5040 | Unidentified service |

Dynamic RPC ports were also observed.

### Security Observation

SMB 3.1.1 signing was enabled but not required.

## 5. Client02 Enumeration

**Target:** Windows 7 Ultimate SP1  
**IP:** `10.0.0.131`  
**Hostname:** Client02

### Observed Open Services

| Port | Service |
|---|---|
| 21 | Microsoft FTP Service |
| 80 | Microsoft IIS 7.5 |
| 135 | MSRPC |
| 139 | NetBIOS |
| 445 | SMB |
| 554 | Tentative RTSP identification |
| 2869 | HTTPAPI |
| 10243 | HTTPAPI |

Dynamic RPC ports were also observed.

### Security Observations

- Anonymous FTP access was available.
- SMB2 2.1 signing was enabled but not required.
- The system was identified as Windows 7 Ultimate SP1.

## 6. Nessus Assessment Summary

The Domain Controller scan reported 23 informational findings.

The supplied summary did not include detailed plugin evidence for the Domain Controller. Therefore, this informational-only result should not be interpreted as proof that the system has no security weaknesses.

## 7. Assessment Notes

- Only authorized lab systems were assessed.
- Other discovered network hosts were excluded from scanning and validation.
- OS detection results are treated as fingerprint estimates and were cross-checked against lab configuration and SMB discovery.
- Service discovery does not by itself prove that a vulnerability is exploitable.

## 8. Conclusion

Nmap enumeration identified the network services exposed by the Domain Controller and both Windows clients.

The results provided a foundation for the subsequent FTP, SMB, vulnerability and Active Directory security reviews.

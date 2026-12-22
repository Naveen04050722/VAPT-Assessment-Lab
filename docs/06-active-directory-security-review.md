# Active Directory Security Review

## 1. Overview

An Active Directory security review was conducted in the isolated `cyber.domain` lab environment to identify weaknesses in domain password policies, account security and SMB configuration.

**Domain Controller:** Windows Server 2019  
**Domain:** `cyber.domain`

## 2. Password Policy Assessment

The following password policy settings were observed:

| Policy | Observed Configuration |
|---|---|
| Account lockout threshold | 0 (No account lockout) |
| Minimum password length | 7 characters |
| Password complexity | Enabled |
| Password history | Enabled |
| Reversible encryption | Disabled |

### Security observations

- The account lockout threshold of 0 means failed login attempts do not trigger account lockout.
- The minimum password length of 7 characters is weak by modern security standards.
- Password complexity and password history were enabled.
- Reversible password encryption was disabled.

### Recommendations

- Configure an appropriate account lockout threshold and observation window.
- Increase the minimum password length.
- Consider using longer passphrases and appropriate password protection policies.
- Regularly review domain password policy settings.

## 3. Test Account Review

Three temporary accounts named `Spray Test 01`, `Spray Test 02` and `Spray Test 03` were observed as enabled during the assessment.

**Recommendation:** Disable or remove temporary testing accounts when testing is complete. Review account permissions and ensure that unused accounts cannot be used for unauthorized access.

## 4. SMB Security Review

SMB signing configurations were reviewed across the lab systems.

| System | SMB Signing Configuration |
|---|---|
| Windows Server 2019 DC | Enabled and required |
| Windows 10 Client01 | Enabled but not required |
| Windows 7 Client02 | Enabled but not required |

### Security impact

When SMB signing is not required, the system may be exposed to certain relay and man-in-the-middle attack scenarios, depending on other network and authentication controls.

### Recommendations

- Require SMB signing on supported systems.
- Review legacy SMB configurations.
- Disable SMBv1 where it is not required.
- Retest SMB security settings after remediation.

## 5. Assessment Limitations

This review documents the configurations observed in the lab. It does not claim successful domain compromise, privilege escalation or unauthorized access.

## 6. Conclusion

The review identified opportunities to improve password policy enforcement, temporary account management and SMB security. These controls should be strengthened and validated through a follow-up assessment.

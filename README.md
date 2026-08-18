# Windows Authentication Attack Detection & Incident Response Lab

## Overview

This project simulates a Windows domain authentication attack and walks through the full SOC workflow: establishing a normal baseline, generating controlled authentication activity from Kali Linux, detecting failed and successful logons in Wazuh, correlating Windows Security events, triggering an account lockout, investigating the source, performing remediation, and validating recovery.

The lab was built to practice analyst reasoning rather than simply generating alerts. Each step focused on the questions a SOC analyst should answer:

- What happened?
- Which user and host were involved?
- Where did the authentication originate?
- Which protocol was used?
- Was the activity successful or unsuccessful?
- Did the behavior match the user's normal baseline?
- Did multiple events form an attack pattern?
- What containment and recovery actions were appropriate?
- How was remediation verified?

## Lab Environment

| System | Role | IP |
|---|---|---|
| DC01 | Windows Server Domain Controller | 10.0.0.50 |
| WIN11-CLIENT01 | Domain-joined Windows workstation | 10.0.0.60 |
| WAZUH01 | Wazuh Manager / Indexer / Dashboard | 10.0.0.70 |
| KALI01 | Controlled attacker system | 10.0.0.80 |

Domain: `corp.local`

## Scenario

A normal domain user, `CORP\soc.testuser`, was first observed authenticating from the expected workstation at `10.0.0.60` using Kerberos. Controlled authentication activity was then generated from Kali Linux at `10.0.0.80`.

The investigation identified:

- Successful NTLMv2 network authentication from KALI.
- Repeated failed logons against the same account.
- Three failures within the configured lockout threshold.
- Windows Event 4740 showing the account was locked out.
- Wazuh escalation from level 5 failed-logon alerts to a level 9 account-lockout alert.
- Password reset and verification that the old credential no longer worked.
- Successful post-remediation Kerberos authentication from the legitimate workstation.

## Key Windows Events

| Event ID | Meaning | Use in this lab |
|---|---|---|
| 4624 | Successful logon | Baseline and suspicious successful authentication |
| 4625 | Failed logon | Password-guessing activity |
| 4634 | Logoff | Session correlation |
| 4740 | Account locked out | Impact / threshold reached |
| 4769 | Kerberos service ticket requested | Baseline Kerberos correlation |

## Important Findings

### Normal authentication baseline

The expected user activity came from:

- User: `soc.testuser`
- Source: `WIN11-CLIENT01`
- Source IP: `10.0.0.60`
- Protocol: Kerberos

This baseline was used to distinguish expected authentication from suspicious activity.

### Suspicious successful authentication

A Windows 4624 event showed:

- User: `CORP\soc.testuser`
- Source host: `KALI`
- Source IP: `10.0.0.80`
- Logon Type: `3`
- Authentication Package: `NTLM`
- NTLM package: `NTLM V2`

Wazuh described this event as a possible RDP / pass-the-hash condition. The raw Windows telemetry did **not** support that conclusion. Logon Type 3 indicated a network logon, and the activity matched the controlled SMB authentication performed from Kali.

**Analyst lesson:** SIEM rule descriptions are leads, not proof. Raw event fields must be validated before making a conclusion.

### Failed authentication burst and lockout

The controlled attack generated three failed network logons followed by an account lockout:

```text
4625
4625
4625
4740
```

The lockout event identified:

- Target account: `soc.testuser`
- Caller computer: `KALI`

The domain lockout policy was:

- Threshold: 3 failed attempts
- Lockout duration: 15 minutes
- Observation window: 15 minutes

### Scope

Eight 4625 events from `10.0.0.80` were observed across the broader 24-hour lab period. All targeted only `soc.testuser`.

This supports **single-account targeted password guessing**, not password spraying.

### Remediation

The account password was reset. Verification showed:

- Account enabled: `True`
- Account locked out: `False`
- PasswordLastSet updated

The old password was tested once from Kali and failed.

Post-remediation authentication from the legitimate workstation succeeded using Kerberos.

## Incident Timeline

| Time | Event | Analyst Interpretation |
|---|---|---|
| Aug 17 ~17:30 | 4624 | Successful NTLMv2 network logon from KALI / 10.0.0.80 |
| Aug 17 17:55:47 | 4625 | Failed password attempt |
| Aug 17 17:56:29 | 4625 | Second failed password attempt |
| Aug 17 17:56:37 | 4625 | Third failed password attempt |
| Aug 17 17:56:37 | 4740 | `soc.testuser` locked out; caller computer KALI |
| Aug 18 16:03:43 | Remediation | Password reset completed |
| Aug 18 | Verification | Old password rejected from Kali |
| Aug 18 16:19:38 | 4624 | Legitimate Kerberos authentication from 10.0.0.60 |

## Wazuh Detection Results

### Failed logon

- Rule ID: `60122`
- Rule Level: `5`
- Description: `Logon Failure - Unknown user or bad password`

### Account lockout

- Rule ID: `60115`
- Rule Level: `9`
- Description: `User account locked out (multiple login errors)`

### Suspicious successful remote logon

- Rule ID: `92657`
- Rule Level: `6`
- Event: `4624`
- Raw telemetry confirmed NTLMv2 network logon, Logon Type 3

## SOC Analyst Conclusions

**Alert validity:** True Positive  
**Scenario:** Controlled malicious simulation  
**Source:** KALI / 10.0.0.80  
**Target:** CORP\soc.testuser  
**Impact:** Account lockout and confirmed suspicious successful authentication  
**Scope:** Single account  
**Confidence:** High

In a production environment this activity would warrant escalation because a successful authentication from an unexpected system was observed before repeated failures and lockout.

## Analyst Skills Practiced

- Windows authentication event analysis
- Active Directory account-lockout investigation
- Wazuh alert triage
- Kerberos vs NTLM interpretation
- Logon Type analysis
- Event correlation using Logon ID and Logon GUID
- Source-IP and workstation attribution
- Baseline vs anomalous behavior comparison
- Detection validation
- Incident timeline construction
- Containment and recovery verification
- SIEM rule validation against raw telemetry

## Evidence

See the [`screenshots`](screenshots/) folder for selected annotated evidence.

Key screenshot:

- `03-wazuh-three-failures-account-lockout-annotated.png`

This shows the three failed logons followed by the account lockout in Wazuh.

## Queries

Reusable Wazuh and PowerShell queries are available in the [`queries`](queries/) directory.

## Incident Report

See:

[`reports/final-incident-report.md`](reports/final-incident-report.md)

## Safety / Scope

All activity was performed in an isolated home lab against systems and accounts owned and controlled by the lab operator. No third-party systems were targeted.

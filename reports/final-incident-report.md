# Final Incident Report

## Incident Title

Repeated Authentication Failures, Suspicious Successful Logon, and Account Lockout

## Executive Summary

A controlled authentication attack was simulated against the Active Directory account `CORP\soc.testuser`.

The investigation identified a successful NTLMv2 network authentication from the controlled attacker host KALI (`10.0.0.80`), followed later by repeated failed authentication attempts against the same account. Three failed attempts within the configured lockout policy triggered Windows Event 4740 and locked the account.

Wazuh detected the failed logons as level 5 alerts and raised the account lockout as a level 9 alert.

The user password was reset, the previous password was verified to no longer work from KALI, and successful Kerberos authentication was later confirmed from the expected workstation (`10.0.0.60`).

## Classification

- **Alert Validity:** True Positive
- **Activity Type:** Controlled malicious simulation
- **Attack Pattern:** Single-account targeted password guessing
- **Target Account:** `CORP\soc.testuser`
- **Suspicious Source:** `KALI / 10.0.0.80`
- **Impact:** Account lockout
- **Successful Suspicious Authentication:** Yes
- **Confidence:** High

## Environment

- Domain: `corp.local`
- DC01: `10.0.0.50`
- WIN11-CLIENT01: `10.0.0.60`
- WAZUH01: `10.0.0.70`
- KALI01: `10.0.0.80`

## Detection Summary

### Suspicious successful authentication

Windows Event 4624 recorded a successful network logon for `soc.testuser` from:

- Workstation: `KALI`
- Source IP: `10.0.0.80`
- Logon Type: `3`
- Authentication Package: `NTLM`
- Package: `NTLM V2`

Wazuh rule 92657 generated a level 6 alert. The rule wording referenced possible RDP / pass-the-hash activity. Raw telemetry showed Logon Type 3 and matched the SMB authentication used in the lab. No evidence supported RDP or demonstrated pass-the-hash activity.

### Failed authentication sequence

Three Windows Event 4625 failures occurred within the configured lockout threshold.

Observed fields included:

- Target user: `soc.testuser`
- Source IP: `10.0.0.80`
- Workstation: `KALI`
- Logon Type: `3`
- Authentication Package: `NTLM`
- Logon Process: `NtLmSsp`
- Status: `0xC000006D`
- SubStatus: `0xC000006A`

Wazuh rule 60122 generated level 5 alerts.

### Account lockout

Windows Event 4740 showed:

- Account: `soc.testuser`
- Caller Computer Name: `KALI`

Wazuh rule 60115 raised the lockout event to level 9.

## Scope Analysis

A Wazuh search for Event 4625 from `10.0.0.80` returned eight hits over the broader 24-hour lab window.

All eight targeted `soc.testuser`.

No additional usernames were identified.

**Conclusion:** The activity was targeted password guessing against one account rather than password spraying across multiple accounts.

## Timeline

| Time | Event | Detail |
|---|---|---|
| Aug 17 ~17:30 | 4624 | Successful NTLMv2 network authentication from KALI |
| Aug 17 17:55:47 | 4625 | Failed password attempt |
| Aug 17 17:56:29 | 4625 | Second failed password attempt |
| Aug 17 17:56:37 | 4625 | Third failed password attempt |
| Aug 17 17:56:37 | 4740 | Account lockout; caller computer KALI |
| Aug 18 16:03:43 | Response | Password reset |
| Aug 18 | Verification | Old password rejected from KALI |
| Aug 18 16:19:38 | 4624 | Successful Kerberos authentication from legitimate workstation |

## Containment and Recovery

1. Verified the account was enabled and no longer locked.
2. Reset the password for `soc.testuser`.
3. Verified `PasswordLastSet` updated.
4. Tested the previous password once from KALI.
5. Confirmed the previous password was rejected.
6. Authenticated from the legitimate workstation using the new password.
7. Confirmed successful Kerberos Event 4624 from `10.0.0.60`.

## Analyst Assessment

The strongest indicators were not any single event alone, but the combined pattern:

- unexpected source system,
- successful authentication,
- repeated failures,
- same account,
- short time window,
- and account lockout.

The incident was treated as a possible credential compromise because a successful authentication from the unexpected host was observed.

## Lessons Learned

- A single 4625 is not enough to establish brute-force behavior.
- Multiple related authentication events must be correlated by user, source, protocol, time, and outcome.
- SIEM alert descriptions should be validated against raw Windows telemetry.
- Logon Type 3 indicates network authentication and should not be labeled RDP without supporting evidence.
- NTLM authentication does not by itself prove pass-the-hash.
- Absence of an event does not prove absence of activity when the required audit policy was not enabled.
- Remediation must be verified, not merely performed.

## Final Disposition

**Closed — Controlled Lab Exercise**

Detection, investigation, containment, password reset, and recovery verification were completed successfully.

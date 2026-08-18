# Authentication Attack Detection Plan

## Investigation Questions

1. Which account was targeted?
2. Which computer generated the authentication attempts?
3. What was the source IP address?
4. When did the activity begin?
5. How many authentication failures occurred?
6. Did the account become locked?
7. Was there eventually a successful authentication?
8. Were privileged accounts involved?
9. What endpoint activity occurred around the same time?
10. Was the activity malicious or expected?
11. What containment actions are required?

## Primary Windows Events

4624 - Successful logon

4625 - Failed logon

4740 - User account locked out

4768 - Kerberos authentication ticket requested

4769 - Kerberos service ticket requested

4771 - Kerberos pre-authentication failed

4776 - Domain Controller attempted credential validation

## Sysmon Correlation

Event ID 1 - Process Creation

Event ID 3 - Network Connection

Event ID 11 - File Creation

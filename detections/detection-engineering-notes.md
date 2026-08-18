# Detection Engineering Notes

## Baseline Wazuh Behavior

- Single failed logon (4625) triggered rule 60122 at level 5.
- Account lockout (4740) triggered rule 60115 at level 9.
- Successful NTLM network logon triggered rule 92657 at level 6.

## Analyst Validation

Rule 92657 included language about possible RDP / pass-the-hash behavior.

Raw telemetry showed:

- Logon Type 3
- NTLM
- NTLM V2
- Source KALI / 10.0.0.80

The observed activity matched the controlled SMB session. The rule metadata was therefore treated as enrichment, not proof.

## Detection Improvement Ideas

### Repeated failures against one account

Raise severity when:

- same source IP,
- same target username,
- multiple 4625 events,
- within a short time window.

### Password spraying

Raise a different alert when:

- same source IP,
- multiple distinct usernames,
- repeated 4625 events,
- within a short time window.

### Suspicious success after failures

Increase priority when:

- 4625 failures from a source are followed by 4624 success,
- especially for the same user and same source IP.

### Lockout correlation

Correlate:

```text
4625 × N
→ 4740
```

for the same username and source context.

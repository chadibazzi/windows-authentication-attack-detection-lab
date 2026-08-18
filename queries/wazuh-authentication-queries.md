# Wazuh Authentication Queries

## Failed logons from KALI

```text
agent.name: "DC01"
AND data.win.system.eventID: 4625
AND data.win.eventdata.ipAddress: "10.0.0.80"
```

## Failed logons and account lockout for soc.testuser

```text
agent.name: "DC01"
AND data.win.eventdata.targetUserName: "soc.testuser"
AND data.win.system.eventID: (4625 OR 4740)
```

## Successful logons from KALI

```text
agent.name: "DC01"
AND data.win.system.eventID: 4624
AND data.win.eventdata.ipAddress: "10.0.0.80"
AND data.win.eventdata.targetUserName: "soc.testuser"
```

## Normal successful authentication from expected workstation

```text
agent.name: "DC01"
AND data.win.system.eventID: 4624
AND data.win.eventdata.ipAddress: "10.0.0.60"
AND data.win.eventdata.targetUserName: "soc.testuser"
```

## Kerberos service tickets for soc.testuser

```text
agent.name: "DC01"
AND data.win.system.eventID: 4769
AND data.win.eventdata.targetUserName: "soc.testuser"
```

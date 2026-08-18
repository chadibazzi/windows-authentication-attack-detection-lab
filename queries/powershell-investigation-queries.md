# PowerShell Investigation Queries

## Search recent failed logons and NTLM credential validation

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625,4776
    StartTime=(Get-Date).AddMinutes(-15)
} | Where-Object {
    $_.Message -match 'soc\.testuser'
} | Select-Object TimeCreated,Id,Message |
Format-List
```

## Search account lockout

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4740
    StartTime=(Get-Date).AddMinutes(-10)
} | Where-Object {
    $_.Message -match 'soc\.testuser'
} | Select-Object TimeCreated,Id,Message |
Format-List
```

## Correlate a session by Logon ID

```powershell
$xpath = "*[System[(EventID=4624 or EventID=4634)] and EventData[Data[@Name='TargetLogonId']='0x6a8940']]"

Get-WinEvent -LogName Security -FilterXPath $xpath |
Select-Object TimeCreated,Id,Message |
Format-List
```

## Check domain lockout policy

```powershell
Get-ADDefaultDomainPasswordPolicy |
Select-Object LockoutThreshold,LockoutDuration,LockoutObservationWindow
```

## Check affected account state

```powershell
Get-ADUser soc.testuser -Properties LockedOut,Enabled,PasswordLastSet |
Select-Object SamAccountName,Enabled,LockedOut,PasswordLastSet
```

## Search recent successful authentication

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4624
    StartTime=(Get-Date).AddMinutes(-10)
} | Where-Object {
    $_.Message -match 'soc\.testuser'
} | Select-Object -First 5 TimeCreated,Id,Message |
Format-List
```

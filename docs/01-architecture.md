# Lab Architecture

## Systems

### DC01
Role: Active Directory Domain Controller
IP: 10.0.0.50
Domain: corp.local

### WIN11-CLIENT01
Role: Domain-joined employee workstation
IP: 10.0.0.60

### WAZUH01
Role: Wazuh SIEM / security monitoring
IP: 10.0.0.70

### Kali Linux
Role: Authorized attack-simulation workstation
IP: To be assigned

## Data Flow

Attack Simulation
        |
        v
Windows Endpoint / Domain Controller
        |
        v
Windows Security Logs + Sysmon
        |
        v
Wazuh Agent
        |
        v
Wazuh Manager
        |
        v
SOC Alert Investigation
        |
        v
Incident Report

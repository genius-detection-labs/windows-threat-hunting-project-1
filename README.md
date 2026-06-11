# Windows Threat Hunting Lab – Project 1

## Overview

This project demonstrates hands-on Windows threat hunting and detection engineering using Event Viewer, Sysmon, Sigma rules, and MITRE ATT&CK mapping.

The lab simulates attacker techniques and documents the investigation process from evidence collection to detection creation.

---

## Objectives

- Analyze Windows event logs
- Investigate Sysmon telemetry
- Detect persistence mechanisms
- Create Sigma detection rules
- Build attack timelines
- Document investigation findings

---

## Tools Used

- Windows Event Viewer
- Sysmon
- Command Prompt
- Sigma Rules
- MITRE ATT&CK Framework

---

## Activities Completed

### Activity 1

Windows Event Log Exploration

### Activity 2

User Activity Investigation

### Activity 3

Sysmon Process Monitoring

### Activity 4

Firewall Modification Detection

Technique:

T1562.004 – Disable or Modify Firewall

Evidence:

```cmd
netsh advfirewall set allprofiles state off
```

### Activity 5

Windows Service Persistence Detection

Technique:

T1543.003 – Create or Modify System Process: Windows Service

Evidence:

```cmd
sc create UpdateService binPath= "C:\Windows\System32\cmd.exe"
```

---

## Skills Demonstrated

- Threat Hunting
- Log Analysis
- Incident Investigation
- Detection Engineering
- MITRE ATT&CK Mapping
- Windows Security Monitoring
- SOC Analyst Methodology

---

## Project Structure

```text
Project-1-Windows-Threat-Hunting-Lab/

├── README.md
├── investigation-notes/
├── timelines/
├── sigma-rules/
├── logs/
├── screenshots/
└── mitre-mapping/
```

---

## MITRE ATT&CK Coverage

| Technique | Description |
|------------|-------------|
| T1562.004 | Disable or Modify Firewall |
| T1543.003 | Windows Service Persistence |

---

## Key Outcome

This project demonstrates the ability to detect and investigate common attacker techniques using Windows-native logging and Sysmon telemetry.

The project also showcases documentation, reporting, and detection engineering skills relevant to SOC Analyst and Cybersecurity Analyst roles.
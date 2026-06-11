# Activity 5 – Windows Service Persistence Investigation

## Objective

Simulate and investigate Windows service-based persistence using Sysmon and Event Viewer.

---

## Scenario

An attacker creates a malicious service that executes the Windows command shell.

Service Name:

UpdateService

Binary Path:

C:\Windows\System32\cmd.exe

---

## Commands Executed

### Create Service

sc create UpdateService binPath= "C:\Windows\System32\cmd.exe"

Result:

[SC] CreateService SUCCESS

---

### Query Service

sc query UpdateService

---

### Inspect Service Configuration

sc qc UpdateService

---

### Remove Service

sc delete UpdateService

Result:

[SC] DeleteService SUCCESS

---

## Evidence Collected

### Sysmon Event ID

Event ID: 1

### Process

C:\Windows\System32\sc.exe

### Parent Process

C:\Windows\System32\cmd.exe

### Command Line

sc create UpdateService binPath= "C:\Windows\System32\cmd.exe"

### User

DESKTOP-BIILCQU\genius

---

## Analysis

The service was created successfully and configured to execute cmd.exe.

This behavior may indicate persistence because attackers commonly create services that launch shells, scripts, or malware after reboot.

---

## MITRE ATT&CK Mapping

Technique:
T1543.003

Name:
Create or Modify System Process: Windows Service

Tactic:
Persistence

---

## Conclusion

Sysmon successfully recorded service creation activity.

The investigation demonstrated how service-based persistence can be identified through process creation logs and command-line analysis.
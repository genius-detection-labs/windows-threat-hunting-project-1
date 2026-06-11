# Activity 3 Log Evidence

## Log Source

Microsoft-Windows-Sysmon/Operational

---

## Event ID

1

---

## Event Name

Process Creation

---

## Command Executed

schtasks /create /sc minute /mo 5 /tn "Updater" /tr "powershell.exe"

---

## Process

C:\Windows\System32\schtasks.exe

---

## Parent Process

C:\Windows\System32\cmd.exe

---

## User

DESKTOP-BIILCQU\genius

---

## Observation

A scheduled task named "Updater" was created.

The task is configured to launch PowerShell every 5 minutes.

Attackers frequently use scheduled tasks to achieve persistence and repeatedly execute payloads.

---

## MITRE ATT&CK

Technique:
T1053.005

Name:
Scheduled Task

Tactic:
Persistence
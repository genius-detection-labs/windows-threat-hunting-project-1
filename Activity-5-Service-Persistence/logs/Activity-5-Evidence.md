# Activity 5 Log Evidence

## Log Source

Microsoft-Windows-Sysmon/Operational

---

## Event Information

Event ID: 1

Task Category:
Process Create

Level:
Information

---

## Process Details

Image:

C:\Windows\System32\sc.exe

Parent Image:

C:\Windows\System32\cmd.exe

---

## Command Line

sc create UpdateService binPath= "C:\Windows\System32\cmd.exe"

---

## User

DESKTOP-BIILCQU\genius

---

## Observed Behavior

Service creation utility (sc.exe) launched and created a service configured to execute cmd.exe.

This activity may indicate persistence or attacker-controlled service installation.
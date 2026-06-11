# Scheduled Task Investigation

## Alert Summary

A scheduled task named "updater" was created on the system.

---

## Evidence

Event Source:
Sysmon

Event ID:
1

Image:
C:\Windows\System32\schtasks.exe

User:
DESKTOP-BI1LCQU\genius

Task Name:
updater

Action:
Launch powershell.exe every 5 minutes

---

## Analysis

The scheduled task was created using schtasks.exe.

Scheduled tasks are frequently abused by attackers to maintain persistence on a compromised host.

The task launches PowerShell repeatedly and could be used to execute malicious scripts.

---

## Conclusion

Persistence activity observed.

Further investigation recommended.
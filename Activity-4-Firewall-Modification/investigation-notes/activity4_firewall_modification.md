# Activity 4 – Firewall Modification Detection

## Objective
Detect firewall configuration changes using Windows commands and Sysmon logging.

## Commands Executed

netsh advfirewall show allprofiles

netsh advfirewall set allprofiles state off

netsh advfirewall show allprofiles

## Evidence Collected

### Command Line Evidence
Firewall state changed from ON to OFF.

### Sysmon Evidence
Event ID: 1

Image:
C:\Windows\System32\netsh.exe

Command Line:
netsh advfirewall show allprofiles

Parent Process:
C:\Windows\System32\cmd.exe

User:
genius

## Analysis

The netsh utility was used to inspect firewall configuration.

The firewall was subsequently disabled.

Attackers commonly disable host firewalls to evade detection and permit unauthorized network communications.

## MITRE ATT&CK

T1562.004 – Impair Defenses: Disable or Modify System Firewall

## Conclusion

Successfully detected firewall-related activity through Sysmon process creation events.
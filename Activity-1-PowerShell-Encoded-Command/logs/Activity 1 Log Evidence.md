# Activity 1 Log Evidence

## Log Source

Microsoft-Windows-Sysmon/Operational

## Event ID

1

## Event Name

Process Creation

## Process

powershell.exe

## Command Line

powershell -EncodedCommand VwByAGkAdABlAC0ASABvAHMAdAAgACIASABlAGwAbABvACAAUwBPAEMAIABMAGEAYgAiAA==

## Parent Process

cmd.exe

## Observation

PowerShell was executed using the EncodedCommand parameter.

Encoded PowerShell commands are commonly used by attackers to hide command execution from users and defenders.

## MITRE ATT&CK

T1059.001

PowerShell

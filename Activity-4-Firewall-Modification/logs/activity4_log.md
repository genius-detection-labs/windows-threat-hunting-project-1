Activity 4 - Firewall Modification Detection

Commands:

netsh advfirewall show allprofiles

netsh advfirewall set allprofiles state off

netsh advfirewall show allprofiles

Observed:

Firewall state changed from ON to OFF.

Sysmon Event ID 1 captured netsh.exe execution.

Parent Process:
cmd.exe

User:
genius
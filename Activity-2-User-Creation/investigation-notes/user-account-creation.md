# User Account Creation Investigation

## Event Information

Event ID: 1

Timestamp:
2026-06-03 12:12:57

## Process

net1.exe

## User

genius

## Command Line

C:\Windows\system32\net1 user

## Analysis

A local user account named "attacker" was created using the Windows net user command.

The activity was successfully completed and verified through system account enumeration.

User account creation can be legitimate administrative activity, but attackers frequently create local accounts to maintain persistence and regain access after compromise.

## Risk

Medium

## MITRE ATT&CK

T1098 - Account Manipulation

## Recommendation

Review newly created local accounts and verify authorization.
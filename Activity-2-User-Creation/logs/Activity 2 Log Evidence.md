# Activity 2 Log Evidence

## Log Source

Windows Security Log

---

## Activity

Local User Account Creation

---

## Command Executed

net user labuser Password123! /add

---

## Event IDs of Interest

### Event ID 4720

A user account was created.

---

### Event ID 4722

A user account was enabled.

---

## Account Name

labuser

---

## User Performing Action

genius

---

## Observation

A new local user account was created on the system.

User account creation is commonly monitored because attackers may create accounts to maintain access to compromised systems.

---

## MITRE ATT&CK

Technique:
T1136.001

Name:
Create Account: Local Account

Tactic:
Persistence
# Activity 5 Timeline

| Time | Event |
|--------|--------|
| 20:41 | Service creation command executed |
| 20:41 | Sysmon Event ID 1 generated |
| 20:42 | Service status verified |
| 20:43 | Service configuration reviewed |
| 20:53 | Service removed |

---

## Attack Flow

User Execution
↓
sc.exe create UpdateService
↓
Windows Service Created
↓
Persistence Established
↓
Sysmon Event Generated
↓
Investigation Conducted
↓
Service Deleted
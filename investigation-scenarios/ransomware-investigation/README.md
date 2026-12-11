# Scenario — Possible Ransomware Behavior

**Scenario ID:** LAB-RW-001  
**Difficulty:** Advanced

## Scenario brief
Endpoint monitoring reports a rapid increase in file modifications and a security service state change on a file server. The analyst must determine whether this is ransomware, a legitimate backup/maintenance process or another destructive event.

## Analyst tasks
- Validate raw process/file telemetry and identify the process responsible.
- Determine whether file extensions changed or ransom-note artifacts appeared.
- Scope other servers, shares, endpoints and backup infrastructure.
- Correlate privileged logons, remote service activity and security-control changes.
- Escalate immediately if active encryption or destructive behavior is credible.
- Document containment options and business impact before action.

## Safety requirements
Do not reboot, power off, wipe, reimage or run cleanup tools unless incident command directs it. Protect backups and preserve evidence. Do not test destructive behavior on production systems.

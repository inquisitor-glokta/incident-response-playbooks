# Hunt Hypothesis — Unauthorized Endpoint Persistence

**Hypothesis:** An attacker or unwanted application may establish persistence through services, scheduled tasks, autoruns or startup locations.

## Required telemetry
Sysmon (where configured), Windows System/Security logs, EDR, registry/file integrity monitoring and software inventory.

## Hunt pivots
- New or modified services.
- New scheduled tasks or unusual task actions.
- Startup folder and Run-key changes.
- New binaries in user-writable paths.
- Persistence creation shortly after suspicious script or Office execution.

## Validation
Check publisher/signature, software deployment records, parent process, user context, file hash and prevalence. Distinguish legitimate installers and management agents.

## Escalate when
Persistence is linked to suspicious execution, privilege escalation, defense evasion or command-and-control.

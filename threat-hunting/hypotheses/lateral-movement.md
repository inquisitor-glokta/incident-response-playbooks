# Hunt Hypothesis — Lateral Movement Between Internal Systems

**Hypothesis:** A compromised identity or endpoint may be used to access additional systems outside its normal administrative pattern.

## Required telemetry
Windows Security logons, remote service/process telemetry, VPN, firewall and endpoint detection data.

## Hunt pivots
- New source-to-destination administrative access pairs.
- Remote interactive or network logons outside normal patterns.
- Service creation or remote task execution after unusual authentication.
- One source authenticating to many hosts in a short period.
- Privileged account activity from a standard workstation.

## Validation
Account for legitimate IT administration, patching, vulnerability scanning, software deployment and jump servers. Confirm actor, change ticket, target role and process evidence.

## Escalate when
Unexpected privileged access, remote execution, multiple affected hosts or credential compromise is supported.

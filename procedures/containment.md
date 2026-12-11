# Containment Procedure

## Objective
Limit ongoing harm while preserving evidence and business continuity.

## Before action
- Confirm incident authority and required approvals.
- Identify asset owner, business impact, dependencies and recovery implications.
- Preserve relevant evidence where feasible.
- Record proposed action, expected effect, rollback plan and approver.

## Common containment options
- Endpoint network isolation through approved EDR.
- Disable or restrict a compromised identity.
- Revoke active sessions/tokens.
- Block validated indicators at email, DNS, proxy or network controls.
- Quarantine malicious messages.
- Restrict a vulnerable service or remote access path.

## Verification
After action, confirm the control took effect using authoritative telemetry. Record timestamp, operator, approval, target, result and any side effects.

## Cautions
Do not perform broad network blocks, mass account disablement, server shutdown or destructive remediation without incident-lead approval. For ransomware, follow the dedicated playbook and do not reboot or power off affected systems unless directed.

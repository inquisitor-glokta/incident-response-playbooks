# IR-RW-001 — Ransomware Incident Response

## 1. Purpose
Coordinate urgent response to suspected file encryption, destructive activity or ransomware deployment.

## 2. Priority
Treat credible ransomware activity as a high-priority incident. Notify the incident lead and relevant technical/business stakeholders immediately.

## 3. Immediate actions
1. Record detection time, affected host, user, business service and observed impact.
2. Preserve alert evidence, ransom note metadata, file names/extensions and available process/network telemetry.
3. Identify signs of active encryption, share access, backup targeting or propagation.
4. Request incident-lead authorization for network isolation or other containment.
5. Protect backup infrastructure and recovery credentials through approved procedures.
6. Establish a secure communications channel and maintain an incident timeline.

## 4. Critical cautions
- Do not reboot, power off, wipe, reimage or run cleanup tools unless explicitly directed by the incident lead.
- Do not delete ransom notes or encrypted samples.
- Do not connect suspected systems to clean networks or backups without approval.
- Do not negotiate, pay or contact threat actors independently.
- Do not assume that restoring backups is safe until the intrusion path and persistence have been assessed.

## 5. L2 investigation and scoping
- Identify the earliest known suspicious activity and likely initial access.
- Determine affected endpoints, servers, file shares, hypervisors and backup systems.
- Review privileged logons, remote services, administrative shares and lateral movement.
- Identify security control tampering, backup deletion and exfiltration indicators.
- Preserve volatile and forensic evidence where authorized and supported.
- Determine whether data theft may have occurred in addition to encryption.

## 6. Containment and recovery
- Coordinate network isolation, account restrictions and service shutdown decisions with incident command.
- Protect unaffected backup copies and recovery environments.
- Eradicate persistence only after evidence preservation and incident-lead approval.
- Restore from known-good backups following validation of the environment and credentials.
- Monitor restored assets for recurrence and suspicious authentication.

## 7. Escalation
Always escalate to incident command, infrastructure leadership, legal/privacy and business continuity contacts according to the organization's response plan.

## 8. Closure
Require documented scope, root-cause assessment, recovery validation, data exposure assessment, communications record and lessons learned.

## 9. ATT&CK references
Potential mappings include T1486 Data Encrypted for Impact, T1490 Inhibit System Recovery, T1562 Impair Defenses and relevant initial-access or lateral-movement techniques where evidenced.

# Escalation Matrix

| Condition | Minimum route | Timing |
|---|---|---|
| Suspected active ransomware/destructive activity | Incident lead, L2/IR, infrastructure, business continuity | Immediate |
| Privileged/domain/tenant administrator compromise | L2/IR, identity team, incident lead | Immediate |
| Confirmed malware execution on critical server | L2/IR, server owner, endpoint team | Urgent |
| Possible data exposure or regulated data | Incident lead, legal/privacy per policy | Immediate |
| Payment diversion or BEC | Incident lead, finance/fraud contact, email/identity teams | Immediate |
| Multiple affected users/assets | L2/IR and relevant service owners | Urgent |
| Suspicious activity with incomplete evidence | L2 queue with findings and open questions | Per SLA |
| Benign/expected activity | Close or detection-tuning backlog | Routine |

## Handover minimum
- Case ID and severity/confidence.
- One-paragraph summary.
- Affected identities/assets and business impact.
- Timeline and strongest evidence references.
- Queries/search scope and data sources.
- Actions taken, approvals and verification.
- Unresolved questions and recommended next steps.

Follow the organization's contact tree and on-call policy. This matrix is generic and does not replace formal notification requirements.

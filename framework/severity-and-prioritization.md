# Severity and Prioritization Model

Severity should reflect business impact and urgency, not only the SIEM vendor's alert score.

| Level | Example criteria | Target handling |
|---|---|---|
| Critical | Active ransomware/destructive activity; domain/tenant control suspected; major service impact; confirmed broad compromise | Immediate incident-command escalation |
| High | Privileged account compromise; confirmed malware execution on critical asset; multiple users/assets; suspected data exfiltration | Urgent L2/IR escalation |
| Medium | Credible suspicious activity on limited scope; user account or workstation potentially compromised; evidence incomplete | Prompt investigation and defined follow-up |
| Low | Low-impact anomaly with weak evidence and no corroboration | Routine triage, monitor or close with rationale |
| Informational | Expected policy event, benign detection or security telemetry | Record/tune as appropriate |

## Confidence
- **High:** Multiple independent sources support the conclusion.
- **Medium:** One reliable source plus meaningful contextual support.
- **Low:** Single ambiguous event, incomplete context or uncertain parsing.

## Priority factors
- Asset criticality and business service.
- Identity privilege and blast radius.
- Active vs historical behavior.
- Confirmed execution or impact.
- Data sensitivity and regulatory implications.
- Scope and spread.
- Availability of containment and recovery options.

A low-confidence alert involving a critical asset may still require urgent validation. Severity and confidence are separate fields.

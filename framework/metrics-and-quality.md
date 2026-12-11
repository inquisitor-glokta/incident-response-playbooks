# SOC Metrics and Quality Assurance

Metrics should improve service and investigation quality, not encourage analysts to close cases prematurely.

## Operational metrics
- Mean time to acknowledge (MTTA).
- Mean time to triage (MTTT).
- Mean time to contain (MTTC), interpreted by incident type and approval dependencies.
- Alert volume and case volume by category/severity.
- Escalation rate and escalation timeliness.
- Reopen rate and recurrence.
- Detection true-positive/false-positive trends.
- Telemetry coverage and ingestion health.

## Investigation quality measures
- Required case fields complete.
- Evidence references reproducible.
- Timeline normalized and source-attributed.
- Observed facts separated from inference.
- Scope and telemetry gaps stated.
- Severity/confidence rationale recorded.
- Containment actions approved and verified.
- Closure includes residual risk and follow-up owners.

## Quality review
Sample closed cases periodically. Review whether conclusions are evidence-supported, searches were bounded and documented, escalation was timely, and detection tuning avoids suppressing legitimate activity.

Do not compare analysts solely by speed or raw closure count. Case complexity, data availability and business dependencies materially affect response time.

# Incident Triage Procedure

## Objective
Determine whether an alert or report requires incident handling, identify immediate risk and route the case to the correct owner.

## Workflow
1. **Acknowledge:** Record alert ID, source, creation time, analyst and SLA target.
2. **Validate:** Check detection logic, raw event, asset/user context and known maintenance or change activity.
3. **Classify:** Select incident category and preliminary severity. Do not equate a vendor severity score with business impact.
4. **Scope:** Identify affected users, hosts, identities, services and time range.
5. **Correlate:** Search relevant identity, endpoint, email, DNS, proxy and network telemetry.
6. **Preserve:** Save original alert/event references and export evidence using approved methods.
7. **Decide:** Close as benign/false positive with rationale, keep under monitoring, or escalate as suspected/confirmed incident.
8. **Communicate:** Notify the next owner with a concise summary, evidence, open questions and requested action.

## Minimum case record
- Case ID and detection ID
- Detection/source and raw event reference
- First/last observed timestamps and timezone
- Affected user, asset and business service
- Observed behavior and validation performed
- Scope searched and data-source coverage
- Severity, confidence and rationale
- Actions taken, approvals and pending work
- Analyst and handover timestamp

## Analyst discipline
Use factual language. Distinguish *observed*, *inferred* and *not yet determined*. A lack of telemetry is not proof that activity did not occur.

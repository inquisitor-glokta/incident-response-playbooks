# End-to-End Investigation Lifecycle

## Phase 1 — Intake
**Goal:** Establish a traceable case.
- Capture alert/report ID, source, timestamp, affected entity and initial severity.
- Assign an analyst and response target.
- Preserve the original alert and raw event reference.

**Output:** Case opened with minimum required metadata.

## Phase 2 — Validate
**Goal:** Determine whether the alert reflects expected or suspicious behavior.
- Inspect raw telemetry and detection logic.
- Confirm data source health and parsing.
- Check maintenance, change tickets, known scanners and approved automation.
- Record observed facts and assumptions separately.

**Output:** Validation result and confidence.

## Phase 3 — Scope
**Goal:** Identify potentially affected entities.
- Search related users, hosts, IPs, hashes, domains, message IDs and process identifiers.
- Establish first/last observed times.
- Check criticality, privilege and business service dependencies.
- Document telemetry gaps and search boundaries.

**Output:** Initial scope statement.

## Phase 4 — Investigate
**Goal:** Build an evidence-supported activity narrative.
- Construct a normalized timeline.
- Correlate independent data sources.
- Identify initial access, execution, persistence, privilege, lateral movement and impact where evidence exists.
- Test benign explanations.
- Map ATT&CK only when behavior is supported.

**Output:** Findings, confidence and unresolved questions.

## Phase 5 — Contain
**Goal:** Limit harm through authorized, proportionate action.
- Recommend options and business impact.
- Obtain required approval.
- Preserve evidence where feasible.
- Execute through the responsible technical team.
- Verify the control took effect.

**Output:** Action log and containment status.

## Phase 6 — Eradicate and recover
**Goal:** Remove attacker access and restore trusted operations.
- Follow incident-lead recovery plan.
- Address root cause and persistence.
- Restore from validated sources.
- Validate endpoint protection, logging, access controls and business function.
- Monitor for recurrence.

**Output:** Recovery validation and residual risk.

## Phase 7 — Close and improve
**Goal:** Complete the record and reduce recurrence.
- Summarize impact, scope, actions, evidence and uncertainty.
- Record lessons learned and detection/control gaps.
- Assign owners and due dates.
- Obtain closure approval.

**Output:** Closed case and improvement backlog.

## Evidence language
Use:
- **Observed:** directly present in telemetry or acquired evidence.
- **Corroborated:** supported by independent sources.
- **Inferred:** a reasoned interpretation, not directly observed.
- **Not established:** evidence is insufficient.

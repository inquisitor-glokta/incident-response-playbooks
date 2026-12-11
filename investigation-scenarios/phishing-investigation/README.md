# Scenario — Phishing Followed by Suspicious Execution

**Scenario ID:** LAB-PH-001  
**Difficulty:** Intermediate  
**Data:** `sample-logs/sysmon/sysmon-events.jsonl` and `sample-logs/authentication/auth-events.csv`

## Scenario brief
A user reports opening a document received by email. The endpoint telemetry shows an Office process spawning PowerShell, followed by an outbound connection and a file written to a temporary directory. The destination uses a documentation-only IP range and is not a real indicator.

## Analyst tasks
1. Build a timeline from the available events.
2. Identify the parent-child process relationship.
3. Explain why the sequence is suspicious but not conclusive by itself.
4. Identify missing evidence needed to confirm execution impact.
5. Recommend proportionate containment and escalation steps.
6. Complete an incident report using the template.

## Expected reasoning
- Office spawning PowerShell is a suspicious execution pattern requiring validation.
- A network connection and file write add context but do not establish payload behavior or compromise.
- Obtain original email/header, file hash, signer, full command line, EDR telemetry, DNS/proxy records and user interaction details.
- If execution is confirmed or the host is at risk, coordinate isolation under incident authority.

## Discussion points
- What telemetry would prove or disprove the suspected chain?
- How would you search for the same hash/domain/process pattern across endpoints?
- What are the limitations of the supplied synthetic sample?

# Wazuh Alert Investigation Workflow

## 1. Validate
- Read the complete alert, not only its description.
- Confirm rule ID, level, groups, agent identity and event timestamp.
- Inspect decoded fields and raw event if available.
- Determine whether the event is generated locally, by an agent or an integration.

## 2. Enrich
- Identify the asset owner, operating system, business role and criticality.
- Identify the user/account and privilege level.
- Search nearby alerts from the same agent and related indicators.
- Check agent status, last keepalive and log-source coverage.

## 3. Correlate
- Authentication: failures, successes, logon type, source and target.
- Endpoint: process creation, file changes, services and scheduled tasks.
- Network: DNS/proxy/firewall telemetry where integrated.
- Identity: group changes, password resets and account lifecycle events.

## 4. Decide
Classify as benign, suspicious, confirmed incident or inconclusive. Record why. A high rule level is a prioritization signal, not a final incident determination.

## 5. Escalate
Escalate when privileged identities, critical servers, persistence, lateral movement, data access, security-control tampering or multiple assets are implicated.

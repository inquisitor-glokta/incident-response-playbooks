# Contributing

Thank you for helping improve this SOC investigation resource.

## Contribution principles
- Use synthetic data only. Never submit real credentials, personal data, internal hostnames or confidential incident material.
- Explain the telemetry prerequisite for every detection.
- Include false-positive considerations and analyst validation steps.
- Identify the SIEM and expected field mappings. Avoid presenting vendor-specific syntax as universal.
- Map ATT&CK techniques only when the behavior is supported by the described evidence.
- Prefer safe, reversible recommendations. Clearly label actions requiring incident-lead approval.
- Include references for externally sourced technical claims.

## Detection contribution checklist
1. State the detection objective and threat behavior.
2. List required data sources and collection prerequisites.
3. Provide the query and identify fields that may need mapping.
4. Describe expected results and known blind spots.
5. Explain how an L1 analyst validates the alert.
6. Explain what additional evidence an L2 analyst should collect.
7. Define escalation conditions and response cautions.
8. Include a synthetic test event where practical.

## Pull requests
Use a descriptive title, summarize the change, list validation performed and identify any environment-specific assumptions. Do not claim a query was tested unless it was actually executed and the tested product/version is documented.

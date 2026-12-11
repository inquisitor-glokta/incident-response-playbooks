# Incident Response Playbooks & SOC Investigation Framework

**A practical, vendor-aware portfolio project for SOC Analyst L1/L2 operations.**

This repository brings together four development milestones in one coherent framework:

| Release | Milestone | Focus |
|---|---|---|
| v1.0 | Core Incident Response Playbooks | Standardized response procedures for common incidents |
| v1.1 | Advanced Detection & Investigation | SIEM detections, alert validation, investigation workflows |
| v1.2 | Threat Hunting & Correlation | Hypothesis-driven hunts, cross-source correlation, hunt reporting |
| v2.0 | Complete SOC Analyst Investigation Framework | End-to-end operating model, case management, decision points, metrics and reusable templates |

The material is designed to demonstrate practical SOC reasoning: validate an alert, establish scope, correlate evidence, assess impact, recommend proportionate containment, preserve evidence, communicate clearly and verify recovery.

## Repository map

```text
incident-response-playbooks/
├── README.md
├── VERSION_HISTORY.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
├── playbooks/                  # v1.0 incident response playbooks
├── procedures/                 # v1.0 shared response procedures
├── checklists/                 # v1.0 operational checklists
├── templates/                  # v1.0 case and evidence templates
├── detection/                  # v1.1 SIEM detection content
│   ├── splunk/
│   └── wazuh/
├── investigation-scenarios/    # v1.1 worked, simulated investigations
├── sample-logs/                # v1.1 synthetic, non-production data
│   ├── windows-security/
│   ├── sysmon/
│   └── authentication/
├── threat-hunting/              # v1.2 hunt hypotheses and queries
│   ├── hypotheses/
│   ├── queries/
│   └── reports/
├── framework/                   # v2.0 complete SOC investigation framework
│   ├── operating-model.md
│   ├── severity-and-prioritization.md
│   ├── escalation-matrix.md
│   ├── investigation-lifecycle.md
│   ├── decision-trees.md
│   └── metrics-and-quality.md
└── references/
```

## Quick start

1. Start with [`framework/investigation-lifecycle.md`](framework/investigation-lifecycle.md) for the end-to-end workflow.
2. Use [`procedures/incident-triage.md`](procedures/incident-triage.md) to validate and classify an alert.
3. Select the matching playbook under `playbooks/`.
4. Review relevant detections under `detection/`.
5. Use the scenarios and synthetic logs to practice investigations.
6. Record findings using the templates under `templates/`.
7. For proactive work, select a hypothesis under `threat-hunting/hypotheses/`.

## Supported data sources and tools

Examples are provided for:
- Splunk Search Processing Language (SPL)
- Wazuh alerts and rule concepts
- Windows Security auditing
- Sysmon telemetry
- Authentication and identity logs
- MITRE ATT&CK technique mapping

The repository is vendor-aware, not vendor-dependent. Adapt field names, indexes, sourcetypes, Wazuh decoder/rule IDs, audit policy and data retention to the target environment.

## Important implementation notes

- All included sample events are synthetic and intended for training.
- SIEM queries are starting points, not universal drop-in detections. Validate syntax and field mappings in your own lab before operational use.
- A detection is not proof of compromise. Validate context, baselines, asset criticality and corroborating telemetry.
- Containment, account disablement, host isolation, mailbox changes and evidence acquisition must follow organizational authorization and change-control requirements.
- During suspected ransomware or destructive activity, escalate immediately. Do not reboot, power off, wipe or reimage a system unless the incident lead explicitly directs it.
- Hashes help demonstrate that evidence has not changed since hashing; they do not independently prove authenticity, origin or completeness.
- Do not publish real personal data, internal IP plans, hostnames, credentials, customer information or confidential incident details.

## Portfolio use

This project is intended as a practical demonstration of SOC L1/L2 investigation methodology. It does not claim that every query has been validated against a specific production deployment or that the author has operated every listed technology at enterprise scale.

## Release milestones

See [`VERSION_HISTORY.md`](VERSION_HISTORY.md) for the scope of each milestone and suggested Git tags.

## References

The principal guidance and technical references are listed in [`references/frameworks-and-resources.md`](references/frameworks-and-resources.md).

## License

Documentation and original examples are released under the Creative Commons Attribution 4.0 International license. See [`LICENSE`](LICENSE).

---
*Maintained as a learning and professional portfolio project. Always follow your organization's policies, applicable law and incident-command authority.*

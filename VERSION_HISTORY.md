# Version History and Release Plan

This repository is one continuously maintained project. Each milestone adds capabilities to the same code and documentation base.

## v1.0 — Core Incident Response Playbooks

**Objective:** Establish repeatable response guidance for common enterprise incidents.

Included:
- Phishing, malware, ransomware, business email compromise and Active Directory account compromise playbooks.
- Shared triage, evidence preservation, containment and closure procedures.
- Initial triage, evidence collection and recovery checklists.
- Incident report, timeline and evidence register templates.

Suggested tag: `v1.0.0`

## v1.1 — Advanced Detection & Investigation

**Objective:** Connect incident response procedures to SIEM telemetry and analyst investigation steps.

Included:
- Splunk detection examples for phishing, malware, ransomware and account compromise.
- Wazuh investigation and custom-rule design examples.
- Detection metadata: purpose, prerequisites, query, expected result, false positives, triage and escalation.
- Worked simulated investigations and synthetic sample logs.

Suggested tag: `v1.1.0`

## v1.2 — Threat Hunting & Correlation

**Objective:** Move from alert-driven response to hypothesis-driven proactive investigation.

Included:
- Hunt hypotheses, required telemetry, query examples and validation steps.
- Cross-source correlation approaches for identity, endpoint, DNS and network activity.
- Hunt reporting and evidence recording.
- Explicit distinction between suspicious behavior, confirmed malicious activity and benign explanations.

Suggested tag: `v1.2.0`

## v2.0 — Complete SOC Analyst Investigation Framework

**Objective:** Integrate the previous releases into a complete L1/L2 operating framework.

Included:
- SOC operating model and analyst responsibilities.
- Severity and prioritization model.
- Escalation matrix and decision trees.
- End-to-end investigation lifecycle.
- Quality assurance, metrics, handover and closure standards.
- Reusable case-management and reporting templates.

Suggested tag: `v2.0.0`

## Git release commands

After reviewing and committing the repository, create tags in sequence if you want to preserve each milestone in Git history:

```bash
git tag -a v1.0.0 -m "Core Incident Response Playbooks"
git tag -a v1.1.0 -m "Advanced Detection and Investigation"
git tag -a v1.2.0 -m "Threat Hunting and Correlation"
git tag -a v2.0.0 -m "Complete SOC Analyst Investigation Framework"
git push origin --tags
```

If you are publishing the finished repository for the first time, it is also reasonable to publish the current state as `v2.0.0` and retain the milestone history in this document. Do not create historical tags unless the corresponding historical snapshots actually existed in Git.

# SOC Operating Model

## Purpose
Provide consistent responsibilities and handoffs for a tiered security operations function.

## SOC L1 — Monitoring and initial triage
- Monitor SIEM/EDR/email/security alerts.
- Validate alert context and inspect raw events.
- Enrich user, host, IP and asset details.
- Perform approved low-risk investigation pivots.
- Classify, document and escalate.
- Maintain accurate timelines and handover notes.

L1 should not independently perform high-impact containment unless explicitly authorized by policy and role.

## SOC L2 — Investigation and incident coordination
- Lead deeper technical investigation.
- Correlate identity, endpoint, network and application telemetry.
- Determine likely attack path, scope and impact.
- Recommend containment and eradication options.
- Coordinate with infrastructure, identity, network, application and business owners.
- Improve detections and document lessons learned.

## SOC L3 / Incident Response / Specialist
- Lead complex forensic analysis and major incident response.
- Handle advanced malware, threat actor and enterprise-wide investigations.
- Direct high-impact containment and recovery decisions through incident command.
- Coordinate specialist, legal, privacy and external response functions.

## Supporting teams
- IT/Infrastructure: endpoint/server operations, backup and restoration.
- Identity team: directory, authentication, MFA and access controls.
- Network team: firewall, VPN, DNS, proxy and segmentation.
- Email/Cloud team: mail flow, SaaS audit and application grants.
- Legal/Privacy/HR/Communications: obligations and stakeholder communication.
- Business owner: operational impact and recovery acceptance.

## RACI concept
The incident lead is accountable for incident strategy. Technical teams execute approved changes. SOC analysts provide evidence, analysis and recommendations. The organization's formal policy takes precedence over this generic model.

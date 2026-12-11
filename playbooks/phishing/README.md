# IR-PH-001 — Phishing Email Response

## 1. Purpose
Identify, validate, scope and respond to suspected phishing messages while preserving relevant email and endpoint evidence.

## 2. Trigger conditions
- User reports a suspicious email or attachment.
- Email security tooling generates a phishing or malicious-link alert.
- Threat intelligence identifies a malicious sender, URL, domain or file hash.

## 3. L1 initial triage
1. Record the reporter, recipient, received time, subject and message identifier.
2. Preserve the original message in the approved format (for example, `.eml` or `.msg`) and retain full headers.
3. Record sender, reply-to, return-path, sending infrastructure, URLs, attachment names and hashes where available.
4. Determine whether the recipient clicked a link, opened an attachment, entered credentials, approved MFA or replied.
5. Search for the same sender, subject, URL, attachment hash and campaign indicators across mailboxes.
6. Check whether the email gateway quarantined or delivered the message.
7. Assign severity using the framework severity model.

## 4. L2 investigation
- Review authentication activity for the recipient around the reported event.
- Correlate endpoint telemetry for browser, script interpreter, Office child process and downloaded-file activity.
- Review DNS, proxy and firewall telemetry for connections to the suspicious destination.
- Validate URL and file reputation using approved intelligence sources; do not open suspicious links on a production endpoint.
- Determine campaign scope and whether other users received or interacted with the message.
- Distinguish delivery, user interaction, credential submission and confirmed endpoint execution.

## 5. Containment and response
- Request approved message purge/quarantine for confirmed malicious messages.
- Block sender, URL, domain or file hash only after validation and according to change-control policy.
- If credentials may have been exposed, coordinate password reset, session/token revocation and MFA review.
- If a payload executed, transition to the malware playbook and preserve endpoint evidence.
- Notify affected users using an approved communication channel.

## 6. Escalate immediately when
- Credentials were submitted or MFA was approved unexpectedly.
- A payload executed or endpoint compromise is suspected.
- Privileged, finance, executive or service accounts are involved.
- Multiple users are affected or the campaign is ongoing.
- Business email compromise or data exfiltration is suspected.

## 7. Closure criteria
- Scope and affected recipients are documented.
- Message disposition and user interaction are recorded.
- Required containment actions are verified.
- Evidence and timestamps are retained.
- Lessons learned and detection gaps are recorded.

## 8. ATT&CK references
Potential mappings, subject to evidence: T1566.001 Spearphishing Attachment; T1566.002 Spearphishing Link; T1204.001 Malicious Link; T1204.002 Malicious File.

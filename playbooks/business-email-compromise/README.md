# IR-BEC-001 — Business Email Compromise

## 1. Purpose
Investigate suspected mailbox takeover, fraudulent payment instructions, invoice manipulation or executive impersonation.

## 2. L1 triage
- Record affected mailbox, reporter, message IDs, sender/recipient, payment details and relevant timestamps.
- Determine whether a payment was requested, changed, approved or sent.
- Preserve original messages and full headers.
- Identify suspicious inbox rules, forwarding settings, delegates and OAuth/application grants where available.
- Review recent successful and failed sign-ins, MFA events and session anomalies.

## 3. L2 investigation
- Correlate identity-provider sign-ins with IP, device, location, user agent and MFA result.
- Review mailbox audit events, forwarding, rule creation, delegate changes and message access.
- Search sent/deleted items and other mailboxes for related messages.
- Identify lookalike domains, altered reply-to addresses and conversation hijacking.
- Determine whether credentials, session tokens or third-party application permissions were abused.

## 4. Response
- Contact finance/payment operations through a verified channel if funds may be at risk.
- Coordinate account containment, session revocation, credential reset and MFA re-registration where justified.
- Remove malicious rules, forwarding and unauthorized grants after preserving evidence and receiving approval.
- Notify affected correspondents and recipients through trusted contact details.
- Follow legal, privacy and fraud-reporting procedures.

## 5. Escalation
Escalate immediately for payment diversion, executive/privileged mailbox compromise, sensitive data access, broad mailbox access or suspected external forwarding.

## 6. Closure
Record financial impact, mailbox scope, identity findings, containment, communications and control improvements.

## 7. ATT&CK references
Potential mappings include T1114 Email Collection, T1098 Account Manipulation, T1078 Valid Accounts and T1539 Steal Web Session Cookie where supported.

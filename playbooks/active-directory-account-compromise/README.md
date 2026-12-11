# IR-AD-001 — Active Directory Account Compromise

## 1. Purpose
Investigate suspicious use or compromise of domain, local or cloud identity accounts.

## 2. L1 triage
- Record account, domain/tenant, source and destination hosts, timestamps and alert identifiers.
- Identify account type: standard, privileged, service, shared or machine account.
- Review successful and failed logons, source IP, logon type, authentication package and workstation.
- Check recent password, group membership, delegation, MFA and account-state changes.
- Establish whether activity matches the user's role, schedule and known administration tasks.

## 3. L2 investigation
- Correlate Windows Security events, identity-provider logs, VPN, VPN/RADIUS and endpoint process telemetry.
- Review privilege assignment and group membership changes.
- Investigate unusual service ticket requests, remote logons and administrative share access.
- Look for use of valid accounts from unusual hosts or at unusual times.
- Determine whether the account was used for discovery, persistence, lateral movement or data access.
- Check for other accounts sharing source infrastructure or behavior.

## 4. Response
- Coordinate disablement, password reset, session/token revocation or privilege removal with identity owners.
- Preserve authentication and directory audit records before retention expires.
- Review and remove unauthorized account changes after evidence capture and approval.
- Validate privileged access and service dependencies before changing service accounts.
- Monitor for repeated attempts and alternate account use.

## 5. Escalate immediately when
- Domain/enterprise admin or other high-impact identities are implicated.
- Domain controller compromise is suspected.
- Credential dumping, ticket abuse, lateral movement or persistence is suspected.
- Multiple accounts or critical servers are affected.

## 6. Closure
Document affected identities, authentication path, privilege changes, accessed systems, containment and monitoring outcome.

## 7. ATT&CK references
Potential mappings include T1078 Valid Accounts, T1110 Brute Force, T1558 Steal or Forge Kerberos Tickets and T1098 Account Manipulation. Use only when evidence supports the technique.

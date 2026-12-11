# Scenario — Repeated Authentication Failures Followed by Success

**Scenario ID:** LAB-AD-001  
**Difficulty:** Intermediate  
**Data:** `sample-logs/windows-security/security-events.csv` and `sample-logs/authentication/auth-events.csv`

## Scenario brief
An account experiences several failed network logons followed by a successful logon. A privileged group membership event appears shortly afterward.

## Analyst tasks
1. Establish the event sequence and normalize timestamps to UTC.
2. Identify account, source, target and logon types.
3. Determine whether the source is a known workstation, VPN gateway or shared infrastructure.
4. Validate the group membership change with the identity owner/change record.
5. Search for subsequent privileged activity and other affected accounts.
6. Recommend escalation and account containment only through approved procedures.

## Expected reasoning
The supplied sequence is suspicious and warrants prompt investigation. It does not, by itself, prove credential theft. The group change must be validated, and the synthetic data lacks full directory, MFA, endpoint and network context.

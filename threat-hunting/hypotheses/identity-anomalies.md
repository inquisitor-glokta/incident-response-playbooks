# Hunt Hypothesis — Unusual Use of Valid Accounts

**Hypothesis:** A valid account may be used from an unusual source, device or access pattern.

## Required telemetry
Identity provider, VPN, Windows Security, MFA and endpoint inventory. Normalize user identifiers and timestamps.

## Hunt pivots
- Successful logons from new or unmanaged devices.
- Authentication from unusual source networks followed by privileged access.
- Repeated failures followed by success.
- New group membership or account configuration changes.
- Same source IP authenticating to multiple unrelated accounts.

## Validation
Compare against user role, travel/remote-work context, VPN egress, NAT, service accounts and approved automation. Correlate with endpoint process and directory audit data.

## Escalate when
Privileged identities, unexpected MFA approvals, impossible device context, unauthorized group changes or lateral movement are supported by evidence.

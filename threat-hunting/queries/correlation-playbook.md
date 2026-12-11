# Cross-Source Correlation Playbook

## Objective
Build a coherent activity timeline from independent data sources without overstating what any single event proves.

## Correlation dimensions
- Identity: username, SID, tenant object ID, authentication result.
- Endpoint: hostname, device ID, process GUID, file hash.
- Network: source/destination IP, domain, port, proxy request ID.
- Email: message ID, sender, recipient, URL, attachment hash.
- Time: UTC timestamp, event time vs ingestion time, clock skew.

## Recommended sequence
1. Start with a high-confidence anchor (for example, a confirmed malicious file hash).
2. Pivot to endpoint execution and process ancestry.
3. Pivot to DNS/proxy/firewall activity from the same device and time window.
4. Pivot to identity events for the associated user and source.
5. Search for the same indicator or behavior across other assets.
6. Validate each join key; document ambiguous mappings such as NAT, shared devices and reused usernames.

## Correlation pitfalls
- Ingestion delay can reorder events.
- Hostnames and usernames can be reused.
- IP addresses can represent NAT, VPN or proxy infrastructure.
- Similar filenames do not prove identical files; use hashes where available.
- Time proximity is context, not causation.

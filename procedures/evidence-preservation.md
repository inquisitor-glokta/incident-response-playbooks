# Evidence Preservation Procedure

## Principles
- Follow organizational policy, legal requirements and incident-lead instructions.
- Preserve original evidence where feasible; analyze working copies.
- Record source, collector, collection method, date/time, timezone and custody transfer.
- Restrict access and store evidence in approved locations.
- Avoid unnecessary modification of affected systems.

## Evidence register fields
Case ID, evidence ID, description, source system, source owner, collector, collection timestamp, timezone, method/tool version, original filename, size, SHA-256, storage location, access restrictions and custody events.

## Hashing
Calculate a cryptographic hash such as SHA-256 at acquisition and, where appropriate, after transfer. A matching hash supports that the file contents remained unchanged between those hash operations. It does not independently establish who created the file, whether the source was authentic or whether collection was complete.

## Handling
1. Obtain authorization and define scope.
2. Record system time and timezone where possible.
3. Export using approved read-only or forensic methods.
4. Preserve original metadata and source references.
5. Hash the acquired item and record the result.
6. Store a protected original and create a working copy.
7. Log every transfer, access and transformation.
8. Document limitations, missing telemetry and collection errors.

## Avoid
- Editing source logs.
- Opening suspicious attachments on production systems.
- Uploading confidential evidence to public analysis services without authorization.
- Treating screenshots alone as a substitute for raw logs when raw logs are available.

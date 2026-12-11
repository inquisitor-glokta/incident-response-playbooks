# Analyst Decision Trees

## Alert validation
1. Is the raw event available and correctly parsed?
   - No: document telemetry gap; check source health; escalate if risk is high.
   - Yes: continue.
2. Is the activity explained by an approved change, known tool or expected behavior?
   - Yes: verify with owner/change record; close as benign with evidence.
   - No/unclear: continue.
3. Is there corroborating evidence or meaningful impact?
   - Yes: scope and escalate according to severity.
   - No: continue targeted pivots; retain uncertainty and monitor as policy permits.

## Suspected account compromise
1. Is the account privileged or tied to a critical service?
   - Yes: urgent escalation.
2. Are successful logons, MFA anomalies, privilege changes or unusual device/source indicators present?
   - Yes: correlate identity and endpoint evidence.
3. Is compromise supported?
   - Yes: recommend approved session revocation/credential actions with identity owner.
   - Unclear: do not disable critical service accounts without dependency review and authorization.

## Suspected ransomware
1. Is there credible active encryption/destructive behavior?
   - Yes: immediate incident command escalation.
2. Preserve available evidence and determine affected scope.
3. Recommend isolation and backup protection through authorized teams.
4. Do not reboot, power off, wipe or reimage unless incident command directs it.

## Closure
1. Is scope documented?
2. Are actions verified?
3. Are evidence references and limitations recorded?
4. Are residual risks and follow-up owners assigned?
5. Is closure approved?
If any answer is no, keep the case open or document an authorized exception.

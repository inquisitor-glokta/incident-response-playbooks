# Wazuh Custom Rule Design Notes

## Safe rule-development workflow
1. Identify the exact raw event and decoder output.
2. Confirm the parent rule and field names using the deployed Wazuh version.
3. Write a narrowly scoped rule in a separate local rules file.
4. Test representative positive and negative events with the Wazuh rule testing utility in a lab.
5. Confirm alert JSON, rule ID, level and decoded fields.
6. Check for duplicate alerts and false positives.
7. Document prerequisites, exceptions and rollback.
8. Deploy through the organization's approved configuration process.

## Illustrative rule concept — repeated authentication failures
The following is a structural example only. It is not a universal, ready-to-deploy rule. The event decoder, field names, frequency semantics and parent rule must be verified against the installed Wazuh release.

```xml
<group name="local,authentication,">
  <rule id="100500" level="8" frequency="5" timeframe="120">
    <if_matched_sid>AUTH_FAILURE_PARENT_RULE</if_matched_sid>
    <same_source_ip />
    <description>Multiple authentication failures from the same source within a short period</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

Replace the illustrative parent identifier with the correct rule relationship for your deployment. Ensure the custom rule ID is unused and within the supported local range for your version. Test both matching and non-matching cases.

## Tuning considerations
- Exclude known scanners and approved vulnerability assessments where justified.
- Avoid broad allowlists that suppress an entire subnet or privileged group.
- Consider account, source, target, authentication type and time window.
- Keep an audit trail of rule changes and test outcomes.

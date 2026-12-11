# Wazuh Detection & Investigation

Wazuh alert JSON structure depends on the manager version, decoder, ruleset and integration. Use the alert's actual fields in your environment and inspect raw archives/alerts before writing a rule.

## Analyst workflow
1. Open the alert and record `rule.id`, `rule.description`, `rule.level`, `agent.id`, `agent.name` and timestamp where present.
2. Inspect `data.*`, `win.*`, `syscheck.*` or other decoded fields actually present in the event.
3. Review related alerts for the same agent/user/IP and nearby timestamps.
4. Confirm agent health and log-source coverage.
5. Validate whether the activity is expected and whether a change record exists.
6. Escalate based on impact, confidence and scope—not alert level alone.

## Example alert investigation pivots
- Same agent: `agent.name` or `agent.id`
- Same account: decoded username field, often under `data` or `win`
- Same source IP: decoded source address field, often under `data`
- Same rule: `rule.id`
- File integrity: `syscheck.path`, `syscheck.sha256_after` and related fields when FIM is enabled

These are example field paths, not a guaranteed schema for every Wazuh alert.

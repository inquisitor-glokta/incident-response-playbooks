# Threat Hunting & Correlation — v1.2

Threat hunting is a structured search for activity that may not have generated an alert. Each hunt starts with a hypothesis, identifies required telemetry, defines a time window and documents both positive and negative findings.

## Hunt workflow
1. State a testable hypothesis and its rationale.
2. Identify data sources, retention and known gaps.
3. Define a bounded time range and query.
4. Establish a baseline and tune exclusions.
5. Pivot across identity, endpoint, network and application telemetry.
6. Validate suspicious findings with independent evidence.
7. Record outcome, confidence, scope and recommended detection/control changes.

A hunt returning no results does not prove absence of activity; it may reflect missing telemetry, retention limits or query assumptions.

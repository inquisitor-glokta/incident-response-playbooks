# Detection & Investigation Content — v1.1

This section links SIEM alerting to repeatable analyst investigation.

Each detection should be evaluated against:
- **Coverage:** Is the required telemetry collected and retained?
- **Quality:** Does the query detect the intended behavior with acceptable noise?
- **Context:** Can the alert be enriched with user, host and asset criticality?
- **Actionability:** Does the alert provide a clear first investigation step?
- **Limitations:** What activity is invisible to this data source?

Queries below use illustrative field names. Map them to the local Splunk CIM, sourcetype, Wazuh decoder and alert schema. Test in a lab before production deployment.

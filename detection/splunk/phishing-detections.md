# Splunk — Phishing and Suspicious Email Detections

## SPL-PH-01: Repeated delivery of a suspicious URL
**Purpose:** Identify multiple email events containing a common URL/domain indicator.

**Prerequisites:** Email gateway telemetry with recipient, sender, subject, URL/domain and timestamp fields. The example assumes normalized fields.

```spl
index=email sourcetype=email_gateway
| where isnotnull(url_domain)
| stats count dc(recipient) as unique_recipients values(recipient) as recipients
        values(sender) as senders values(subject) as subjects
        min(_time) as first_seen max(_time) as last_seen
  by url_domain
| where unique_recipients >= 3
| convert ctime(first_seen) ctime(last_seen)
| sort - unique_recipients
```

**Triage:** Validate domain reputation using approved sources; inspect original headers; identify delivered vs quarantined messages; check recipient interaction; correlate endpoint and identity activity.

**False positives:** Legitimate marketing campaigns, shared URL shorteners, internal testing, URL rewriting services.

**Limitations:** URL extraction may be incomplete; domain aggregation can combine unrelated campaigns. This is a hunting pivot, not a verdict.

## SPL-PH-02: Suspicious email followed by endpoint browser activity
**Purpose:** Correlate an email recipient with a browser connection to an extracted destination.

```spl
(index=email sourcetype=email_gateway) OR (index=endpoint sourcetype=proxy)
| eval user_key=lower(coalesce(recipient,user))
| eval destination=lower(coalesce(url_domain,dest_domain))
| where isnotnull(user_key) AND isnotnull(destination)
| stats values(subject) as email_subject values(sender) as sender
        values(action) as actions min(_time) as first_seen max(_time) as last_seen
  by user_key destination
| convert ctime(first_seen) ctime(last_seen)
```

**Important:** This query demonstrates a correlation shape, not strict temporal sequencing. For production, retain event-level timestamps and enforce a time window between delivery and browsing. Confirm identity mapping and shared-device behavior.

# Splunk — Ransomware Behavior Detections

## SPL-RW-01: High-volume file modification by a process
**Purpose:** Identify unusual bursts of file activity where file auditing/EDR telemetry is available.

```spl
index=endpoint sourcetype=file_activity
| bin _time span=5m
| stats count as file_events dc(file_path) as unique_paths
        values(process_name) as processes values(user) as users
  by host process_id _time
| where file_events > 500 AND unique_paths > 300
| sort - file_events
```

**Prerequisites:** File activity events with process, host, user and path fields. Tune thresholds using normal backup, sync and build activity.

**Triage:** Check process signer/path/parent, file extension changes, ransom note creation, share access, backup targeting, endpoint detections and network connections.

**Caution:** High-volume file activity is not proof of ransomware. Do not reboot or power off a suspected system unless directed by incident command.

## SPL-RW-02: Security/backup service disruption
**Purpose:** Review service stop or failure events around suspected destructive activity.

```spl
index=windows (EventCode=7036 OR EventCode=7040 OR EventCode=7045)
| search ServiceName="*backup*" OR ServiceName="*security*" OR ServiceName="*defender*"
| table _time host EventCode ServiceName param1 param2 ImagePath
| sort - _time
```

**Limitations:** Service names and event fields differ across Windows versions and products. Review raw events and correlate with change records.
